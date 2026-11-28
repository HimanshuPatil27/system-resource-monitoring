# System Resource Monitoring Setup

A local time-series monitoring stack built on Ubuntu (WSL2) using Docker Compose with Telegraf, InfluxDB, and Grafana.

## What Each Tool Does
- **Telegraf**: Collects CPU, memory, disk, and network metrics at 10-second intervals.
- **InfluxDB**: Stores time-series metrics in the `metrics` bucket.
- **Grafana**: Displays a four-panel dashboard (`CPU Usage %`, `Memory Used %`, `Disk Used %`, and `Network Received (bytes/s)`) using Flux queries.

## How to Run
Start the stack from the project folder:

```bash
docker compose up -d
