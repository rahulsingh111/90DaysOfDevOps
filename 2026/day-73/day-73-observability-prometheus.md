# Day 73 — Introduction to Observability and Prometheus

> **90 Days of DevOps | Observability Block**
>
> Notes and hands-on setup for understanding observability and running Prometheus with Docker Compose.

## 1. What is observability?

Observability is the ability to understand the internal state and behaviour of a system by examining the data it produces. It helps engineers investigate unfamiliar problems, identify their causes, and understand how services interact.

### Monitoring vs. observability

| Monitoring | Observability |
|---|---|
| Tells us **when** something is wrong. | Helps us understand **why** something is wrong. |
| Usually relies on known checks, thresholds, and alerts. | Uses metrics, logs, and traces to investigate system behaviour. |
| Example: alert when CPU usage exceeds 90%. | Example: investigate why CPU usage increased and which request or service caused it. |

Monitoring helps detect known failure conditions. Observability helps investigate and explain system behaviour, including problems that were not anticipated in advance.

## 2. The three pillars of observability

### Metrics

Metrics are numerical measurements collected over time. They help show trends and quantify system health.

Examples:
- CPU and memory usage
- HTTP request count
- Error rate
- Request latency

Common tools: Prometheus, Datadog, and AWS CloudWatch.

### Logs

Logs are timestamped records of events produced by an application or system. They provide context about what happened and often include error messages or diagnostic details.

Examples:
- Application startup messages
- Authentication failures
- Database connection errors
- Stack traces

Common tools: Loki, the ELK Stack, and Fluentd.

### Traces

Traces show the path of a request as it travels through different components or services. They help identify where time is spent and where a request fails.

Examples:
- A request moving from an API gateway to an application service
- A slow database call
- A failure in a payment service

Common tools: OpenTelemetry, Jaeger, and Zipkin.

### Why all three matter

Consider an API that starts returning errors:

- **Metrics** show what is happening: the error rate for `/api/users` has increased.
- **Logs** help explain why: an error message shows a database timeout.
- **Traces** help locate where it happened: the request spent too long waiting for the database service.

Together, these signals provide a more complete picture than any one of them alone.

## 3. Observability architecture

The following is the planned architecture for the observability work across Days 73–77:

```text
[Your App]  -- metrics --> [Prometheus]       --> [Grafana Dashboards]
[Your App]  -- logs -----> [Promtail]          --> [Loki] --> [Grafana]
[Your App]  -- traces ---> [OTEL Collector]    --> [Grafana / Debug]
[Host]      -- metrics --> [Node Exporter]     --> [Prometheus]
[Docker]    -- metrics --> [cAdvisor]          --> [Prometheus]
```

Prometheus collects metrics from configured targets. Node Exporter and cAdvisor expose infrastructure and container metrics, while application instrumentation can expose application metrics. Logs and traces are handled by their respective components.

## 4. Project setup

Create a project directory:

```bash
mkdir observability-stack
cd observability-stack
```

Suggested structure:

```text
observability-stack/
├── docker-compose.yml
└── prometheus.yml
```

## 5. Prometheus configuration

Create `prometheus.yml`:

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["prometheus:9090"]

  - job_name: "notes-app"
    static_configs:
      - targets: ["notes-app:8000"]
```

**Configuration notes:**

- `scrape_interval` sets how often Prometheus collects metrics from targets.
- `evaluation_interval` sets how often Prometheus evaluates rules.
- `job_name` identifies a scrape job.
- `targets` lists the endpoints Prometheus scrapes.

The target uses `prometheus:9090` rather than `localhost:9090` because Prometheus is running inside a container. In Docker Compose, service names can be used to reach other services on the same Compose network.

## 6. Docker Compose setup

Create `docker-compose.yml`:

```yaml
services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus_data:/prometheus
    command:
      - "--config.file=/etc/prometheus/prometheus.yml"
    restart: unless-stopped

  notes-app:
    image: trainwithshubham/notes-app:latest
    container_name: notes-app
    ports:
      - "8000:8000"
    restart: unless-stopped

volumes:
  prometheus_data:
```

Start the services:

```bash
docker compose up -d
```

Check container status:

```bash
docker compose ps
```

Open the Prometheus UI:

```text
http://localhost:9090
```

Go to **Status → Targets** and check whether the configured targets are `UP`.

> **Important:** The sample application's metrics endpoint must be available at the configured target path. If the target is `DOWN`, verify that the application is running, the port is correct, and the endpoint actually exposes Prometheus-format metrics.

## 7. Prometheus concepts

### Pull-based collection

Prometheus generally uses a **pull model**: it periodically requests metrics from configured targets. A target must expose a metrics endpoint that Prometheus can scrape.

### Metric types

| Type | Meaning | Example |
|---|---|---|
| Counter | A cumulative value that increases, except when it resets (for example, after a restart). | Total HTTP requests served |
| Gauge | A value that can increase or decrease. | Current memory usage or active connections |
| Histogram | Observations counted in configurable buckets, with a sum and count. | Request duration distribution |
| Summary | Observations summarized with a count and sum, and optionally client-calculated quantiles. | Request latency quantiles |

**Counter vs. gauge:**

- A request counter records the total number of requests received. It normally increases over time.
- A memory-usage gauge records the current amount of memory being used. It can rise or fall.

Use `rate()` with counters to calculate the average per-second increase over a time range. Do not use `rate()` on a gauge.

### Labels and time series

Labels are key-value pairs that add dimensions to a metric.

Example:

```promql
http_requests_total{method="GET", status="200"}
```

A time series is identified by a metric name and its complete set of label values. Be careful with high-cardinality labels, such as unique user IDs or request IDs, because they can create a very large number of time series.

## 8. PromQL practice

PromQL is the query language used to select and aggregate time-series data in Prometheus.

Run these queries in **Graph** at `http://localhost:9090/graph`.

### 1. Check scrape target health

```promql
up
```

Returns `1` for a target whose most recent scrape succeeded, or `0` when the scrape failed.

### 2. Inspect Prometheus memory usage

```promql
process_resident_memory_bytes
```

Returns resident memory usage in bytes.

Convert it to MiB:

```promql
process_resident_memory_bytes / 1024 / 1024
```

### 3. Inspect HTTP request totals

```promql
prometheus_http_requests_total
```

Returns the cumulative HTTP request counter, split by its labels.

### 4. Calculate request rate

```promql
rate(prometheus_http_requests_total[5m])
```

Calculates the average per-second increase over the last five minutes.

### 5. Aggregate request rate

```promql
sum(rate(prometheus_http_requests_total[5m]))
```

Adds the per-second rates across the matching time series.

### Additional useful queries

Filter successful responses:

```promql
prometheus_http_requests_total{code="200"}
```

Filter non-200 responses:

```promql
prometheus_http_requests_total{code!="200"}
```

Show the top five request-counter series:

```promql
topk(5, prometheus_http_requests_total)
```

Show the per-second rate of non-200 responses over five minutes:

```promql
sum(rate(prometheus_http_requests_total{code!="200"}[5m]))
```

> The exact label names and available metrics depend on the Prometheus version and the target's instrumentation. If a query returns no data, inspect the metric and label names available in the Expression browser before assuming the target is broken.

## 9. Data retention and storage

Prometheus stores scraped time-series data in its local time-series database (TSDB).

Check the storage directory size inside the container:

```bash
docker exec prometheus du -sh /prometheus
```

Example retention settings:

```yaml
command:
  - "--config.file=/etc/prometheus/prometheus.yml"
  - "--storage.tsdb.retention.time=30d"
  - "--storage.tsdb.retention.size=1GB"
```

- `--storage.tsdb.retention.time` sets the maximum time for which data is retained.
- `--storage.tsdb.retention.size` sets a size-based retention limit.

When a retention limit is exceeded, Prometheus removes older data to bring storage back within the configured limits. The effective retention is constrained by the configured time and size limits.

### Why use a Docker volume?

The `prometheus_data` named volume stores TSDB data separately from the container's writable layer. This helps preserve metrics when the Prometheus container is recreated or replaced. Removing the named volume will remove the stored data, so protect it and back it up where required.

Check TSDB information in the UI under **Status → TSDB Status**.

## 10. Troubleshooting checklist

If a target is `DOWN`:

1. Check that the containers are running:

   ```bash
   docker compose ps
   ```

2. Inspect logs:

   ```bash
   docker compose logs prometheus
   docker compose logs notes-app
   ```

3. Confirm the target port and metrics endpoint.
4. Confirm both services are on the same Docker Compose network.
5. Check the target's error message in **Status → Targets**.
6. Validate the Prometheus configuration and restart/reload Prometheus after changes.

Prometheus configuration changes require a restart or a reload request when lifecycle support is enabled. The lifecycle reload endpoint requires starting Prometheus with `--web.enable-lifecycle`.

## 11. Verification and personal lab results

Fill in this section after running the lab. Do not mark a target as healthy until it has been verified in the Prometheus UI.

| Check | Result |
|---|---|
| Prometheus container running | TODO |
| Prometheus UI accessible at `localhost:9090` | TODO |
| Prometheus self-scrape target `UP` | TODO |
| Notes app container running | TODO |
| Notes app scrape target `UP` | TODO |
| PromQL queries executed | TODO |
| TSDB storage checked | TODO |

### Prometheus Targets screenshot

Save a screenshot of **Status → Targets** in this folder and update the path below:

```markdown
![Prometheus targets](./screenshots/prometheus-targets.png)
```

Create the screenshot directory if needed:

```bash
mkdir -p screenshots
```

### Query observations

Record the actual output from your environment:

| Query | What it shows | Observed result |
|---|---|---|
| `up` | Scrape target health | TODO |
| `process_resident_memory_bytes` | Prometheus resident memory in bytes | TODO |
| `prometheus_http_requests_total` | HTTP request counter | TODO |
| `rate(prometheus_http_requests_total[5m])` | Average request rate over five minutes | TODO |
| `sum(rate(prometheus_http_requests_total[5m]))` | Aggregated request rate | TODO |

## 12. Key takeaways

- Monitoring detects conditions that may indicate a problem; observability helps investigate the cause.
- Metrics, logs, and traces provide complementary views of system behaviour.
- Prometheus collects metrics by scraping configured endpoints.
- Counters are cumulative; gauges represent values that can move up or down.
- PromQL supports filtering, rate calculations, arithmetic, and aggregation.
- Persistent storage is important if Prometheus data must survive container recreation.



**Learning in public**

> Started the observability block today — learned the three pillars (metrics, logs, traces), set up Prometheus in Docker, practised PromQL queries, and began monitoring a sample app. Observability is what separates running services from actually understanding them.

`#90DaysOfDevOps` `#DevOpsKaJosh` `#TrainWithShubham`
