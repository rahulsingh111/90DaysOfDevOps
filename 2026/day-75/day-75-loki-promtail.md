# Day 75 --- Log Management with Loki and Promtail

> **Goal:** Add log aggregation to the Prometheus/Grafana observability
> stack using Loki and Promtail, query logs with LogQL, and correlate
> logs with metrics.

## 1. Overview

Metrics help identify **what** is wrong. Logs help explain **why** it is
happening.

This exercise adds Loki as the log storage backend and Promtail as the
log collection agent. Grafana provides a single place to explore both
metrics and logs.

### Expected outcome

-   Loki runs as the log storage backend.
-   Promtail collects Docker container logs and sends them to Loki.
-   Loki is configured as a Grafana datasource.
-   LogQL queries work in Grafana Explore.
-   Metrics and logs can be inspected together.

## 2. Logging architecture

``` text
Docker containers
       |
       | Docker JSON log files
       v
    Promtail
       |
       | HTTP push
       v
      Loki
       |
       | LogQL queries
       v
    Grafana
       |
       v
      You
```

### Loki compared with Elasticsearch / ELK

Loki indexes stream labels rather than indexing the full content of
every log line. This generally reduces indexing cost and resource
requirements, especially when labels are selected carefully.

**Trade-off:** label-based selection is efficient, but searching
arbitrary text across a very large volume of logs may be less powerful
or convenient than a full-text search engine such as Elasticsearch. Loki
supports filtering log content after selecting streams.

Use Loki when you want cost-conscious log aggregation that integrates
closely with Grafana and Prometheus-style labels. Consider ELK/Elastic
when advanced full-text search and search-oriented workflows are central
requirements.

Keep label cardinality low. Labels such as `job` and container name are
useful. Avoid labels with unbounded values, such as user IDs or request
IDs.

------------------------------------------------------------------------

## 3. Loki configuration

Create the configuration directory:

``` bash
mkdir -p loki
```

Create `loki/loki-config.yml`:

``` yaml
auth_enabled: false

server:
  http_listen_port: 3100

common:
  ring:
    instance_addr: 127.0.0.1
    kvstore:
      store: inmemory
  replication_factor: 1
  path_prefix: /loki

schema_config:
  configs:
    - from: 2020-10-24
      store: tsdb
      object_store: filesystem
      schema: v13
      index:
        prefix: index_
        period: 24h

storage_config:
  filesystem:
    directory: /loki/chunks
```

### Configuration notes

-   `auth_enabled: false`: disables Loki's built-in multi-tenant
    authentication. Suitable only for a controlled learning environment;
    do not expose an unauthenticated Loki endpoint publicly.
-   `http_listen_port: 3100`: Loki HTTP API port.
-   `store: tsdb`: uses Loki's TSDB index store.
-   `object_store: filesystem`: stores chunks on local filesystem
    storage.
-   `replication_factor: 1`: single-instance learning setup without
    replication.
-   `path_prefix`: base path for Loki's local data.

### Add Loki to Docker Compose

Merge this service into your existing `docker-compose.yml`:

``` yaml
  loki:
    image: grafana/loki:latest
    container_name: loki
    ports:
      - "127.0.0.1:3100:3100"
    volumes:
      - ./loki/loki-config.yml:/etc/loki/loki-config.yml:ro
      - loki_data:/loki
    command: -config.file=/etc/loki/loki-config.yml
    restart: unless-stopped
```

The example binds Loki to localhost on the EC2 host. Other Compose
services can still reach it using `http://loki:3100` over the internal
Compose network. For remote access, use a private network, VPN, SSH
tunnel, or authenticated reverse proxy rather than exposing an
unauthenticated Loki endpoint publicly.

Add the persistent volume to the top-level Compose `volumes` section,
retaining existing volumes:

``` yaml
volumes:
  prometheus_data:
  grafana_data:
  loki_data:
```

Start Loki:

``` bash
docker compose up -d loki
```

Check readiness:

``` bash
curl http://localhost:3100/ready
```

Wait briefly after startup and retry if Loki reports that the ingester
is still in its startup grace period. A ready Loki instance should
return:

``` text
ready
```

------------------------------------------------------------------------

## 4. Promtail configuration

Create the directory:

``` bash
mkdir -p promtail
```

Create `promtail/promtail-config.yml`:

``` yaml
server:
  http_listen_port: 9080
  grpc_listen_port: 0

positions:
  filename: /tmp/positions.yaml

clients:
  - url: http://loki:3100/loki/api/v1/push

scrape_configs:
  - job_name: docker
    static_configs:
      - targets:
          - localhost
        labels:
          job: docker
          __path__: /var/lib/docker/containers/*/*-json.log
    pipeline_stages:
      - docker: {}
```

### Configuration notes

-   `server`: Promtail's own HTTP server configuration.
-   `positions`: records how far Promtail has read in each log file.
-   `clients`: Loki push endpoint. Use the Compose service name `loki`,
    not `localhost`, from inside Promtail.
-   `job_name`: identifies this scrape configuration.
-   `job: docker`: adds a useful stream label.
-   `__path__`: file pattern matching Docker JSON log files on the host.
-   `pipeline_stages: docker`: parses Docker's JSON log format.

### Add Promtail to Docker Compose

Merge this service into `docker-compose.yml`:

``` yaml
  promtail:
    image: grafana/promtail:latest
    container_name: promtail
    volumes:
      - ./promtail/promtail-config.yml:/etc/promtail/promtail-config.yml:ro
      - /var/lib/docker/containers:/var/lib/docker/containers:ro
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - promtail_positions:/tmp
    command: -config.file=/etc/promtail/promtail-config.yml
    restart: unless-stopped
```

Add its persistent positions volume to the top-level Compose volume
list:

``` yaml
volumes:
  prometheus_data:
  grafana_data:
  loki_data:
  promtail_positions:
```

The Docker socket grants sensitive access to Docker metadata and must be
protected. A read-only mount is preferable where supported, but does not
make Docker API access harmless. Keep the collector and host permissions
restricted.

Apply the configuration:

``` bash
docker compose up -d
```

Generate application traffic so that the app has log activity:

``` bash
for i in $(seq 1 20); do
  curl -s http://localhost:8000 > /dev/null
done
```

### Check Promtail

``` bash
docker compose ps -a promtail
docker compose logs --tail=100 promtail
```

Promtail's targets page is normally available at:

``` text
http://localhost:9080/targets
```

If the endpoint is not published to the host, inspect it from inside the
Compose network or temporarily publish the port bound to localhost.

------------------------------------------------------------------------

## 5. Add Loki as a Grafana datasource

The recommended approach is provisioning the datasource with YAML.

Edit `grafana/provisioning/datasources/datasources.yml`:

``` yaml
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    editable: false

  - name: Loki
    type: loki
    access: proxy
    url: http://loki:3100
    editable: false
```

Restart Grafana:

``` bash
docker compose restart grafana
```

In Grafana, open **Connections → Data sources** and verify that both
Prometheus and Loki are listed.

Alternatively, add Loki manually:

1.  Open **Connections → Data sources → Add data source**.
2.  Select **Loki**.
3.  Set the URL to `http://loki:3100`.
4.  Select **Save & Test**.

Use the Compose service name `loki` because Grafana reaches Loki over
the Docker network.

------------------------------------------------------------------------

## 6. Query logs with LogQL

Open **Grafana → Explore**, select Loki, and use Code mode to enter
LogQL queries.

The following examples assume Promtail is successfully collecting Docker
JSON log files and attaching the labels shown in the configuration.

### 6.1 Stream selector --- all Docker logs

``` logql
{job="docker"}
```

Selects streams with the label `job="docker"`.

### 6.2 Filter by container name

``` logql
{container_name="prometheus"}
```

This works only if `container_name` is actually attached as a label. The
basic static-file configuration above explicitly adds `job`, but does
not itself guarantee a `container_name` label. Inspect available labels
before using it.

### 6.3 Keyword search

``` logql
{job="docker"} |= "error"
```

`|=` keeps log lines containing the case-sensitive text `error`.

For case-insensitive matching:

``` logql
{job="docker"} |~ "(?i)error"
```

### 6.4 Negative filter

``` logql
{job="docker"} != "health"
```

Excludes log lines containing `health`.

### 6.5 Regex filter

``` logql
{job="docker"} |~ "status=[45]\\d{2}"
```

Matches lines containing a status value in the 4xx or 5xx range, such as
`status=404` or `status=500`.

### 6.6 Count log lines over time

``` logql
count_over_time({job="docker"}[5m])
```

Counts matching log lines in each five-minute range.

### 6.7 Rate of logs per second

``` logql
rate({job="docker"}[5m])
```

Calculates the per-second rate of matching log entries over the
five-minute range.

### 6.8 Top containers by log volume

``` logql
topk(5, sum by (container_name) (rate({job="docker"}[5m])))
```

Ranks containers by log rate. This query requires a `container_name`
label to exist on the streams.

### Exercise A --- Find error logs from notes-app in the last hour

If `container_name` is the actual label used for the application
container, run:

``` logql
{container_name="notes-app"} |= "error"
```

Set Grafana's time picker to **Last 1 hour**.

For case-insensitive matching:

``` logql
{container_name="notes-app"} |~ "(?i)error"
```

### Exercise B --- Count error lines per minute

``` logql
sum(
  count_over_time(
    {container_name="notes-app"} |= "error" [1m]
  )
)
```

This counts matching error lines in one-minute windows and sums the
counts across matching streams. Set the Grafana time range to **Last 1
hour** to inspect the counts throughout that period.

> **Important:** The label name must match the labels actually present
> in Loki. If the query returns no data, inspect the label browser and
> adapt the selector. `|=` is case-sensitive; use the regex version for
> case-insensitive matching.

------------------------------------------------------------------------

## 7. Correlate metrics and logs in Grafana

The benefit of observability is being able to investigate a metric
anomaly and inspect the logs from the same time window.

### Add a logs panel

1.  Open the Day 74 dashboard.
2.  Add a new visualization.
3.  Select Loki as the datasource.
4.  Use the query:

``` logql
{job="docker"}
```

5.  Select the **Logs** visualization.
6.  Set the panel title to `Container Logs`.
7.  Save the dashboard.

### Use Explore split view

1.  Open **Explore**.
2.  Select the split view option.
3.  In the left pane, select Prometheus and run:

``` promql
rate(container_cpu_usage_seconds_total{name="notes-app"}[5m])
```

4.  In the right pane, select Loki and run a stream selector matching
    the actual notes-app label. For example:

``` logql
{container_name="notes-app"}
```

5.  Compare CPU activity with log output over the same time range.

### Why metrics and logs together help incident response

Metrics can reveal an unusual CPU, memory, or latency pattern. Logs can
provide application-level context around the same period, such as errors
or failed operations. Keeping both in Grafana reduces the need to switch
between separate tools and makes it easier to investigate a shared time
window.

------------------------------------------------------------------------

## 8. Troubleshooting: Loki shows no labels or logs

If Grafana's Loki label browser says **No labels found**, first
determine whether Loki is healthy and whether Promtail is actually
running and shipping logs.

### Step 1 --- Check all services, including stopped containers

``` bash
docker compose ps -a
```

Check Promtail specifically:

``` bash
docker compose ps -a promtail
```

`docker compose config --services` only lists services declared in
Compose. It does not prove that a container is running.

### Step 2 --- Check Loki readiness

``` bash
curl http://localhost:3100/ready
```

If the response says the ingester is waiting through its startup grace
period, wait briefly and retry.

### Step 3 --- Check labels

``` bash
curl -s http://localhost:3100/loki/api/v1/labels
```

A successful response with no label data means Loki has not yet indexed
streams with labels. This is consistent with no logs having been
ingested.

### Step 4 --- Inspect Promtail logs

``` bash
docker compose logs --tail=100 promtail
```

Look for configuration errors, missing log files, permission errors, or
failed pushes to Loki.

### Step 5 --- Check application logs

``` bash
docker logs notes-app --since 1h
```

This confirms whether the application has emitted Docker logs during the
selected period.

### Step 6 --- Check Promtail configuration

Confirm that the Loki push URL is:

``` yaml
clients:
  - url: http://loki:3100/loki/api/v1/push
```

Confirm that the Docker log directory is mounted into Promtail and that
the configured `__path__` matches the mounted path:

``` yaml
__path__: /var/lib/docker/containers/*/*-json.log
```

### Observed troubleshooting state during this exercise

During the EC2 troubleshooting session:

-   `curl http://localhost:3100/ready` initially returned
    `Ingester not ready: waiting for 15s after being ready`.
-   After waiting 20 seconds, the endpoint returned `ready`.
-   The labels endpoint returned `{"status":"success"}` without a `data`
    array.
-   `docker compose config --services` listed `promtail`.
-   The displayed `docker compose ps` output did not show a Promtail
    container.

**Interpretation:** Loki became ready, but no indexed labels were
visible. Promtail's runtime state and logs still need to be checked. Do
not mark log ingestion as complete until Promtail is running, logs are
being pushed, and Loki returns labels and log results.

Useful diagnostic commands:

``` bash
docker compose ps -a promtail
docker compose logs --tail=100 promtail
find . -iname "*promtail*"
```

------------------------------------------------------------------------

## 9. Loki vs ELK

  -----------------------------------------------------------------------
  Area                    Loki                    ELK / Elastic Stack
  ----------------------- ----------------------- -----------------------
  Indexing approach       Indexes labels; stores  Supports indexing and
                          log content in chunks   searching log content

  Resource profile        Often lighter for       Can require more
                          label-oriented use      resources for indexing
                                                  and search

  Query language          LogQL                   Elasticsearch Query DSL
                                                  / KQL, depending on
                                                  interface

  Grafana integration     Native datasource       Integration available

  Best fit                Cost-conscious          Advanced full-text
                          observability and       search and search-heavy
                          label-based log         workflows
                          exploration             
  -----------------------------------------------------------------------

The best choice depends on log volume, search requirements, operational
skills, and infrastructure budget.

------------------------------------------------------------------------

## 10. Completion checklist

-   [ ] Loki container is running.
-   [ ] Loki readiness endpoint returns `ready`.
-   [ ] Promtail container is running.
-   [ ] Promtail can read Docker container log files.
-   [ ] Promtail can push logs to Loki.
-   [ ] Loki label API returns one or more labels.
-   [ ] Loki datasource is configured in Grafana.
-   [ ] `{job="docker"}` returns log lines.
-   [ ] Five or more LogQL queries have been tested.
-   [ ] Notes-app error query has been tested.
-   [ ] Error count-per-minute query has been tested.
-   [ ] Grafana dashboard includes a container logs panel.
-   [ ] Metrics and logs have been compared in Explore split view.


### Loki datasource

![alt text](<Screenshot 2026-12-25 100836.png>)

### Container logs in Grafana Explore

![Container logs](screenshots/grafana-explore-container-logs.png)

### Error query

![LogQL error query](screenshots/logql-error-query.png)

### Metrics and logs side by side

![alt text](<Screenshot 2026-12-25 102217.png>)