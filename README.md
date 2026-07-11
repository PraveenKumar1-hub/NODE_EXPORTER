# 🚀 DevOps Lab: Automated Infrastructure Monitoring Stack

Hi, I am Praveen Kumar. This project demonstrates a production-ready, local monitoring infrastructure stack using **Prometheus**, **Node Exporter**, and **Grafana** deployed entirely via **Docker Compose**. 

The main objective of this lab is to understand target scraping mechanisms, metrics translation, and multi-container bridge networking in a DevOps environment.

---

## 🛠️ Architecture & Data Flow

```text
[ Local Ubuntu/Laptop ]
          │ (Host OS Metrics: CPU, RAM, Disk)
          ▼
   [ Node Exporter ]  <--- Port: 9100 (Translates raw metrics to Prometheus format)
          │
          ▼ (Prometheus pulls data every 5 seconds)
  [ Prometheus Server ] <--- Port: 9091 (Stores time-series data in TSDB)
          │
          ▼ (Grafana queries & visualizes)
   [ Grafana UI ]     <--- Port: 3000 (Beautiful Production-Ready Dashboards)
