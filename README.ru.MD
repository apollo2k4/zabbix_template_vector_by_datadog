# Zabbix Template for Vector (by Datadog)

Готовые шаблоны для мониторинга лог-коллектора **Vector (by Datadog)** в **Zabbix 8.0** (также совместимы с Zabbix 6.4 / 7.0 / 7.2 / 7.4).

В репозитории представлено два варианта реализации:
1. **`template_vector_by_zabbix_agent.yaml` (Рекомендуемый)** — сбор метрик через локальный Zabbix-агент (`web.page.get`). Позволяет не открывать порт метрик Vector во внешнюю сеть.
2. **`template_vector_by_http.yaml`** — прямой сбор метрик силами Zabbix-сервера или Zabbix-прокси через **HTTP agent** (не требует установки Zabbix-агента на хост).

---

## 📋 Что отслеживают шаблоны

### Элементы данных (Items)
* **Vector: Get Prometheus metrics** — мастер-элемент, забирающий сырые метрики с Prometheus-эндпоинта.
* **Vector: Uptime (sec)** — время непрерывной работы процесса Vector (`vector_uptime_seconds`).
* **Vector: Received events per second (Total)** — суммарная скорость входящих событий по всем компонентам в секунду (`vector_component_received_events_total`).
* **Vector: Sent events per second (Total)** — суммарная скорость исходящих событий по всем компонентам в секунду (`vector_component_sent_events_total`).
* **Vector: Component errors per second (Total)** — суммарное количество ошибок обработки событий в секунду (`vector_component_errors_total`).
* **Vector: Buffer events count (Total)** — общее количество событий, находящихся в очередях/буферах на текущий момент (`vector_buffer_events`).

### Триггеры (Triggers)
* **Vector: Endpoint недоступен более 3 минут** (`HIGH`) — срабатывает, если Zabbix не получает данные с эндпоинта метрик в течение 3 минут.
* **Vector: Обнаружены ошибки обработки событий** (`WARNING`) — срабатывает при появлении ошибок в компонентах Vector (`errors/s > 0`).

---

## ⚙️ Вариант 1: Мониторинг через Zabbix Agent (локально)

### 1. Настройка Vector
Добавьте источник `internal_metrics` и приемник `prometheus_exporter` с привязкой к `127.0.0.1` в `vector.yaml`:

```yaml
sources:
  vector_internal_metrics:
    type: internal_metrics
    scrape_interval_secs: 15

sinks:
  prometheus_metrics:
    type: prometheus_exporter
    inputs:
      - vector_internal_metrics
    address: 127.0.0.1:9598
```

Перезапустите службу Vector и проверьте отдачу метрик:
```bash
sudo systemctl restart vector
curl -i http://127.0.0.1:9598/metrics
```
> **Примечание:** Экспортер Vector отвечает `200 OK` только на `GET`-запросы (`curl -i`). На `HEAD`-запросы (`curl -I`) возвращается `404 Not Found` — это штатное поведение.

### 2. Импорт в Zabbix
1. В веб-интерфейсе Zabbix перейдите в **Сбор данных → Шаблоны → Импорт** (*Data collection → Templates → Import*).
2. Загрузите `template_vector_by_zabbix_agent.yaml`.
3. Привяжите шаблон **`Vector by Zabbix agent`** к узлу сети (хосту).

---

## 🌐 Вариант 2: Мониторинг через HTTP Agent (без агента)

Подходит для случаев, когда на сервере нет Zabbix-агента, а опрос идет напрямую с Zabbix-сервера или прокси по сети.

### 1. Настройка Vector и файрвола
В `vector.yaml` укажите прослушивание на внешнем интерфейсе (`0.0.0.0:9598`):

```yaml
sources:
  vector_internal_metrics:
    type: internal_metrics
    scrape_interval_secs: 15

sinks:
  prometheus_metrics:
    type: prometheus_exporter
    inputs:
      - vector_internal_metrics
    address: 0.0.0.0:9598
```

Перезапустите Vector и **разрешите входящий трафик на порт `9598/tcp`** со стороны Zabbix-сервера/прокси. Проверить доступность с сервера Zabbix можно командой:
```bash
curl -i http://<IP_сервера_с_Vector>:9598/metrics
```

### 2. Импорт в Zabbix
1. Перейдите в **Сбор данных → Шаблоны → Импорт** (*Data collection → Templates → Import*).
2. Загрузите `template_vector_by_http.yaml`.
3. Привяжите шаблон **`Vector by HTTP`** к узлу сети.

---

## 🔧 Макросы шаблонов

Оба шаблона работают без дополнительных настроек сразу после привязки. При необходимости вы можете переопределить следующие макросы на уровне конкретного хоста:

| Макрос | Значение (Agent) | Значение (HTTP) | Описание |
| :--- | :--- | :--- | :--- |
| `{$VECTOR.HOST}` | `127.0.0.1` | `{HOST.CONN}` | Адрес хоста с Vector (`{HOST.CONN}` автоматически берет IP/DNS из интерфейса хоста). |
| `{$VECTOR.PORT}` | `9598` | `9598` | Порт `prometheus_exporter` в конфиге Vector. |
| `{$VECTOR.PATH}` | `/metrics` | `/metrics` | Путь (URI) до эндпоинта с метриками. |
| `{$VECTOR.SCHEME}` | — | `http` | Протокол подключения (`http` или `https`, если Vector закрыт реверс-прокси). |

---

## 💡 Примечания
* **Zabbix Agent (active):** В агентском шаблоне по умолчанию используется пассивный режим (`Zabbix agent`). Если на сервере настроен только активный агент, смените тип мастер-элемента *Vector: Get Prometheus metrics* на `Zabbix agent (active)`.
* **Группа шаблонов:** При импорте создается группа `Templates/LogCollectors`, чтобы избежать конфликтов UUID со стандартными группами Zabbix.
