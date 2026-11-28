# 📊 Containerized System Resource Monitoring Stack

A real-time system observability stack built using **Docker Compose**, **Telegraf**, **InfluxDB**, and **Grafana** on **Ubuntu (WSL2)** to collect, store, and visualize Linux host telemetry.

> ⚠️ **Note:** This project runs locally in a containerized environment on Ubuntu (WSL2) and demonstrates practical infrastructure monitoring, time-series metric ingestion, and load validation.

---

## 📁 Project Structure

```text
/
├── docker-compose.yml       # Orchestrates Telegraf, InfluxDB, and Grafana containers
├── telegraf.conf            # Agent configuration for 10s CPU, memory, disk, and network polling
├── System Monitoring.png    # Live 4-panel Grafana dashboard capture under stress load
└── README.md                # Architecture and deployment documentation
