# Day 76 — OpenTelemetry and Alerting

## Objective
Add distributed tracing with OpenTelemetry, configure Prometheus alerting rules, and create Grafana alert notifications.

## 1. OpenTelemetry Fundamentals

**OpenTelemetry (OTel)** is a vendor-neutral, open-source framework for generating, collecting, and exporting telemetry: metrics, logs, and traces. It is not a backend; it sends telemetry to systems such as Prometheus, Jaeger, Loki, and Grafana Tempo.

**OpenTelemetry Collector** receives, processes, and exports telemetry:

| Component | Purpose | Examples |
|---|---|---|
| Receivers | Accept telemetry | OTLP, Prometheus, Jaeger |
| Processors | Process telemetry | Batch, filtering, sampling |
| Exporters | Send telemetry to backends | Prometheus, debug, Jaeger |

**OTLP** is the OpenTelemetry Protocol:
- `4317` — OTLP over gRPC
- `4318` — OTLP over HTTP

**Distributed traces** follow a request as it travels through services. A trace contains spans. Spans can include trace ID, span ID, parent span ID, start time, duration, and attributes.

Example: User request → API Gateway → Authentication Service → Database.

## 2. Configure the OpenTelemetry Collector

Create the configuration directory:

```bash
mkdir -p otel-collector
```

Create `otel-collector/otel-collector-config.yml`:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:

exporters:
  prometheus:
    endpoint: "0.0.0.0:8889"
  debug:
    verbosity: detailed

service:
  pipelines:
    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: [prometheus]
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [debug]
    logs:
      receivers: [otlp]
      processors: [batch]
      exporters: [debug]
```

**Configuration:**
- OTLP receiver accepts gRPC and HTTP telemetry.
- Batch processor groups telemetry before export.
- Metrics are exposed for Prometheus on port `8889`.
- Traces and logs are sent to the Collector debug output.

Add the Collector to `docker-compose.yml`:

```yaml
  otel-collector:
    image: otel/opentelemetry-collector-contrib:latest
    container_name: otel-collector
    ports:
      - "4317:4317"
      - "4318:4318"
      - "8889:8889"
    volumes:
      - ./otel-collector/otel-collector-config.yml:/etc/otelcol-contrib/config.yaml
    restart: unless-stopped
```

Add this scrape job to `prometheus.yml`:

```yaml
  - job_name: "otel-collector"
    static_configs:
      - targets: ["otel-collector:8889"]
```

Start and verify:

```bash
docker compose up -d
docker compose ps
docker compose logs --tail=20 otel-collector
```

Prometheus targets page:

```text
http://<EC2-PUBLIC-IP>:9090/targets
```

Expected target: `otel-collector` — **UP**.


## 3. Send a Test Trace

Send an OTLP trace to the Collector:

```bash
curl -i -X POST http://localhost:4318/v1/traces \
  -H "Content-Type: application/json" \
  -d '{
    "resourceSpans": [{
      "resource": {
        "attributes": [{
          "key": "service.name",
          "value": { "stringValue": "my-test-service" }
        }]
      },
      "scopeSpans": [{
        "spans": [{
          "traceId": "5b8efff798038103d269b633813fc60c",
          "spanId": "eee19b7ec3c1b174",
          "name": "test-span",
          "kind": 1,
          "startTimeUnixNano": "1544712660000000000",
          "endTimeUnixNano": "1544712661000000000",
          "attributes": [{
            "key": "http.method",
            "value": { "stringValue": "GET" }
          }, {
            "key": "http.status_code",
            "value": { "intValue": "200" }
          }]
        }]
      }]
    }]
  }'
```

Check the debug output:

```bash
docker compose logs --tail=100 otel-collector
```

Or filter for the span:

```bash
docker compose logs otel-collector 2>&1 | grep -A 10 "test-span"
```

Expected: the logs contain `test-span` and `my-test-service`.


## 4. Send a Test Metric

```bash
curl -i -X POST http://localhost:4318/v1/metrics \
  -H "Content-Type: application/json" \
  -d '{
    "resourceMetrics": [{
      "resource": {
        "attributes": [{
          "key": "service.name",
          "value": { "stringValue": "my-test-service" }
        }]
      },
      "scopeMetrics": [{
        "metrics": [{
          "name": "test_requests_total",
          "sum": {
            "dataPoints": [{
              "asInt": "42",
              "startTimeUnixNano": "1544712660000000000",
              "timeUnixNano": "1544712661000000000"
            }],
            "aggregationTemporality": 2,
            "isMonotonic": true
          }
        }]
      }]
    }]
  }'
```

Query in Prometheus:

```promql
test_requests_total
```

Metric flow: `curl → OTLP receiver → Collector processor → Prometheus exporter → Prometheus scrape`.


## 5. Configure Prometheus Alerting

Create `alert-rules.yml`:

```yaml
groups:
  - name: system-alerts
    rules:
      - alert: HighCPUUsage
        expr: 100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 80
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "High CPU usage detected"
          description: "CPU usage has been above 80% for more than 2 minutes. Current value: {{ $value }}%"

      - alert: HighMemoryUsage
        expr: (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100 > 85
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "High memory usage detected"
          description: "Memory usage is above 85%. Current value: {{ $value }}%"

      - alert: ContainerDown
        expr: absent(container_last_seen{name="notes-app"})
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Container is down"
          description: "The notes-app container has not been seen for over 1 minute"

      - alert: TargetDown
        expr: up == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Scrape target is down"
          description: "{{ $labels.job }} target {{ $labels.instance }} is unreachable"

      - alert: HighDiskUsage
        expr: (1 - node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100 > 90
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Disk space running low"
          description: "Root filesystem usage is above 90%. Current value: {{ $value }}%"
```

### Alert rule explanations

| Alert | Condition | Pending period | Severity |
|---|---|---:|---|
| `HighCPUUsage` | CPU usage above 80% | 2m | warning |
| `HighMemoryUsage` | Memory usage above 85% | 2m | warning |
| `ContainerDown` | `notes-app` container metric is absent | 1m | critical |
| `TargetDown` | Prometheus scrape target is down | 1m | critical |
| `HighDiskUsage` | Root filesystem usage above 90% | 5m | critical |

- `expr`: PromQL condition.
- `for`: duration the condition must remain true before firing.
- `labels`: alert metadata, such as severity.
- `annotations`: human-readable summary and description.

Add the rule file to `prometheus.yml` at the top level, keeping the existing `scrape_configs`:

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - /etc/prometheus/alert-rules.yml
```

Mount the rules file in the Prometheus service in `docker-compose.yml`:

```yaml
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - ./alert-rules.yml:/etc/prometheus/alert-rules.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
    restart: unless-stopped
```

Restart Prometheus:

```bash
docker compose up -d prometheus
```

Open:

```text
http://<EC2-PUBLIC-IP>:9090/rules
http://<EC2-PUBLIC-IP>:9090/alerts
```

`![alt text](image-5.png)`


### Test an alert

Stop the Notes App:

```bash
docker compose stop notes-app
```

Wait for the rule evaluation and pending period, then check the Prometheus Alerts page. Restart the app:

```bash
docker compose start notes-app
```

`[PLACEHOLDER: Record the alert name, state, and test result]`

## 6. Configure Grafana Alerting

### Create a contact point

1. Open **Alerting → Contact points → Add contact point**.
2. Name it `DevOps Team`.
3. Choose Email or Slack.
4. Enter the email address or webhook details.
5. Save.

`![alt text](image-4.png)`

### Create an alert rule

1. Open **Alerting → Alert rules → New alert rule**.
2. Name: `High Container Memory`.
3. Query:

```promql
container_memory_usage_bytes{name="notes-app"} / 1024 / 1024
```

4. Condition: **IS ABOVE 100**.
5. Evaluation: every `1m`, for `2m`.
6. Add label: `severity=warning`.
7. Select the `DevOps Team` contact point and save.

`![alt text](image-3.png)`

### Configure notification policies

1. Open **Alerting → Notification policies**.
2. Set the default contact point to `DevOps Team`.
3. Add a nested policy matching `severity=critical`.
4. Route it to the required contact point and save.

`![alt text](image-2.png)`

### Alert states

- **Normal** — condition is not firing.
- **Pending** — condition is met, but the pending duration has not elapsed.
- **Firing** — condition has remained true for the configured duration.

`![alt text](image-1.png)`

### Prometheus alerts vs Grafana alerts

| Prometheus alerting | Grafana alerting |
|---|---|
| Rules are evaluated by Prometheus. | Rules are evaluated by Grafana. |
| Rules are commonly managed in YAML. | Rules can be created and managed in the Grafana UI. |
| Alerts are visible in the Prometheus UI. | Contact points and notification policies are managed in Grafana. |
| Alertmanager handles notifications in a Prometheus alerting setup. | Grafana provides integrated notification routing. |

Use Prometheus alerting for Prometheus-focused rules and configuration-as-code. Use Grafana alerting when managing alert rules and notification routing through Grafana.

## 7. Full Observability Architecture

```text
                         METRICS PIPELINE
[Node Exporter] --------> [Prometheus] --------> [Grafana Dashboards]
[cAdvisor] --------------> [Prometheus] --------> [Grafana Dashboards]
[OTel Collector :8889] --> [Prometheus] --------> [Alert Rules]
                                                   |
                                                   v
                                             [Notifications]

                          LOGS PIPELINE
[Docker Containers] ----> [Promtail] ----------> [Loki]
                                                   |
                                                   v
                                           [Grafana Explore]

                         TRACES PIPELINE
[Application / curl] ---> [OTel Collector] ----> [Debug Output]
                                                   |
                                                   v
                                         [Future: Jaeger / Tempo]
```

### Services and ports

| Service | Port | Purpose |
|---|---:|---|
| Prometheus | 9090 | Metrics storage and querying |
| Node Exporter | 9100 | Host system metrics |
| cAdvisor | 8080 | Container metrics |
| Grafana | 3000 | Dashboards and alerting |
| Loki | 3100 | Log storage |
| Promtail | 9080 | Log collection |
| OpenTelemetry Collector | 4317 | OTLP gRPC receiver |
| OpenTelemetry Collector | 4318 | OTLP HTTP receiver |
| OpenTelemetry Collector | 8889 | Prometheus metrics exporter |
| Notes App | 8000 | Sample application |

Verify services:

```bash
docker compose ps
```

`![alt text](image.png)`

## 8. Key Notes

- Prometheus alert rules without Alertmanager are visible in Prometheus but do not independently deliver notifications.
- Grafana alerting provides contact points and notification policies.
- The `for` duration prevents brief spikes from immediately firing alerts.
- PromQL `absent()` can detect when a time series disappears.
- The Collector debug exporter writes telemetry to Collector logs.
- Applications generally use OpenTelemetry SDKs in production instead of manually constructing OTLP JSON.

## 9. Completion Checklist

- [ ] OpenTelemetry Collector is running.
- [ ] `otel-collector` target is UP in Prometheus.
- [ ] Test trace is visible in Collector debug logs.
- [ ] Test metric is queryable in Prometheus.
- [ ] Five Prometheus alert rules are loaded.
- [ ] Prometheus alert test is completed.
- [ ] Grafana contact point is configured.
- [ ] Grafana alert rule is created.
- [ ] Grafana notification policy is configured.
- [ ] Screenshots and test results are added.
- [ ] Documentation is committed and pushed to GitHub.

## 10. GitHub Submission

Save as `2026/day-76/day-76-otel-alerting.md`:

```bash
mkdir -p 2026/day-76
git add 2026/day-76/day-76-otel-alerting.md
git commit -m "docs: add day 76 OpenTelemetry and alerting"
git push origin main
```

## Learn in Public

Added OpenTelemetry and alerting to the observability stack. Sent OTLP traces and metrics through the OpenTelemetry Collector, configured Prometheus alerting rules for system health, and created Grafana alert notifications. The stack now covers metrics, logs, and traces.

`#90DaysOfDevOps` `#DevOpsKaJosh` `#TrainWithShubham`
