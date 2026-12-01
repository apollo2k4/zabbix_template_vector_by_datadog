# Zabbix Templates for Vector (by Datadog)

Ready-to-use templates for monitoring **Vector (by Datadog)** log collector in **Zabbix 8.0** (also compatible with Zabbix 6.4 / 7.0 / 7.2 / 7.4) without external scripts or custom `UserParameter` configurations.

This repository provides two monitoring approaches:
1. **`template_vector_by_zabbix_agent.yaml` (Recommended)** — collects metrics locally via Zabbix Agent (`web.page.get`). Keeps the Vector metrics port closed to external networks.
2. **`template_vector_by_http.yaml`** — polls the Prometheus endpoint directly from the Zabbix Server or Zabbix Proxy via **HTTP agent** (agentless).

---

## 📋 Monitored Metrics & Triggers

### Items
* **Vector: Get Prometheus metrics** — master item that fetches raw metrics from the Prometheus exporter endpoint.
* **Vector: Uptime (sec)** — continuous uptime of the Vector process (`vector_uptime_seconds`).
* **Vector: Received events per second (Total)** — total rate of incoming events across all components (`vector_component_received_events_total`).
* **Vector: Sent events per second (Total)** — total rate of outgoing events across all components (`vector_component_sent_events_total`).
* **Vector: Component errors per second (Total)** — total rate of component processing errors (`vector_component_errors_total`).
* **Vector: Buffer events count (Total)** — total number of events currently queued in buffers (`vector_buffer_events`).

### Triggers
* **Vector: Endpoint unavailable for over 3m** (`HIGH`) — fires when Zabbix receives no data from the metrics endpoint for 3 minutes.
* **Vector: Event processing errors detected** (`WARNING`) — fires when component errors occur (`errors/s > 0`).

---

## ⚙️ Option 1: Monitoring via Zabbix Agent (Local)

### 1. Configure Vector
Add the `internal_metrics` source and `prometheus_exporter` sink bound to `127.0.0.1` in your `vector.yaml`:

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

Restart the Vector service and verify the endpoint locally:
```bash
sudo systemctl restart vector
curl -i http://127.0.0.1:9598/metrics
```
> **Note:** Vector's Prometheus exporter returns `200 OK` only for `GET` requests (`curl -i`). `HEAD` requests (`curl -I`) return `404 Not Found` by design.

### 2. Import into Zabbix
1. In the Zabbix web interface, go to **Data collection → Templates → Import**.
2. Upload `template_vector_by_zabbix_agent.yaml`.
3. Link the **`Vector by Zabbix agent`** template to your target host.

---

## 🌐 Option 2: Monitoring via HTTP Agent (Agentless)

Use this option if Zabbix Agent is not installed on the host and metrics are polled directly by the Zabbix Server or Zabbix Proxy over the network.

### 1. Configure Vector & Firewall
Bind `prometheus_exporter` to an external interface (`0.0.0.0:9598`) in `vector.yaml`:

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

Restart Vector and **allow incoming TCP traffic on port `9598`** from your Zabbix Server/Proxy. Verify connectivity from the Zabbix Server:
```bash
curl -i http://<VECTOR_HOST_IP>:9598/metrics
```

### 2. Import into Zabbix
1. Go to **Data collection → Templates → Import**.
2. Upload `template_vector_by_http.yaml`.
3. Link the **`Vector by HTTP`** template to your target host.

---

## 🔧 Template Macros

Both templates work out of the box once linked to a host. You can override the following macros at the host level if needed:

| Macro | Default (Agent) | Default (HTTP) | Description |
| :--- | :--- | :--- | :--- |
| `{$VECTOR.HOST}` | `127.0.0.1` | `{HOST.CONN}` | Target host IP/DNS (`{HOST.CONN}` automatically resolves to the host's configured interface). |
| `{$VECTOR.PORT}` | `9598` | `9598` | Port configured in Vector's `prometheus_exporter` sink. |
| `{$VECTOR.PATH}` | `/metrics` | `/metrics` | URI path to the Prometheus metrics endpoint. |
| `{$VECTOR.SCHEME}` | — | `http` | Connection scheme (`http` or `https` if behind a reverse proxy). |

---

## 💡 Notes
* **Zabbix Agent (active):** The agent template uses passive checks (`Zabbix agent`) by default. If your host uses active checks only, change the master item *Vector: Get Prometheus metrics* type to `Zabbix agent (active)`.
* **Template Group:** Upon import, templates are placed into the `Templates/LogCollectors` group to avoid UUID conflicts with built-in Zabbix template groups.
