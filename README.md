# Prometheus and Grafana Monitoring Setup on RHEL 8

## Project Overview

This project demonstrates infrastructure monitoring and observability using Prometheus, Grafana, and Node Exporter on Red Hat Enterprise Linux 8 (RHEL 8).

Prometheus collects system metrics from Node Exporter, while Grafana visualizes the collected data through interactive dashboards.

---

## Technologies Used

* Red Hat Enterprise Linux 8
* Prometheus
* Grafana
* Node Exporter
* Linux
* Git
* GitHub
* VMware Workstation

---

## Features

* Prometheus Installation and Configuration
* Grafana Dashboard Setup
* Node Exporter Configuration
* Real-Time Monitoring
* CPU Monitoring
* Memory Monitoring
* Disk Usage Monitoring
* Network Monitoring
* System Performance Visualization

---

## Architecture

Node Exporter → Prometheus → Grafana Dashboard

---

## Screenshots

### Node Exporter Status

![Node Exporter Status](Node_expo_sta.png)

### Prometheus Dashboard

![Prometheus Dashboard](Prometheus_dash.png)

### Prometheus Targets

![Prometheus Targets](targets.png)

### Grafana Dashboard

![Grafana Dashboard](grafana_dash.png)

---

## Demo Video

🎥 Project Demo Video:

[prometheus-grafana-demo.mp4](prometheus-grafana-demo.mp4)

---

## Verification Commands

Check Prometheus Service:

```bash
sudo systemctl status prometheus
```

Check Grafana Service:

```bash
sudo systemctl status grafana-server
```

Check Node Exporter Service:

```bash
sudo systemctl status node_exporter
```

Verify Open Ports:

```bash
sudo ss -tulnp | grep -E '9090|3000|9100'
```

---

## Skills Learned

* Linux Administration
* Monitoring and Observability
* Prometheus
* Grafana
* Node Exporter
* System Monitoring
* Troubleshooting
* DevOps Fundamentals
* Git and GitHub

---

## Author

Govind Hake

GitHub: https://github.com/govindhake292-dev
