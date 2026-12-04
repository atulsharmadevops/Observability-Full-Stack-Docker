# Observability Stack: Metrics, Logs and Traces with Docker Compose

[![CI](../../actions/workflows/ci.yml/badge.svg)](../../actions/workflows/ci.yml)

### What is observability? How is it different from traditional monitoring?
**Ans.** These terms are often used interchangeably, but they answer different questions:
| | Monitoring | Observability |
|---|---|---|
| **Question** | *When* is something wrong? | *Why* is something wrong? |
| **Approach** | Alerts and thresholds | Exploration, querying, correlation |
| **Example** | "Error rate exceeded 5%" | "The payment service timed out calling the DB" |

### The Three Pillars of Observability:
**Metrics** - Numerical measurements over time: CPU usage, request count, error rate.<br>
**Tools**: Prometheus, Datadog, CloudWatch
 
**Logs** - Timestamped text records of events: application output, error messages, stack traces.<br>
**Tools**: Loki, ELK Stack, Fluentd
 
**Traces** - The journey of a single request across multiple services.<br>
**Tools**: OpenTelemetry, Jaeger, Zipkin

### Why do DevOps engineers need all three?
**Ans.** Each pillar answers a different part of the same incident:
- **Metrics** tells *what* is broken → high error rate on `/api/users`
- **Logs** tells *why* it broke → stack trace showing a database timeout
- **Traces** tells *where* it broke → the payment service call took 12 seconds


### The Architecture We're Building
 Over the next five days, this is the full observability stack:
```
[Your App]  ──── metrics ──► [Prometheus]       ──► [Grafana Dashboards]
[Your App]  ──── logs    ──► [Promtail]         ──► [Loki] ──► [Grafana]
[Your App]  ──── traces  ──► [OTEL Collector]   ──► [Grafana / Debug]
[Host]      ──── metrics ──► [Node Exporter]    ──► [Prometheus]
[Docker]    ──── metrics ──► [cAdvisor]         ──► [Prometheus]
```

## Architecture

```mermaid
flowchart LR
    subgraph Sources
        APP[notes-app]
        HOST[Host]
        DOCKER[Docker containers]
    end

    APP -- "/metrics (scrape)" --> PROM[Prometheus]
    HOST --> NE[Node Exporter] -- scrape --> PROM
    DOCKER --> CA[cAdvisor] -- scrape --> PROM
    APP -- "OTLP traces + metrics" --> OTEL[OTEL Collector]
    OTEL -- "Prometheus exporter :8889" --> PROM
    OTEL -- "traces (debug exporter)" --> OUT[(collector stdout)]
    DOCKER -- "container logs" --> PT[Promtail] --> LOKI[Loki]

    PROM --> GRAF[Grafana]
    LOKI --> GRAF
    PROM -- "alert rules" --> ALERTS[Alerts]
```

## 1. Prerequisites to Install
### Update the VM
```shell
sudo apt update
sudo apt upgrade -y
```

### Install Essential Utilities
```shell
sudo apt install -y \
curl \
wget \
git \
vim \
nano \
unzip \
jq \
htop \
tree \
net-tools
```
Verify:
```shell
git --version
curl --version
htop --version
```

### Install Docker
```shell
sudo apt install -y docker.io
```
Enable Docker:
```shell
sudo systemctl enable docker
sudo systemctl start docker
```
Check:
```shell
docker --version
```
Allow Current User to Run Docker
```shell
sudo usermod -aG docker $USER
```
Apply group changes:
```shell
newgrp docker
```
Verify:
```shell
docker ps
```
No sudo should be required.

### Install Docker Compose Plugin

Add Docker's official repo (recommended)
```bash
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt install -y docker-compose-plugin
```
Verify
```bash
docker compose version
```

## 2. Set Up Prometheus with Docker
Create a project directory for this entire observability block - we will keep adding to it over the next 5 days.

### Create Project Directory
We’ll keep all observability files in one place for the next 5 days.
```bash
mkdir observability-stack && cd observability-stack
```

### Create Prometheus Configuration
Prometheus needs a config file (`prometheus.yml`) to know what endpoints to scrape.
`prometheus.yml`
```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]
```
| Field | Purpose |
|---|---|
| `scrape_interval` | How often Prometheus pulls metrics from targets (15s) |
| `evaluation_interval` | How often Prometheus evaluates alerting rules (15s) |
| `job_name` | Logical name for a group of targets |
| `targets` | Endpoints Prometheus scrapes (here, itself at `localhost:9090`) |

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/13df300e6657d446030231a3815d9aa60bef1978/2026/day-73/Screenshots/Screenshot%20(4409).png)

### Create Docker Compose File
Now let’s define how Prometheus runs inside Docker (`docker-compose.yml`).
```yaml
services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
    restart: unless-stopped

volumes:
  prometheus_data:
```
- **image** → official Prometheus Docker image.
- **ports** → maps container port 9090 to host port 9090.
- **volumes** → mounts config + persistent data storage.
- **restart: unless-stopped** → ensures Prometheus auto-restarts if it crashes.

The named volume `prometheus_data` persists metric history across container restarts. Without it, all historical data is lost whenever the container is recreated.

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/13df300e6657d446030231a3815d9aa60bef1978/2026/day-73/Screenshots/Screenshot%20(4411).png)

### Start Prometheus
```bash
docker compose up -d
```
- `-d` → detached mode (runs in background).
- Docker will pull the Prometheus image if not already present.

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/13df300e6657d446030231a3815d9aa60bef1978/2026/day-73/Screenshots/Screenshot%20(4413).png)

Verify the container is running:
```bash
docker ps
# Expected: container named 'prometheus' with port 9090 mapped
```

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/13df300e6657d446030231a3815d9aa60bef1978/2026/day-73/Screenshots/Screenshot%20(4416).png)

### Access Prometheus UI
Open our browser:
```Code
http://localhost:9090
```

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/13df300e6657d446030231a3815d9aa60bef1978/2026/day-73/Screenshots/Screenshot%20(4420).png)

We should see the **Prometheus web UI**.
- Navigate to **Status > Targets**.
- We should see **one target (prometheus)**.
- State should be **UP** (green).

  ![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/13df300e6657d446030231a3815d9aa60bef1978/2026/day-73/Screenshots/Screenshot%20(4424).png)

## 3. Understand Prometheus Concepts
### How Prometheus Works
Prometheus uses a **pull-based model** - it reaches out to scrape targets at regular intervals, rather than waiting for targets to push data to it. Each scraped endpoint is called a **scrape target**.
 
### Metric Types
| Type | Behaviour | Example |
|---|---|---|
| **Counter** | Only goes up (total requests served, total errors) | `http_requests_total`, `errors_total` |
| **Gauge** | Increases and decreases (current CPU usage, memory in use, active connections) | `memory_usage_bytes`, `active_connections` |
| **Histogram** | Distribution of values in configurable buckets | Request duration bucketed as <100ms, <500ms, <1s |
| **Summary** | Similar to histogram, but percentiles calculated client-side | p50, p95, p99 latency |

### Labels and Time Series 
**Labels** are key-value pairs that add dimensions to a metric:
```
http_requests_total{method="GET", status="200", handler="/api/users"}
```
A **time series** is a unique combination of a metric name and a set of labels. Labels let us slice and filter data without creating separate metrics.

### Open Prometheus Graph UI
- Go to: http://localhost:9090/graph
- This is the query interface where we can run [PromQL](docs/promql-guide.md) queries and visualize results.

We should see a text box for queries and options to view results as a graph or table.

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/13df300e6657d446030231a3815d9aa60bef1978/2026/day-73/Screenshots/Screenshot%20(4427).png)

### Run Queries in Prometheus
Run these queries one by one in the Graph UI:

```
# How many metrics is Prometheus collecting about itself?
count({__name__=~".+"})
```

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/13df300e6657d446030231a3815d9aa60bef1978/2026/day-73/Screenshots/Screenshot%20(4430).png)

```
# How much memory is Prometheus using?
process_resident_memory_bytes
```

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/13df300e6657d446030231a3815d9aa60bef1978/2026/day-73/Screenshots/Screenshot%20(4434).png)

```
# Total HTTP requests to the Prometheus server
prometheus_http_requests_total
```

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/13df300e6657d446030231a3815d9aa60bef1978/2026/day-73/Screenshots/Screenshot%20(4437).png)
![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/13df300e6657d446030231a3815d9aa60bef1978/2026/day-73/Screenshots/Screenshot%20(4438).png)

```
# Break it down by handler
prometheus_http_requests_total{handler="/api/v1/query"}
```

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/13df300e6657d446030231a3815d9aa60bef1978/2026/day-73/Screenshots/Screenshot%20(4440).png)

We should see numeric results in the **Console tab** and graphs in the **Graph tab**.

### What is the difference between a counter and a gauge? Give one real-world example of each.
**Counter** → only increases.
- Example: `http_requests_total` → counts total requests served.
- Real-world analogy: Odometer in a car (always goes up).

**Gauge** → goes up and down.
- Example: `process_resident_memory_bytes` → memory usage fluctuates.
- Real-world analogy: Speedometer in a car (can increase or decrease).

## 4. Learn PromQL Basics
PromQL (Prometheus Query Language) is how we interrogate our metrics data. All queries run from `http://localhost:9090/graph`.

### Open the Graph UI
- Go to http://localhost:9090/graph.
- This is where we’ll type PromQL queries and see results as **Console output** or **Graphs**.

We should see a text box at the top and options for Graph and Console.

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/13df300e6657d446030231a3815d9aa60bef1978/2026/day-73/Screenshots/Screenshot%20(4444).png)
![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/13df300e6657d446030231a3815d9aa60bef1978/2026/day-73/Screenshots/Screenshot%20(4447).png)
![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/13df300e6657d446030231a3815d9aa60bef1978/2026/day-73/Screenshots/Screenshot%20(4450).png)
![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/13df300e6657d446030231a3815d9aa60bef1978/2026/day-73/Screenshots/Screenshot%20(4453).png)

### Run Basic Queries
#### 1. Instant Vector
Returns the current value for each matching time series:
```promql
up
```
- Returns `1` if the target is healthy, `0` if down. We'll see one result per scrape target.
- Our Prometheus target should show `1`.

  ![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/13df300e6657d446030231a3815d9aa60bef1978/2026/day-73/Screenshots/Screenshot%20(4458).png)

#### 2. Range Vector
Returns all values collected over a time window:
 ```promql
prometheus_http_requests_total[5m]
```
- Useful for inspecting raw samples and feeding into functions like `rate()`.
- We should see multiple values plotted over time.

  ![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/13df300e6657d446030231a3815d9aa60bef1978/2026/day-73/Screenshots/Screenshot%20(4462).png)
  ![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/13df300e6657d446030231a3815d9aa60bef1978/2026/day-73/Screenshots/Screenshot%20(4464).png)

#### 3. Rate Function
Converts a monotonically increasing counter into a per-second rate:
```promql
rate(prometheus_http_requests_total[5m])
```
- Because counters only go up, raw counter values are rarely useful on their own. `rate()` makes them meaningful by showing how fast the counter is increasing.
- We’ll see a smooth line showing requests per second.

  ![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/13df300e6657d446030231a3815d9aa60bef1978/2026/day-73/Screenshots/Screenshot%20(4466).png)
  ![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/13df300e6657d446030231a3815d9aa60bef1978/2026/day-73/Screenshots/Screenshot%20(4469).png)
  ![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/65b65ce017b93a224124740f28f34bda9a6c534c/2026/day-73/Screenshots/Screenshot%20(4700).png)

#### 4. Aggregation
```promql
sum(rate(prometheus_http_requests_total[5m]))
```
- Sum across all label combinations to get a single aggregate value.
- Useful for overall traffic.

  ![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/13df300e6657d446030231a3815d9aa60bef1978/2026/day-73/Screenshots/Screenshot%20(4471).png)

We’ll see a single value representing total request rate.

#### 5. Label Filtering
```promql
prometheus_http_requests_total{code="200"}
prometheus_http_requests_total{code!="200"}
```
- First query → only 200 OK requests.

  ![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/13df300e6657d446030231a3815d9aa60bef1978/2026/day-73/Screenshots/Screenshot%20(4475).png)
  ![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/13df300e6657d446030231a3815d9aa60bef1978/2026/day-73/Screenshots/Screenshot%20(4478).png)

- Second query → everything except 200.

  ![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/13df300e6657d446030231a3815d9aa60bef1978/2026/day-73/Screenshots/Screenshot%20(4480).png)

We’ll see filtered results by HTTP status code.

#### 6. Arithmetic
```promql
process_resident_memory_bytes / 1024 / 1024
```
- Converts bytes → MB.
- Handy for readability.

  ![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/13df300e6657d446030231a3815d9aa60bef1978/2026/day-73/Screenshots/Screenshot%20(4485).png)

We’ll see memory usage in MB.

#### 7. Top-K
```promql
topk(5, prometheus_http_requests_total)
```
- Shows top 5 metrics by value.
- Great for spotting heavy hitters.

  ![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/13df300e6657d446030231a3815d9aa60bef1978/2026/day-73/Screenshots/Screenshot%20(4489).png)

We’ll see the top 5 request handlers.

### Write a PromQL query that shows the per-second rate of non-200 HTTP requests to Prometheus over the last 5 minutes.
```promql
rate(prometheus_http_requests_total{code!="200"}[5m])
```

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/13df300e6657d446030231a3815d9aa60bef1978/2026/day-73/Screenshots/Screenshot%20(4491).png)

This tells us how quickly errors (non-200s) are accumulating - a key signal for alerting.

## 5. Add Node Exporter as a Scrape Target
 
Prometheus becomes useful when it monitors something beyond itself. Add **Node Exporter**, which exposes host metrics (CPU, memory, disk, network) in Prometheus format.
 
> **Note:** We first tried `trainwithshubham/notes-app` as the target, but it is a Django + React app with no `/metrics` route. Prometheus marks it **DOWN** with `404 Not Found`. A target must expose metrics in Prometheus format, so we use Node Exporter instead.

### Update `docker-compose.yml`
Add `node-exporter` alongside Prometheus:
```yaml
services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
    restart: unless-stopped

  node-exporter:
    image: prom/node-exporter:latest
    container_name: node-exporter
    ports:
      - "9100:9100"
    restart: unless-stopped

volumes:
  prometheus_data:
```

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/13df300e6657d446030231a3815d9aa60bef1978/2026/day-73/Screenshots/Screenshot%20(4505).png)

### Update `prometheus.yml`
Tell Prometheus to scrape Node Exporter:
```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: "node-exporter"
    static_configs:
      - targets: ["node-exporter:9100"]
```

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/13df300e6657d446030231a3815d9aa60bef1978/2026/day-73/Screenshots/Screenshot%20(4508).png)

Notice that the Node Exporter target uses the container name (`node-exporter:9100`) rather than `localhost`. Inside Docker's network, containers resolve each other by name.

### Restart the Stack
Apply changes by restarting:
```bash
docker compose up -d
```

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/13df300e6657d446030231a3815d9aa60bef1978/2026/day-73/Screenshots/Screenshot%20(4515).png)

Why the extra restart? `docker compose up -d` only recreates containers whose Compose definition changed. Editing `prometheus.yml` does not change the Compose definition, and Prometheus reads that file only at startup, so it must be restarted to see the new job.
 
Run `docker ps`. We should see both `prometheus` and `node-exporter` running.

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/65b65ce017b93a224124740f28f34bda9a6c534c/2026/day-73/Screenshots/Screenshot%20(4702).png)

### Verify in Prometheus UI
- Open http://localhost:9090 **→ Status > Targets**.
- We should now see **two targets**:
    - `prometheus` (scraping itself).
    - `node-exporter` (scraping the host metrics).

- Both should show **UP**. Both targets are green and healthy.

  ![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/13df300e6657d446030231a3815d9aa60bef1978/2026/day-73/Screenshots/Screenshot%20(4518).png)

### Check the Metrics
 
Confirm Node Exporter is serving metrics:
 
```bash
curl -s localhost:9100/metrics | head -n 10
```
 
![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/65b65ce017b93a224124740f28f34bda9a6c534c/2026/day-73/Screenshots/Screenshot%20(4711).png)

Then try these queries in the Graph UI (`http://localhost:9090/graph`):
 
```
# Is each target healthy? (1 = up, 0 = down)
up
```

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/65b65ce017b93a224124740f28f34bda9a6c534c/2026/day-73/Screenshots/Screenshot%20(4715).png)

```
# Available memory in MB
node_memory_MemAvailable_bytes / 1024 / 1024
```

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/65b65ce017b93a224124740f28f34bda9a6c534c/2026/day-73/Screenshots/Screenshot%20(4721).png)

```
# CPU usage in percent, averaged over 5 minutes
100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/65b65ce017b93a224124740f28f34bda9a6c534c/2026/day-73/Screenshots/Screenshot%20(4725).png)

> **Note:** Not all applications expose Prometheus metrics natively. Exporters such as Node Exporter and cAdvisor, and the OpenTelemetry Collector, translate metrics from systems that don't have built-in Prometheus support.

## 6. Explore Data Retention and Storage
Understand how Prometheus stores data:
### Check Disk Usage
Prometheus stores metrics in its **local time‑series database (TSDB)** inside the container at `/prometheus`.

Run:
```bash
docker exec prometheus du -sh /prometheus
```
- `du -sh` → shows disk usage in human‑readable format.
- This tells us how much space Prometheus is currently using for its TSDB. The size depends on how long Prometheus has been running and how many series it scrapes. A fresh setup shows only a few MB (for example `1.1M /prometheus`); a longer-running one may show tens of MB.

We should see output like `50M /prometheus`.

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/13df300e6657d446030231a3815d9aa60bef1978/2026/day-73/Screenshots/Screenshot%20(4531).png)

### Default Retention
By default, Prometheus retains data for **15 days**, after which older blocks are automatically deleted. This prevents unbounded disk growth but means historical analysis is limited to a two-week window.

### Configure Custom Retention
We can override defaults in `docker-compose.yml` under the Prometheus service:
```yaml
command:
  - '--config.file=/etc/prometheus/prometheus.yml'
  - '--storage.tsdb.retention.time=30d'
  - '--storage.tsdb.retention.size=1GB'
```
- `--storage.tsdb.retention.time=30d` → keep data for 30 days.
- `--storage.tsdb.retention.size=1GB` → cap TSDB size at 1GB regardless of time.
- We can use either **time** or **size**, or both. If both are set, whichever limit is reached first triggers deletion of the oldest blocks.

  ![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/13df300e6657d446030231a3815d9aa60bef1978/2026/day-73/Screenshots/Screenshot%20(4539).png)

### Apply and Verify
```bash
# Apply (changing command: recreates the prometheus container)
docker compose up -d

#Confirm the flags were applied
docker compose logs prometheus | grep -i retention
```

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/13df300e6657d446030231a3815d9aa60bef1978/2026/day-73/Screenshots/Screenshot%20(4547).png)

We should see `Container prometheus  Recreated` / `Started`. Our data is kept because it lives in the `prometheus_data` volume.

### Check Retention in the UI
 
Open `http://localhost:9090` and go to **Status > Runtime & Build Information**. Find **Storage retention**; it should read `30d or 1GiB`.
 
**Status > TSDB Status** shows the number of series, label and metric cardinality, and block statistics, but not the retention settings.

  ![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/13df300e6657d446030231a3815d9aa60bef1978/2026/day-73/Screenshots/Screenshot%20(4551).png)

We can confirm Prometheus is applying our retention settings.

### Persistence Test (optional)
 
```bash
docker compose down        # removes containers, keeps the volume
docker compose up -d
docker exec prometheus du -sh /prometheus
```
 
The size should be about the same, and earlier data is still queryable.
 
> **Warning:** Never run `docker compose down -v` unless we want to delete the volume. It wipes all stored metrics.

### What happens when retention is exceeded?
- Prometheus automatically deletes the oldest data blocks.
- Only recent data (within retention window) is available for queries.
- This prevents uncontrolled disk growth.

### Why is a volume mount important for Prometheus data?
- Without a volume, TSDB data lives inside the container filesystem.
- If the container restarts or is removed, **all metrics history is lost**.
- With a mounted volume (`prometheus_data:/prometheus`), data persists across restarts.

The `prometheus_data:/prometheus` volume mount in `docker-compose.yml` is what makes Prometheus production-safe - without it, every restart is a blank slate.


>Prometheus is running and we can query metrics. But right now it is only monitoring itself. In production, we need to monitor two critical things: the **host machine** (CPU, memory, disk, network) and the **Docker containers** running on it.

Today we add Node Exporter for host metrics, cAdvisor for container metrics, and set up Grafana to visualize everything in dashboards instead of raw PromQL.


## 7. Add Node Exporter for Host Metrics
Node Exporter exposes Linux system metrics - CPU, memory, disk, filesystem, network - in Prometheus format via a `/metrics` endpoint.

### Add Node Exporter service
Update our `docker-compose.yml` from Day 73:
>Insert under `services:` block
```yaml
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

### Volume Mounts Explained:
| Mount | Source | Purpose |
|---|---|---|
| `/proc` | Kernel & process info | CPU stats, memory info, process list |
| `/sys` | Hardware & driver details | Device stats, cgroup data |
| `/` | Root filesystem | Disk usage across all mount points |
 
All three are mounted read-only (`:ro`) - Node Exporter never modifies system files.

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(4892).png)

### Update `prometheus.yml`
Prometheus must know to scrape Node Exporter. Add it as a scrape target in `prometheus.yml`:
```yaml
scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: "node-exporter"
    static_configs:
      - targets: ["node-exporter:9100"]
```

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(4893).png)

### Restart the stack
Bring up all containers with the new service.
```bash
docker compose up -d
```
- Wait for containers to start

### Verify Node Exporter
Check if Node Exporter is exposing metrics.
```bash
curl http://localhost:9100/metrics | head -20
```
- Should see metric lines like `# HELP node_cpu_seconds_total`

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(4894).png)

### Check Prometheus Targets
Ensure Prometheus is scraping Node Exporter.
- Open Prometheus UI → `http://localhost:9090/targets`
- Node Exporter should show **UP**

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(4897).png)

### Run sample queries
Test host metrics in Prometheus:
```promql
# CPU: percentage of time spent idle (per core)
node_cpu_seconds_total{mode="idle"}
```

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(4900).png)

```promql
# Memory: total vs available
node_memory_MemTotal_bytes
node_memory_MemAvailable_bytes
```

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(4903).png)
![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(4906).png)

```promql
# Memory usage percentage
(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100
```

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(4909).png)

```promql
# Disk: filesystem usage percentage
(1 - node_filesystem_avail_bytes / node_filesystem_size_bytes) * 100
```

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(4912).png)

```promql
# Network: bytes received per second
rate(node_network_receive_bytes_total[5m])
```

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(4915).png)

## 8. Add cAdvisor for Container Metrics
cAdvisor (Container Advisor) monitors resource usage and performance characteristics of every running Docker container, exposing the data as Prometheus metrics.

### Update docker-compose.yml
Open our `docker-compose.yml` and add this new service block:
```yaml
  cadvisor:
    image: ghcr.io/google/cadvisor:v0.60.5
    container_name: cadvisor
    privileged: true
    ports:
      - "8080:8080"
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /run/containerd/containerd.sock:/run/containerd/containerd.sock:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
      - /dev/disk/:/dev/disk:ro
    restart: unless-stopped
```

### Volume mounts explained:
| Mount | Purpose |
|---|---|
| `/var/run/docker.sock` | Lets cAdvisor discover and query running containers |
| `/sys` | Kernel-level container stats via cgroups |
| `/var/lib/docker/` | Container filesystem layer information |
 
All mounts are **read-only** - cAdvisor never modifies Docker state.

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(4988).png)

### Add Prometheus scrape target
Edit our `prometheus.yml` and add cAdvisor as a Prometheus scrape target:
```yaml
  - job_name: "cadvisor"
    static_configs:
      - targets: ["cadvisor:8080"]
```
- This tells Prometheus to scrape metrics from cAdvisor.

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(4922).png)

### Restart the stack
```bash
docker compose up -d
```

Check containers:
```bash
docker compose ps
```
- We should see `cadvisor` running alongside Prometheus and Node Exporter.

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(4933).png)

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5037).png)

### Verify cAdvisor UI
Open our browser → `http://localhost:8080`

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5005).png)
![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5007).png)
![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5009).png)
![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5012).png)
![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5015).png)
![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5019).png)
![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5023).png)
![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5026).png)
![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5032).png)
![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5034).png)

- Click **Docker Containers** → we’ll see per-container CPU, memory, filesystem stats.
This is a quick sanity check before Prometheus queries.

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5001).png)

### Run Prometheus queries
Go to Prometheus UI (`http://localhost:9090`) and try:
```promql
# CPU usage per container (in seconds)
rate(container_cpu_usage_seconds_total{name!=""}[5m])
```

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5046).png)
![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5047).png)

```promql
# Memory usage per container
container_memory_usage_bytes{name!=""}
```

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5048).png)
![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5051).png)

```promql
# Network received bytes per container
rate(container_network_receive_bytes_total{name!=""}[5m])
```

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5054).png)
![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5057).png)

```promql
# Which container is using the most memory?
topk(3, container_memory_usage_bytes{name!=""})
```

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5060).png)
![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5063).png)

> Note: The `{name!=""}` filter removes aggregated/system-level entries and shows only named containers.

### What is the difference between Node Exporter and cAdvisor? When would you use each?
| Tool	| Scope	Use | Case |
| --- | --- | --- |
| Node Exporter |	Host-level metrics (CPU, memory, disk, network of the machine)	| Monitor server health |
| cAdvisor	| Container-level metrics (CPU, memory, network per container)	| Monitor workloads running inside Docker |

We need both: a healthy host can still have a runaway container, and a healthy container profile can still hide a failing disk.

## 9. Set Up Grafana
Grafana is the visualisation layer. It connects to Prometheus (and later Loki) as a datasource and provides dashboards, alerting, and an exploration UI - no PromQL knowledge required for day-to-day use.

### Add Grafana service
Open our `docker-compose.yml` and add this block:
```yaml
  grafana:
    image: grafana/grafana-enterprise:latest
    container_name: grafana
    ports:
      - "3000:3000"
    volumes:
      - grafana_data:/var/lib/grafana
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=admin123
    restart: unless-stopped
```
- This defines Grafana as a container, exposes it on port **3000**, and sets up a persistent volume for dashboards/config.

### Add Grafana volume
At the bottom of our `docker-compose.yml`, ensure both volumes are declared:
```yaml
volumes:
  prometheus_data:
  grafana_data:
```
- Without the named volume, dashboard configurations and datasource settings are lost on every container restart.

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5075).png)

### Restart the stack
```bash
docker compose up -d
```

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5079).png)

Check containers:
```bash
docker compose ps
```
- We should see **grafana** listed alongside Prometheus, Node Exporter and cAdvisor.

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5083).png)

### Access Grafana and Connect Prometheus
1. Open `http://localhost:3000`

    ![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5092).png)

2. Log in with `admin` / `admin123`

    ![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5098).png)

3. Go to **Connections → Data Sources → Add data source**

    ![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5102).png)

4. Select **Prometheus**

    ![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5112).png)
    ![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5119).png)

5. Set the URL to `http://prometheus:9090`

    ![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5125).png)
    ![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5129).png)

> Use the container name `prometheus`, not `localhost`. Containers communicate over Docker's internal network - `localhost` inside the Grafana container refers to Grafana itself, not Prometheus.
 
6. Click **Save & Test** - we should see: *"Successfully queried the Prometheus API"*

    ![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5130).png)

## 10. Build Your First Dashboard
Create a dashboard that gives an at-a-glance view of host and container health.

### Create a new dashboard
- In Grafana UI (`http://localhost:3000`), log in as `admin/admin123`.
- Go to **Dashboards > New Dashboard > Add Visualization**. If we see an **Add** sidebar instead, click **Panel**, then **Configure visualization**.

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5137).png)
![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5145).png)

For each panel:
- Pick **Prometheus** as the data source.
- In the query area, switch **Builder** to **Code**, paste the query, and click **Run** queries.
- On the right, choose the visualization type and enter the title.
- Go back to the dashboard and add the next panel.

### Panel 1: CPU Usage %
- **Query**:
  ```promql
  100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
  ```
- **Visualization**: Gauge
- **Title**: `CPU Usage %`

  ![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5152).png)

- **Thresholds**:
  - Green < 60
  - Yellow < 80
  - Red ≥ 80

  ![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5150).png)

This shows overall CPU utilization across cores.

### Panel 2: Memory Usage %
- **Query**:
  ```promql
  (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100
  ```
- **Visualization**: Gauge
- **Title**: `Memory Usage %`

  ![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5155).png)

This shows how much memory is consumed vs available.

### Panel 3: Container CPU Usage
- **Query**:
  ```promql
  rate(container_cpu_usage_seconds_total{name!=""}[5m]) * 100
  ```
- **Visualization**: Time series
- **Title**: `Container CPU Usage`
- **Legend**: `{{name}}`

  ![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5176).png)

Each container’s CPU usage plotted over time.

### Panel 4: Container Memory Usage
- **Query**:
  ```promql
  container_memory_usage_bytes{name!=""} / 1024 / 1024
  ```
- **Visualization**: Bar chart
- **Title**: `Container Memory (MB)`
- **Legend**: `{{name}}`

  ![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5184).png)

Shows per-container memory usage in MB.

### Panel 5: Disk Usage %
- **Query**:
  ```promql
  (1 - node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100
  ```
- **Visualization**: Stat
- **Title**: `Disk Usage %`

  ![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5164).png)

Displays root filesystem usage percentage.

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5170).png)

### Save the dashboard
- Click **Save Dashboard**.
- Name it: `DevOps Observability Overview`.

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5187).png)

## 11. Auto-Provision Datasources with YAML
In production, we never configure datasources by clicking through the UI. Provisioning via YAML files makes the setup repeatable, version-controllable, and CI/CD-friendly.

### Create the Provisioning Directory Structure
In our project root:
```bash
mkdir -p grafana/provisioning/datasources
mkdir -p grafana/provisioning/dashboards
```
This sets up the directory structure Grafana expects for provisioning.

### Create `datasources.yml`
`grafana/provisioning/datasources/datasources.yml`:
```yaml
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    editable: false
```
This defines Prometheus as the default datasource.
- `access: proxy` — Grafana queries Prometheus through its own backend, not the browser
- `isDefault: true` — this datasource is pre-selected when creating new panels
- `editable: false` — prevents accidental modification via the UI

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5193).png)

### Update Grafana service in `docker-compose.yml`
Modify our Grafana service block to mount the provisioning directory:
```yaml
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
      - GF_SECURITY_ADMIN_PASSWORD=admin123
    restart: unless-stopped
```
This ensures Grafana reads our YAML provisioning files at startup.

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5196).png)

### Restart Grafana
```bash
docker compose up -d grafana
```
Check logs:
```bash
docker logs grafana | grep "Datasource"
```
We should see Grafana loading the Prometheus datasource automatically.

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5203).png)

### Verify in Grafana UI
- Open `http://localhost:3000`.
- Go to **Connections > Data Sources**.
- Prometheus should already be listed - no manual setup required.

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5211).png)

### Why is provisioning datasources via YAML better than configuring them manually through the UI?
- **Repeatable**: Same config works across environments (dev, staging, prod).
- **Version-controlled**: Stored in Git, changes are tracked.
- **Automated**: No manual clicks, ideal for CI/CD pipelines.
- **Consistent**: Prevents human error and ensures every environment has identical setup.

## 12. Import a Community Dashboard
The Grafana community maintains thousands of pre-built dashboards. Rather than building panels from scratch, import the two most widely used dashboards for this stack.

### Open Grafana Dashboards
- Log in to Grafana (`http://localhost:3000`).
- Go to **Dashboards > New > Import**.

![image alt](https://github.com/atulsharmadevops/90DaysOfDevOps/blob/c08a96eadc9b47a5a998d8374f61631346c0c310/2026/day-74/Screenshots/Screenshot%20(5214).png)

### Import Node Exporter Full Dashboard
- Enter **Dashboard ID: 1860**.
- Select your **Prometheus datasource**.
- Click **Import**.

This is the community standard for host metrics. It includes panels for CPU utilisation, memory pressure, disk I/O, network throughput, and more - all built on the `node_` metrics exposed by Node Exporter.

### Import Docker Monitoring via cAdvisor
- Again, go to **Dashboards > New > Import**.
- Enter **Dashboard ID: 193**.
- Select **Prometheus** as the datasource.
- Click **Import**.

This dashboard focuses on container-level stats using `container_` metrics from cAdvisor. We’ll see per-container CPU, memory, and network usage.

### Explore the dashboards
- Navigate through both dashboards.
- Compare **Node Exporter Full (1860)** for host health vs **Docker Monitoring (193)** for container workloads.
- These dashboards give you immediate visibility without building panels from scratch.

### Verify all services running
```bash
docker compose ps
```
All five services should show **Up**:
| Container | Port | Purpose |
|---|---|---|
| `prometheus` | 9090 | Metrics storage and PromQL |
| `node-exporter` | 9100 | Host-level metrics |
| `cadvisor` | 8080 | Container-level metrics |
| `grafana` | 3000 | Dashboards and visualisation |
| `notes-app` | 8000 | Sample application (from Day 73) |

## Quick start

Requirements: Docker with the Compose plugin (v2).

```bash
git clone <your-repo-url>
cd observability-stack
cp .env.example .env        # optional: set a Grafana password
make up                     # or: docker compose up -d --build
make traffic                # generate requests, errors and slow calls
make validate               # end-to-end smoke test of all 3 pillars
```

| Service | URL | Notes |
|---|---|---|
| Grafana | http://localhost:3000 | `admin` / password from `.env` (default `admin`) |
| Prometheus | http://localhost:9090 | Targets, Alerts, Rules under Status |
| cAdvisor | http://localhost:8080 | Per-container stats |
| Node Exporter | http://localhost:9100/metrics | Host metrics |
| Loki | http://localhost:3100/ready | Query through Grafana Explore |
| Promtail | http://localhost:9080/targets | Discovered log sources |
| OTEL Collector | `:4317` gRPC, `:4318` HTTP | Traces visible via `docker logs otel-collector` |
| notes-app | http://localhost:8000 | `/`, `/api/notes`, `/error`, `/slow`, `/metrics` |

Open Grafana, then **Dashboards > Observability > Production Overview - Observability Stack**. It is provisioned automatically and covers host health, containers, application RED metrics, logs and the telemetry pipeline itself.

## Things to try

1. **Find a failure with all three pillars.** Run `curl localhost:8000/error` a few times.
   Metrics: the 5xx ratio gauge rises. Logs: `{container_name="notes-app"} |= "error"` in Explore. Traces: `docker logs otel-collector 2>&1 | grep -B2 -A12 "GET /error"`.
2. **Trigger an alert.** `docker compose stop notes-app`, wait about 2 minutes, and watch `TargetDown` and `ContainerDown` go Pending then Firing at http://localhost:9090/alerts.
3. **Check retention.** Prometheus keeps 30 days / 1 GB (Status > Runtime & Build Information); Loki keeps 7 days.

See [docs/queries.md](docs/queries.md) for a PromQL/LogQL cheat sheet.

## Repository layout

```
.
├── docker-compose.yml            # 8 services, 3 named volumes
├── Makefile                      # up / down / validate / lint / traffic
├── prometheus/
│   ├── prometheus.yml            # scrape jobs
│   └── alert-rules.yml           # system, availability, application alerts
├── loki/loki-config.yml          # TSDB index, filesystem store, 7d retention
├── promtail/promtail-config.yml  # Docker service discovery + relabeling
├── otel-collector/otel-collector-config.yml
├── grafana/
│   ├── provisioning/             # datasources + dashboard provider
│   └── dashboards/               # Production Overview (JSON)
├── notes-app/                    # instrumented sample service (Python)
├── scripts/                      # generate-traffic.sh, validate.sh
├── docs/                         # query cheat sheet, design decisions
└── .github/workflows/ci.yml      # lint + full-stack smoke test
```

## Alert rules

| Alert | Condition | Severity |
|---|---|---|
| HighCPUUsage | CPU > 80% for 2m | warning |
| HighMemoryUsage | Memory > 85% for 2m | warning |
| HighDiskUsage | Root disk > 90% for 5m | critical |
| TargetDown | any scrape target `up == 0` for 1m | critical |
| ContainerDown | `notes-app` container missing for 1m | critical |
| HighErrorRate | 5xx ratio > 5% for 2m | warning |

## Engineering notes

Highlights; full rationale in [docs/design-decisions.md](docs/design-decisions.md).

- **Reproducible**: pinned image versions, everything provisioned from files, CI validates configs and runs the full stack end to end.
- **Container-aware logging**: Promtail uses Docker service discovery so logs carry `container_name`. A static `/var/lib/docker/containers/*` glob would not.
- **Self-observing pipeline**: the OTEL Collector's own metrics are scraped, so ingest health is on the dashboard.
- **Bounded storage**: retention limits on both Prometheus and Loki.

## Limitations and roadmap

- [ ] Alertmanager for routing alerts to Slack/email
- [ ] Grafana Tempo for persistent trace storage and trace-to-logs links
- [ ] TLS and authentication in front of Prometheus and Loki
- [ ] Kubernetes variant (Helm / kube-prometheus-stack)

This is a single-node development stack. `cAdvisor` runs privileged and some services mount the Docker socket; harden before any shared or production use.

## Cleanup

```bash
make down       # stop, keep data
make destroy    # stop and delete all metrics, logs and dashboards state
```

## License

MIT
