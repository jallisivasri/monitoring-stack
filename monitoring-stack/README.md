# 📊 Production-Grade Infrastructure Monitoring Stack

A full observability platform built with Prometheus, Grafana, and Node Exporter — scraping CPU, memory, disk I/O, network, and service-uptime metrics from Linux hosts, with custom dashboards and SLI/SLO-driven alerting rules.

---

## 📌 Problem Statement

Production systems fail silently. Without proper observability:
- Engineers discover issues **after** users report them
- No visibility into CPU spikes, memory leaks, or disk exhaustion
- Alerts fire too late — after the incident has already impacted production

This stack solves that with **proactive monitoring** — detecting anomalies before they escalate.

---

## 🏗️ Architecture

```
Linux Hosts / Services
        │
        ▼
  Node Exporter          ← Scrapes system metrics (CPU, RAM, Disk, Network)
        │
        ▼
   Prometheus            ← Metrics storage + alerting rules engine
        │
   ┌────┴────┐
   ▼         ▼
 Grafana  Alertmanager   ← Dashboards + threshold-based alerts
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Prometheus | Metrics collection & storage |
| Grafana | Custom dashboards & visualization |
| Node Exporter | Linux system metrics (CPU, RAM, Disk, Network) |
| Alertmanager | Alert routing (email/Slack) |
| Docker Compose | Container orchestration for local deployment |

---

## 📁 Project Structure

```
monitoring-stack/
├── docker-compose.yml           # Spins up entire stack
├── prometheus/
│   ├── prometheus.yml           # Scrape configs & targets
│   └── alert.rules.yml         # Alerting rules (SLI/SLO based)
├── grafana/
│   └── dashboards/
│       └── system-metrics.json  # Pre-built Grafana dashboard
├── alertmanager/
│   └── alertmanager.yml        # Alert routing config
├── docs/
│   └── screenshots/            # Dashboard screenshots
├── .gitignore
└── README.md
```

---

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose installed
- Linux/macOS host (or WSL2 on Windows)

### 1. Clone the repo
```bash
git clone https://github.com/jallisivasri/monitoring-stack.git
cd monitoring-stack
```

### 2. Start the stack
```bash
docker-compose up -d
```

### 3. Access the services

| Service | URL | Credentials |
|---------|-----|-------------|
| Grafana | http://localhost:3000 | admin / admin |
| Prometheus | http://localhost:9090 | — |
| Alertmanager | http://localhost:9093 | — |
| Node Exporter | http://localhost:9100/metrics | — |

### 4. Import the dashboard
- Open Grafana → **Dashboards** → **Import**
- Upload `grafana/dashboards/system-metrics.json`

---

## 📈 Metrics Monitored

| Metric | Description | Alert Threshold |
|--------|-------------|-----------------|
| CPU Usage | % utilization per core | > 85% for 5 min |
| Memory Usage | RAM used vs available | > 90% for 5 min |
| Disk Usage | Disk space per mount | > 80% |
| Disk I/O | Read/write throughput | Spike detection |
| Network I/O | Bytes in/out per interface | Spike detection |
| Service Uptime | Target up/down status | Down > 1 min |

---

## 🔔 Alerting Rules

Alerts are defined using **SLI/SLO-driven thresholds**:

- **HighCPUUsage** — fires when CPU > 85% for 5 minutes
- **HighMemoryUsage** — fires when memory > 90% for 5 minutes  
- **DiskSpaceLow** — fires when disk > 80% used
- **ServiceDown** — fires immediately when any target goes down
- **HighNetworkTraffic** — fires on unusual network spike

Alerts route to **Slack** and **email** via Alertmanager.

---

## 📊 SLI / SLO Model

| SLI | SLO Target |
|-----|-----------|
| Service Uptime | 99.9% per month |
| CPU headroom | < 85% sustained |
| Memory headroom | < 90% sustained |
| Disk headroom | < 80% used |

---

## 📄 License

MIT License — free to use and modify.
