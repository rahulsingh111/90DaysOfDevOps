# Day 77 — Observability Project: Full Stack with Docker Compose

## Objective
Integrate Prometheus, Node Exporter, cAdvisor, Grafana, Loki, Promtail, OpenTelemetry Collector, and alerting into one Docker Compose stack. Validate metrics, logs, and traces, then create a unified Grafana dashboard.

## 1. Clone and Launch the Reference Stack

```bash
git clone https://github.com/LondheShubham153/observability-for-devops.git
cd observability-for-devops
tree -I 'node_modules|build|staticfiles|__pycache__'
```

Expected project structure:

```text
observability-for-devops/
├── docker-compose.yml
├── prometheus.yml
├── alert-rules.yml
├── grafana/
│   └── provisioning/
│       ├── datasources/datasources.yml
│       └── dashboards/dashboards.yml
├── loki/loki-config.yml
├── promtail/promtail-config.yml
├── otel-collector/otel-collector-config.yml
└── notes-app/
```

Launch the stack and inspect its services:

```bash
docker compose up -d
docker compose ps
```

| Service | Port | Verification |
|---|---:|---|
| Prometheus | 9090 | `http://localhost:9090` |
| Node Exporter | 9100 | `curl http://localhost:9100/metrics \| head -5` |
| cAdvisor | 8080 | `http://localhost:8080` |
| Grafana | 3000 | `http://localhost:3000` |
| Loki | 3100 | `curl http://localhost:3100/ready` |
| Promtail | 9080 | Internal service |
| OpenTelemetry Collector | 4317, 4318 | `docker compose logs otel-collector` |
| Notes App | 8000 | `http://localhost:8000` |


## 2. Validate the Metrics Pipeline

Open:

```text
http://localhost:9090/targets
```

Verify the configured scrape jobs are UP:
- `prometheus` — Prometheus self-monitoring
- `node-exporter` — host metrics
- `cadvisor` or `docker` — container metrics
- `otel-collector` — Collector metrics

Run these PromQL queries.

All targets:

```promql
up
```

Host CPU usage:

```promql
100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

Memory usage:

```promql
(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100
```

Container CPU per container:

```promql
rate(container_cpu_usage_seconds_total{name!=""}[5m]) * 100
```

Top three memory-consuming containers:

```promql
topk(3, container_memory_usage_bytes{name!=""})
```

## 3. Validate the Logs Pipeline

Generate application traffic:

```bash
for i in $(seq 1 50); do
  curl -s http://localhost:8000 > /dev/null
  curl -s http://localhost:8000/api/ > /dev/null
done
```

Open Grafana at `http://localhost:3000`, go to **Explore**, and select Loki.

All container logs:

```logql
{job="docker"}
```

Notes App logs:

```logql
{container_name="notes-app"}
```

Errors across containers:

```logql
{job="docker"} |= "error"
```

HTTP GET request logs:

```logql
{container_name="notes-app"} |= "GET"
```

Log rate per container:

```logql
sum by (container_name) (rate({job="docker"}[5m]))
```

Check Promtail targets:

```bash
curl -s http://localhost:9080/targets | head -30
```

## 4. Validate the Traces Pipeline

Send a sample two-span trace to the OTLP HTTP receiver:

```bash
curl -i -X POST http://localhost:4318/v1/traces \
  -H "Content-Type: application/json" \
  -d '{
    "resourceSpans": [{
      "resource": {
        "attributes": [{
          "key": "service.name",
          "value": { "stringValue": "notes-app" }
        }]
      },
      "scopeSpans": [{
        "spans": [{
          "traceId": "aaaabbbbccccdddd1111222233334444",
          "spanId": "1111222233334444",
          "name": "GET /api/notes",
          "kind": 2,
          "startTimeUnixNano": "1700000000000000000",
          "endTimeUnixNano": "1700000000150000000",
          "attributes": [{
            "key": "http.method",
            "value": { "stringValue": "GET" }
          }, {
            "key": "http.route",
            "value": { "stringValue": "/api/notes" }
          }, {
            "key": "http.status_code",
            "value": { "intValue": "200" }
          }],
          "status": { "code": 1 }
        }, {
          "traceId": "aaaabbbbccccdddd1111222233334444",
          "spanId": "5555666677778888",
          "parentSpanId": "1111222233334444",
          "name": "SELECT notes FROM database",
          "kind": 3,
          "startTimeUnixNano": "1700000000020000000",
          "endTimeUnixNano": "1700000000120000000",
          "attributes": [{
            "key": "db.system",
            "value": { "stringValue": "sqlite" }
          }, {
            "key": "db.statement",
            "value": { "stringValue": "SELECT * FROM notes" }
          }]
        }]
      }]
    }]
  }'
```

This payload simulates an HTTP request span with a child database-query span.

Check the Collector output:

```bash
docker compose logs otel-collector 2>&1 | grep -A 20 "GET /api/notes"
```

Expected: both spans, their attributes, parent-child relationship, and timing data appear in the debug output.


## 5. Build the Production Overview Dashboard

In Grafana, go to **Dashboards → New Dashboard**. Name the dashboard:

**Production Overview — Observability Stack**

### Row 1 — System Health

| Panel | Visualization | PromQL |
|---|---|---|
| CPU Usage | Gauge | `100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)` |
| Memory Usage | Gauge | `(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100` |
| Disk Usage | Gauge | `(1 - node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100` |
| Targets Up | Stat | `sum(up)` and `count(up)` |

### Row 2 — Container Metrics

| Panel | Visualization | PromQL |
|---|---|---|
| Container CPU | Time series | `rate(container_cpu_usage_seconds_total{name!=""}[5m]) * 100` |
| Container Memory | Bar chart | `container_memory_usage_bytes{name!=""} / 1024 / 1024` |
| Container Count | Stat | `count(container_last_seen{name!=""})` |

Use `{{name}}` as the legend for container-specific series where applicable.

### Row 3 — Application Logs

Select Loki as the datasource.

| Panel | Visualization | LogQL |
|---|---|---|
| App Logs | Logs | `{container_name="notes-app"}` |
| Error Rate | Time series | `sum(rate({job="docker"} |= "error" [5m]))` |
| Log Volume | Time series | `sum by (container_name) (rate({job="docker"}[5m]))` |

### Row 4 — Service Overview

| Panel | Visualization | PromQL |
|---|---|---|
| Prometheus Scrape Duration | Time series | `prometheus_target_interval_length_seconds{quantile="0.99"}` |
| OTEL Metrics Received | Stat | `otelcol_receiver_accepted_metric_points` (if available) |

Set the time range to **Last 30 minutes** and auto-refresh to **10 seconds**. Save the dashboard.


## 6. Compare Your Configuration with the Reference Repository

| Component | Your version | Reference repository | Differences to record |
|---|---|---|---|
| `prometheus.yml` | Day 73–74 | Root directory | Scrape jobs and intervals |
| `loki-config.yml` | Day 75 | `loki/` | Storage and schema configuration |
| `promtail-config.yml` | Day 75 | `promtail/` | Scrape configuration and labels |
| `otel-collector-config.yml` | Day 76 | `otel-collector/` | Receivers, processors, and pipelines |
| `datasources.yml` | Day 74 | `grafana/provisioning/` | Provisioned data sources |
| `docker-compose.yml` | Days 73–76 | Root directory | Services, networks, volumes, and ports |

`[PLACEHOLDER: Add the differences found during the configuration comparison]`

## 7. Observability Learning Summary

| Day | What was built |
|---|---|
| 73 | Prometheus, PromQL, and metrics fundamentals |
| 74 | Node Exporter, cAdvisor, and Grafana dashboards |
| 75 | Loki, Promtail, LogQL, and log-metric correlation |
| 76 | OpenTelemetry Collector, traces, and alerting rules |
| 77 | Full-stack integration and unified dashboard |

### Production readiness improvements

- Alertmanager for routing alerts to Slack or PagerDuty.
- Grafana Tempo for trace storage instead of the debug exporter.
- HTTPS/TLS for endpoints.
- Authentication for Grafana and Prometheus.
- Log retention policies and storage limits.
- High availability with multiple Prometheus and Loki replicas.

### Managed observability comparison

`[PLACEHOLDER: Compare this self-hosted stack with Datadog, New Relic, and AWS CloudWatch. Cover cost, operational effort, flexibility, integrations, and maintenance.]`

## 8. Full Architecture

```text
                         METRICS PIPELINE
[Node Exporter] --------> [Prometheus] --------> [Grafana]
[cAdvisor] --------------> [Prometheus] --------> [Dashboards]
[OTEL Collector :8889] --> [Prometheus] --------> [Alert Rules]
                                                       |
                                                       v
                                                  [Notifications]

                           LOGS PIPELINE
[Docker Containers] ----> [Promtail] ----------> [Loki]
                                                   |
                                                   v
                                             [Grafana Explore]

                          TRACES PIPELINE
[Application / curl] ---> [OTEL Collector] ----> [Debug Output]
                                                   |
                                                   v
                                             [Future: Tempo]
```


## 10. Verification Checklist

- [ ] Reference repository cloned.
- [ ] All eight services are running.
- [ ] Prometheus scrape targets are UP.
- [ ] PromQL validation queries return data.
- [ ] Application traffic generated.
- [ ] Loki queries return container logs.
- [ ] Promtail targets are being scraped.
- [ ] OTLP test trace accepted by the Collector.
- [ ] Both trace spans appear in Collector debug output.
- [ ] Production Overview dashboard created and saved.
- [ ] Configuration comparison completed.
- [ ] Production readiness improvements documented.
- [ ] Required screenshots added.

## 11. Cleanup

Only run this when the stored data is no longer needed:

```bash
docker compose down -v
```

**Note:** `-v` removes named volumes, including persisted Prometheus, Grafana, and Loki data.
