# Deploy-Website-on-Azure-VM-Install-Grafana-Prometheus
# 🚀 Azure VM Deployment & Grafana Monitoring Integration

A full-stack cloud infrastructure project featuring an Azure-hosted web server with real-time server monitoring powered by the Prometheus + Grafana observability stack.

---

## 🌐 Live Project URLs

| Service       | URL                              | Description                     |
|---------------|----------------------------------|---------------------------------|
| 🌍 Website    | http://98.70.30.74/              | Nginx-hosted web application    |
| 📊 Prometheus | http://98.70.30.74:9090/         | Metrics collection & querying   |
| 📈 Grafana    | http://98.70.30.74:3000/         | Real-time monitoring dashboards |

---

## 📋 Table of Contents

- [Project Overview](#-project-overview)
- [Architecture](#-architecture)
- [Tech Stack](#-tech-stack)
- [Step-by-Step Deployment Guide](#-step-by-step-deployment-guide)
  - [Step 1 — Update Server](#step-1--update-server)
  - [Step 2 — Install Nginx](#step-2--install-nginx)
  - [Step 3 — Check Website](#step-3--check-website)
  - [Step 4 — Deploy Your Project](#step-4--deploy-your-project)
  - [Step 5 — Verify Deployment](#step-5--verify-deployment)
  - [Step 6 — Install Prometheus](#step-6--install-prometheus)
  - [Step 7 — Check Prometheus](#step-7--check-prometheus)
  - [Step 8 — Install Node Exporter](#step-8--install-node-exporter)
  - [Step 9 — Verify Node Exporter](#step-9--verify-node-exporter)
  - [Step 10 — Connect Prometheus to Node Exporter](#step-10--connect-prometheus-to-node-exporter)
  - [Step 11 — Restart Prometheus](#step-11--restart-prometheus)
  - [Step 12 — Install Grafana](#step-12--install-grafana)
  - [Step 13 — Start Grafana](#step-13--start-grafana)
  - [Step 14 — Open Grafana](#step-14--open-grafana)
  - [Step 15 — Add Prometheus Data Source](#step-15--add-prometheus-data-source)
  - [Step 16 — Import Dashboard](#step-16--import-dashboard)
- [Monitoring Details](#-monitoring-details)
- [Future Improvements](#-future-improvements)

---

## 📌 Project Overview

This project demonstrates end-to-end cloud deployment and observability on Microsoft Azure. A Linux-based Azure Virtual Machine hosts an Nginx web server, while Prometheus scrapes real-time system metrics via Node Exporter. Grafana visualizes these metrics through interactive dashboards, enabling proactive server health monitoring.

---

## 🏗 Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Azure Virtual Machine                 │
│                     (98.70.30.74)                       │
│                                                         │
│  ┌─────────────┐    ┌──────────────┐    ┌───────────┐  │
│  │    Nginx    │    │  Prometheus  │    │  Grafana  │  │
│  │  Port: 80   │    │  Port: 9090  │    │ Port:3000 │  │
│  └─────────────┘    └──────┬───────┘    └─────┬─────┘  │
│                            │  scrapes          │ reads  │
│                     ┌──────▼───────┐           │        │
│                     │Node Exporter │◄──────────┘        │
│                     │  Port: 9100  │                    │
│                     └─────────────┘                    │
└─────────────────────────────────────────────────────────┘
```

---

## 🛠 Tech Stack

| Category       | Technology      | Notes                        |
|----------------|-----------------|------------------------------|
| Cloud Platform | Microsoft Azure | Virtual Machine (Linux)      |
| Web Server     | Nginx           | Reverse proxy + static host  |
| Monitoring     | Prometheus      | Metrics collection           |
| Visualization  | Grafana         | Dashboard & alerting         |
| System Metrics | Node Exporter   | CPU, RAM, Disk, Network      |
| OS             | Ubuntu (Linux)  | Azure VM                     |

---

## 📖 Step-by-Step Deployment Guide

### Step 1 — Update Server

SSH into your Azure VM via PuTTY, then run:

```bash
sudo apt update && sudo apt upgrade -y
```

---

### Step 2 — Install Nginx

```bash
sudo apt install nginx -y
```

Start and enable the service:

```bash
sudo systemctl start nginx
sudo systemctl enable nginx
```

---

### Step 3 — Check Website

Open in browser:

```
http://98.70.30.74
```

You should see the **Welcome to nginx!** default page — confirming Nginx is running.

---

### Step 4 — Deploy Your Project

Move into the web root directory:

```bash
cd /var/www/html
```

Remove the default Nginx page:

```bash
sudo rm index.nginx-debian.html
```

**Option A — Clone from GitHub (Recommended)**

Install Git:

```bash
sudo apt install git -y
```

Clone your repository:

```bash
sudo git clone https://github.com/username/project.git
```

Copy files to the web root:

```bash
sudo cp -r project/* /var/www/html/
```

---

### Step 5 — Verify Deployment

Refresh in browser:

```
http://98.70.30.74
```

Your project should now appear live. ✅

---

### Step 6 — Install Prometheus

Navigate to the home directory:

```bash
cd ~
```

Download Prometheus:

```bash
wget https://github.com/prometheus/prometheus/releases/download/v2.53.0/prometheus-2.53.0.linux-amd64.tar.gz
```

Extract the archive:

```bash
tar xvf prometheus-2.53.0.linux-amd64.tar.gz
```

Enter the directory:

```bash
cd prometheus-2.53.0.linux-amd64
```

Start Prometheus:

```bash
./prometheus
```

---

### Step 7 — Check Prometheus

Open in browser:

```
http://98.70.30.74:9090
```

The Prometheus dashboard should load. ✅

---

### Step 8 — Install Node Exporter

> ⚠️ Open a **new PuTTY session** — keep the Prometheus terminal running.

Navigate to home:

```bash
cd ~
```

Download Node Exporter:

```bash
wget https://github.com/prometheus/node_exporter/releases/download/v1.8.1/node_exporter-1.8.1.linux-amd64.tar.gz
```

Extract the archive:

```bash
tar xvf node_exporter-1.8.1.linux-amd64.tar.gz
```

Enter the directory:

```bash
cd node_exporter-1.8.1.linux-amd64
```

Run Node Exporter:

```bash
./node_exporter
```

---

### Step 9 — Verify Node Exporter

Open in browser:

```
http://98.70.30.74:9100/metrics
```

You should see a page of raw metrics text. ✅

---

### Step 10 — Connect Prometheus to Node Exporter

Switch back to the Prometheus terminal and open the config file:

```bash
nano prometheus.yml
```

Locate the `scrape_configs:` section and add the following job below it:

```yaml
scrape_configs:

  - job_name: 'node_exporter'
    static_configs:
      - targets: ['localhost:9100']
```

Save and exit:

```
CTRL + X → Y → Enter
```

---

### Step 11 — Restart Prometheus

Stop the running Prometheus process:

```
CTRL + C
```

Start it again to apply the new config:

```bash
./prometheus
```

---

### Step 12 — Install Grafana

> ⚠️ Open another **new PuTTY session**.

Install required dependencies:

```bash
sudo apt-get install -y adduser libfontconfig1 musl
```

Download Grafana Enterprise:

```bash
wget https://dl.grafana.com/enterprise/release/grafana-enterprise_latest_amd64.deb
```

Install the package:

```bash
sudo dpkg -i grafana-enterprise_latest_amd64.deb
```

---

### Step 13 — Start Grafana

```bash
sudo systemctl start grafana-server
sudo systemctl enable grafana-server
```

Verify it is running:

```bash
sudo systemctl status grafana-server
```

---

### Step 14 — Open Grafana

Open in browser:

```
http://98.70.30.74:3000
```

Login credentials:

```
Username: admin
Password: admin
```

> Change the password when prompted.

---

### Step 15 — Add Prometheus Data Source

Inside Grafana, navigate to:

**Connections → Data Sources → Add data source → Select: Prometheus**

Set the URL to:

```
http://localhost:9090
```

Click **Save & Test** — you should see a green success message. ✅

---

### Step 16 — Import Dashboard

Navigate to:

**Dashboards → Import**

Enter the dashboard ID:

```
1860
```

Click **Load**, select **Prometheus** as the data source, then click **Import**.

Your real-time server monitoring dashboard is now live. ✅

---

## 📈 Monitoring Details

### Metrics Collected via Node Exporter

| Metric                             | Description                   |
|------------------------------------|-------------------------------|
| `node_cpu_seconds_total`           | CPU usage across all cores    |
| `node_memory_MemAvailable_bytes`   | Available system memory       |
| `node_disk_io_time_seconds_total`  | Disk I/O utilization          |
| `node_network_receive_bytes_total` | Inbound network traffic       |
| `node_filesystem_avail_bytes`      | Available disk space          |
| `node_load1`, `node_load5`         | System load averages (1m, 5m) |

### Useful PromQL Queries

```promql
# CPU Usage %
100 - (avg by(instance)(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Memory Usage %
(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100

# Disk Usage %
100 - ((node_filesystem_avail_bytes / node_filesystem_size_bytes) * 100)
```

---

## ✅ Final Result

| Component             | Status        |
|-----------------------|---------------|
| Website Deployment    | ✅ Live       |
| Nginx Web Hosting     | ✅ Active     |
| Prometheus Monitoring | ✅ Running    |
| Node Exporter Metrics | ✅ Collecting |
| Grafana Dashboard     | ✅ Configured |
| Server Monitoring     | ✅ Real-Time  |

---

## 🔮 Future Improvements

- [ ] Configure **Grafana Alerting** (email/Slack notifications on threshold breach)
- [ ] Set up **SSL/TLS** with Let's Encrypt for HTTPS
- [ ] Add **cAdvisor** for container-level monitoring if Docker is introduced
- [ ] Configure **Prometheus remote write** for long-term metric storage
- [ ] Automate deployment with **Terraform** or **Ansible**
- [ ] Implement **log aggregation** with Loki + Promtail
- [ ] Run Prometheus and Node Exporter as **systemd services** for persistence

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
