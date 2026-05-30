# Monitoring Stack - Prometheus + Grafana

## Components

- **Prometheus** (port 9090): Thu thap va luu metrics time-series
- **Grafana** (port 3000): UI dashboard, alert
- **node-exporter** (port 9100): Host metrics (CPU, RAM, disk, network)
- **cAdvisor** (port 8090): Docker container metrics
- **mssql-exporter** (port 9182): SQL Server metrics

## Setup

```bash
cp .env.example .env
# Sua .env voi password thuc te

docker compose up -d
sleep 30
curl http://localhost:4566/_localstack/health
```

## Access

- Prometheus UI: http://localhost:9090
- Grafana UI: http://localhost:3000 (login: admin / $GRAFANA_ADMIN_PASSWORD)

## Dashboards

Import 3 dashboards qua Grafana UI:
- ID 1860: Node Exporter Full
- ID 193: Docker monitoring (cAdvisor)
- ID 13919: SQL Server

## Production

Da deploy len: https://grafana.medicalpharmal.com (giam khao tham khao screenshots/)
