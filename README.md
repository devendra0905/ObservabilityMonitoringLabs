# ObservabilityMonitoringLabs

Open-source observability and monitoring labs featuring **Prometheus**, **Node Exporter**, **Grafana**, and practical infrastructure/Kubernetes alert rules.

## What's Inside
- **`01-prometheus-basic/prometheus.yml`** — Basic scrape configuration for Prometheus and Node Exporter.
- **`01-prometheus-basic/alert-rules.yml`** — Core infrastructure alerts (`InstanceDown`, `HighCPUUsage`, `HighMemoryUsage`, `DiskSpaceLow`).
- **`01-prometheus-basic/k8s-alert-rules.yml`** — Core Kubernetes alerts (`PodCrashLooping`, `NodeNotReady`, `HighPodRestarts`).
- **`02-docker-compose-stack/docker-compose.yml`** — Single-command local stack for Prometheus, Node Exporter, and Grafana.

## Quick Start (Docker Compose)
```bash
cd 02-docker-compose-stack
docker compose up -d
```

## Access URLs
- **Prometheus:** `http://localhost:9090`
- **Node Exporter:** `http://localhost:9100`
- **Grafana:** `http://localhost:3000` (Default login: `admin` / `admin`)

---
For queries or collaboration: [singh.devops2107@gmail.com](mailto:singh.devops2107@gmail.com)
