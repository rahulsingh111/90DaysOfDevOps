# Day 74 --- Node Exporter, cAdvisor, and Grafana Dashboards

> **Goal:** Extend the Prometheus stack so it monitors the host machine
> and Docker containers, then visualize the metrics in Grafana.

## Overview

Prometheus can scrape its own metrics, but a useful observability stack
also needs visibility into:

-   **Host health:** CPU, memory, disk, filesystem, and network usage.
-   **Container health:** CPU, memory, and network usage for individual
    Docker containers.
-   **Dashboards:** A visual overview of the system rather than relying
    only on raw PromQL queries.

This setup adds:

  Component       Purpose                                Default port
  --------------- ----------------------------------- ---------------
  Prometheus      Scrapes and stores metrics                   `9090`
  Node Exporter   Exposes Linux host metrics                   `9100`
  cAdvisor        Exposes Docker container metrics             `8080`
  Grafana         Dashboards and visualization                 `3000`
  notes-app       Application from the previous day     As configured

## Architecture

``` text
                     +----------------------+
                     |       Grafana        |
                     |       :3000          |
                     +----------+-----------+
                                |
                                | Prometheus datasource
                                v
                     +----------------------+
                     |      Prometheus      |
                     |        :9090         |
                     +---+--------+---------+
                         |        |
              scrape     |        | scrape
                         |        |
              +----------+--+  +--+-----------+
              | Node Exporter|  |   cAdvisor   |
              |    :9100     |  |    :8080     |
              +--------------+  +--------------+
                    |                  |
              Host metrics      Container metrics
```

Prometheus and the exporters should be attached to the same Docker
Compose network. In Grafana, use `http://prometheus:9090` as the
datasource URL when the Prometheus service is named `prometheus` in
Compose.

------------------------------------------------------------------------

## 1. Add Node Exporter for host metrics

Node Exporter exposes Linux system metrics in Prometheus format.

### Docker Compose service

Add this service to the existing `docker-compose.yml`:

``` yaml
  node-exporter:
    image: prom/node-exporter:latest
    container_name: node-exporter
    ports:
      - "9100:9100"
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    command:
      - '--path.procfs=/host/proc'
      - '--path.sysfs=/host/sys'
      - '--path.rootfs=/rootfs'
      - '--collector.filesystem.mount-points-exclude=^/(sys|proc|dev|host|etc)($$|/)'
    restart: unless-stopped
```

### Why these mounts are required

-   `/proc`: kernel and process information, including CPU and memory
    statistics.
-   `/sys`: hardware, device, and kernel information.
-   `/`: filesystem information, mounted read-only so the exporter can
    inspect disk usage without modifying host files.

### Prometheus scrape configuration

Add the Node Exporter job to the existing `prometheus.yml`:

``` yaml
scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["prometheus:9090"]

  - job_name: "node-exporter"
    static_configs:
      - targets: ["node-exporter:9100"]
```

> If your existing Prometheus configuration uses a different target for
> its own service, retain the working target. The important addition
> here is the `node-exporter` job.

### Verify Node Exporter

Start or update the stack:

``` bash
docker compose up -d
```

Check that the exporter responds:

``` bash
curl http://localhost:9100/metrics | head -20
```

Open the Prometheus Targets page:

``` text
http://<EC2-PUBLIC-IP>:9090/targets
```

The `node-exporter` target should show **UP**.

### Useful host PromQL queries

``` promql
# CPU idle time by core
node_cpu_seconds_total{mode="idle"}

# Total memory
node_memory_MemTotal_bytes

# Available memory
node_memory_MemAvailable_bytes

# Memory usage percentage
(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100

# Filesystem usage percentage
(1 - node_filesystem_avail_bytes / node_filesystem_size_bytes) * 100

# Network bytes received per second
rate(node_network_receive_bytes_total[5m])
```

------------------------------------------------------------------------

## 2. Add cAdvisor for container metrics

cAdvisor (Container Advisor) collects resource usage and performance
information for running containers.

### Docker Compose service

Add this service to `docker-compose.yml`:

``` yaml
  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    container_name: cadvisor
    ports:
      - "8080:8080"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
    restart: unless-stopped
```

### Why these mounts are required

-   `/var/run/docker.sock`: allows cAdvisor to discover and query Docker
    containers. Even when mounted read-only, access to the Docker socket
    is security-sensitive.
-   `/sys`: provides kernel and cgroup statistics.
-   `/var/lib/docker/`: provides container filesystem information.

### Add cAdvisor to Prometheus

Add this job under `scrape_configs` in `prometheus.yml`:

``` yaml
  - job_name: "cadvisor"
    static_configs:
      - targets: ["cadvisor:8080"]
```

The complete scrape configuration should include Prometheus itself, Node
Exporter, and cAdvisor. For example:

``` yaml
scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["prometheus:9090"]

  - job_name: "node-exporter"
    static_configs:
      - targets: ["node-exporter:9100"]

  - job_name: "cadvisor"
    static_configs:
      - targets: ["cadvisor:8080"]
```

Apply the changes:

``` bash
docker compose up -d
```

Open the cAdvisor interface:

``` text
http://<EC2-PUBLIC-IP>:8080
```

### Useful container PromQL queries

``` promql
# CPU usage per named container
rate(container_cpu_usage_seconds_total{name!=""}[5m])

# Memory usage per named container
container_memory_usage_bytes{name!=""}

# Network receive rate per named container
rate(container_network_receive_bytes_total{name!=""}[5m])

# Three containers using the most memory
topk(3, container_memory_usage_bytes{name!=""})
```

The `{name!=""}` filter excludes entries without a container name.

### Node Exporter vs cAdvisor

  -----------------------------------------------------------------------
  Area                    Node Exporter           cAdvisor
  ----------------------- ----------------------- -----------------------
  Main purpose            Host-level monitoring   Container-level
                                                  monitoring

  Scope                   Linux machine           Docker containers

  Typical metrics         CPU, RAM, disk,         Container CPU, memory,
                          filesystem, network     network

  Metric prefixes         `node_`                 `container_`

  Use when                You need to understand  You need to identify
                          machine health          resource usage by
                                                  container
  -----------------------------------------------------------------------

**When to use each:** Use Node Exporter to understand whether the
EC2/Linux host is healthy. Use cAdvisor to identify which container is
consuming resources. In a containerized environment, they complement one
another.

------------------------------------------------------------------------

## 3. Set up Grafana

Grafana provides dashboards, visualizations, and alerting.

### Docker Compose service

Add Grafana to `docker-compose.yml`:

``` yaml
  grafana:
    image: grafana/grafana-enterprise:latest
    container_name: grafana
    ports:
      - "3000:3000"
    volumes:
      - grafana_data:/var/lib/grafana
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=${GRAFANA_ADMIN_PASSWORD}
    restart: unless-stopped
```

Add the persistent volume to the top-level `volumes` section, retaining
any existing volumes:

``` yaml
volumes:
  prometheus_data:
  grafana_data:
```

Create a `.env` file beside the Compose file:

``` dotenv
GRAFANA_ADMIN_PASSWORD=replace-with-a-strong-unique-password
```

Protect the file and do not commit it:

``` bash
chmod 600 .env
```

Add this to `.gitignore`:

``` gitignore
.env
```

> **Security:** The original exercise example uses `admin` / `admin123`.
> Do not use those credentials in a deployed environment. Keep
> credentials out of Git. Also avoid exposing Grafana, Prometheus, Node
> Exporter, or cAdvisor publicly; restrict access with security
> groups/firewall rules or use a private access method such as an SSH
> tunnel or VPN.

Start the stack:

``` bash
docker compose up -d
```

Open Grafana:

``` text
http://<EC2-PUBLIC-IP>:3000
```

Sign in with the admin username and the password configured in `.env`.

### Configure Prometheus as a datasource manually

1.  Open **Connections → Data sources**.
2.  Select **Add data source**.
3.  Choose **Prometheus**.
4.  Set the URL to `http://prometheus:9090`.
5.  Select **Save & Test**.

Use the Compose service name `prometheus`, not `localhost`, because
Grafana and Prometheus communicate over the Compose network.

------------------------------------------------------------------------

## 4. Build a Grafana dashboard

Create a dashboard using **Dashboards → New → New dashboard → Add
visualization**. Select Prometheus as the datasource.

Create the following panels:

### Panel 1 --- CPU Usage

-   Visualization: Gauge
-   Title: `CPU Usage %`
-   Suggested thresholds: green below 60, yellow from 60 to 80, red at
    or above 80.

``` promql
100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

### Panel 2 --- Memory Usage

-   Visualization: Gauge
-   Title: `Memory Usage %`

``` promql
(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100
```

### Panel 3 --- Container CPU Usage

-   Visualization: Time series
-   Title: `Container CPU Usage`
-   Legend: `{{name}}`

``` promql
rate(container_cpu_usage_seconds_total{name!=""}[5m]) * 100
```

### Panel 4 --- Container Memory

-   Visualization: Bar chart
-   Title: `Container Memory (MB)`
-   Legend: `{{name}}`

``` promql
container_memory_usage_bytes{name!=""} / 1024 / 1024
```

### Panel 5 --- Root Disk Usage

-   Visualization: Stat
-   Title: `Disk Usage %`

``` promql
(1 - node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100
```

Save the dashboard as:

``` text
DevOps Observability Overview
```

------------------------------------------------------------------------

## 5. Provision the Grafana datasource with YAML

Provisioning makes the datasource configuration repeatable and suitable
for version control. It avoids manually recreating the datasource after
a fresh deployment.

Create the directory structure:

``` bash
mkdir -p grafana/provisioning/datasources
mkdir -p grafana/provisioning/dashboards
```

Create `grafana/provisioning/datasources/datasources.yml`:

``` yaml
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    editable: false
```

Mount the provisioning directory in the Grafana service:

``` yaml
  grafana:
    image: grafana/grafana-enterprise:latest
    container_name: grafana
    ports:
      - "3000:3000"
    volumes:
      - grafana_data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=${GRAFANA_ADMIN_PASSWORD}
    restart: unless-stopped
```

Apply the update:

``` bash
docker compose up -d grafana
```

Check **Connections → Data sources**. Prometheus should be provisioned
automatically.

### Why YAML provisioning is better

-   **Repeatability:** the same datasource can be recreated
    consistently.
-   **Version control:** configuration can be reviewed and tracked in
    Git.
-   **Automation:** a new environment does not require manual UI setup.
-   **Consistency:** development, staging, and production can use the
    same configuration pattern.
-   **Reduced manual errors:** service URLs and datasource settings are
    defined once.

------------------------------------------------------------------------

## 6. Import community dashboards

Grafana supports importing community dashboards.

### Node Exporter Full

1.  Go to **Dashboards → New → Import**.
2.  Enter dashboard ID **1860**.
3.  Select your Prometheus datasource.
4.  Click **Import**.

This dashboard visualizes Node Exporter metrics such as CPU, memory,
disk, and network usage.

### Docker monitoring via cAdvisor

Repeat the import process using dashboard ID **193**, then select
Prometheus as the datasource.

Explore the container-level panels and compare them with the metrics
from your custom dashboard.

------------------------------------------------------------------------

## 7. Verification checklist

Run:

``` bash
docker compose ps
```

Check the exporter endpoints:

``` bash
curl -s http://localhost:9100/metrics | head
curl -s http://localhost:8080/metrics | head
```



## 8. Screenshots for the GitHub submission


### Prometheus targets

![alt text](image.png)

### Custom Grafana dashboard

![alt text](image-1.png)

### Node Exporter Full dashboard

![alt text](image-2.png)


## Key takeaways

-   Node Exporter provides host-level metrics.
-   cAdvisor provides container-level metrics.
-   Prometheus scrapes and stores metrics from both exporters.
-   Grafana visualizes Prometheus metrics in dashboards.
-   YAML provisioning makes datasource setup repeatable and automatable.
-   Monitoring both the host and its containers provides a more complete
    view of infrastructure health.

## Learn in Public

Suggested LinkedIn update:

> Added Node Exporter for host metrics and cAdvisor for container
> metrics to my Prometheus observability stack. Built a Grafana
> dashboard covering CPU, memory, disk, and per-container resource
> usage. Also explored datasource provisioning with YAML and imported
> the community Node Exporter Full dashboard.

`#90DaysOfDevOps` `#DevOpsKaJosh` `#Prometheus` `#Grafana` `#Docker`
`#DevOps`

------------------------------------------------------------------------

**Reference:** [Observability for
DevOps](https://github.com/LondheShubham153/observability-for-devops)
