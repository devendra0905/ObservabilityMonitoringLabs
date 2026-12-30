# ObservabilityMonitoringLabs

Observability and monitoring lab repository covering Prometheus, Alertmanager rules, Grafana, Node Exporter, and OpenTelemetry Collector configurations under `devendra0905`.

## Repository Structure

* `.github/` — Centralized configuration and reusable GitHub Actions workflows connected to `CentralGitHubWorkflow`.
* `prometheus-basic/` — Prometheus configuration and alert rules
  * `prometheus.yml` — Core Prometheus scrape configuration
  * `alert-rules.yml` — Infrastructure alerting rules
  * `k8s-alert-rules.yml` — Kubernetes workload alerting rules
* `docker-compose-stack/` — Local monitoring stack
  * `docker-compose.yml` — Prometheus, Node Exporter, and Grafana stack
* `opentelemetry-collector/` — OpenTelemetry Collector setup
  * `otel-collector-config.yaml` — OTLP receiver, batch processor, and Prometheus/debug exporters
* `docs/` — Supporting documentation and command references
  * `ObservabilityMonitoringLabs-commands.txt` — Validation and troubleshooting CLI commands
* `README.md` — Project overview and documentation
* `releasenotes.md` — Release notes and update history

## Branch Strategy

* `master` — protected production/main branch
* `release` — working branch for changes and Pull Requests
* `gh-pages` — auto-generated release notes site

## Quick Start

    cd docker-compose-stack && docker compose up -d
    promtool check config ../prometheus-basic/prometheus.yml

For any query, please contact: [singh.devops2107@gmail.com](mailto:singh.devops2107@gmail.com)
