# Automated Systems Configuration, CI & Full-Stack Observability Platform

![Ansible](https://img.shields.io/badge/ansible-%231A1918.svg?style=flat&logo=ansible&logoColor=white)
![Jenkins](https://img.shields.io/badge/jenkins-%23D24939.svg?style=flat&logo=jenkins&logoColor=white)
![Prometheus](https://img.shields.io/badge/prometheus-%23E6522C.svg?style=flat&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/grafana-%23F46800.svg?style=flat&logo=grafana&logoColor=white)
![Loki](https://img.shields.io/badge/Loki-LogQL-yellow.svg)
![Docker](https://img.shields.io/badge/docker-containerized-2496ED.svg)
![Linux](https://img.shields.io/badge/linux-ubuntu-FCC624.svg?logo=linux&logoColor=black)

An enterprise-grade **Systems Automation & Full-Stack Observability Platform** that automates Linux infrastructure hardening, Prometheus Node Exporter deployments, and CI execution via **Ansible** and **Jenkins**, paired with real-time metrics, logs, and dashboarding via **Prometheus**, **Loki**, **Promtail**, and **Grafana**.

---

## 🏗️ Platform Architecture

```mermaid
graph TD
    subgraph CI["CI & Automation Engine"]
        A[Engineer Push] --> B[Jenkins CI Pipeline]
        B --> C[Stage 1: Environment & SSH Validation]
        C --> D[Stage 2: Playbook Syntax Gate]
        D --> E[Stage 3: Dry-Run Simulation Check]
        E --> F[Stage 4: Ansible Playbook Execution]
    end

    subgraph Targets["Target Infrastructure"]
        F -->|SSH Public-Key Auth| G[Linux Node 01 - Web Target]
        F -->|SSH Public-Key Auth| H[Linux Node 02 - DB Target]
        G -->|Runs| I[Node Exporter :9100]
        H -->|Runs| J[Node Exporter :9100]
    end

    subgraph Obs["Observability Engine"]
        K[Prometheus Server :9090] -->|Scrapes Metrics every 5s| I
        K -->|Scrapes Metrics every 5s| J
        L[Promtail Shipper] -->|Streams /var/log/*.log| M[Loki Log Engine :3100]
        N[Grafana Web UI :3001] -->|PromQL Queries| K
        N -->|LogQL Queries| M
    end
```

---

## 🌟 Key Features Implemented

* **Agentless Configuration Management (Ansible):** Fully automated, idempotent playbooks using SSH key authentication to provision and configure Linux nodes with zero manual intervention.
* **Pipeline as Code (Jenkinsfile):** Multi-stage declarative CI pipeline enforcing pre-flight syntax validation (`--syntax-check`), dry-run simulations (`--check`), and post-deployment URI health verification.
* **Hardware & OS Telemetry (Prometheus Node Exporter):** Real-time monitoring of CPU saturation, memory consumption, disk I/O, and network statistics across heterogeneous Linux targets.
* **Centralized Log Aggregation (Loki & Promtail):** Lightweight, label-indexed log streaming from target servers to Loki, eliminating the heavy footprint of legacy ELK stacks.
* **Dashboards as Code (Grafana):** Automated datasource and dashboard provisioning tracking real-time node health status, CPU/Memory percentages, and live streaming logs in a unified dark-mode view.

---

## 🚀 Quickstart & Local Reproduction

### 1. Launch Mock Linux Target Nodes

```bash
mkdir -p keys
ssh-keygen -t rsa -b 2048 -f ./keys/ansible_id_rsa -N ""
docker build -f Dockerfile.node -t mock-linux-node:latest .
docker network create monitoring-net
docker run -d --net monitoring-net --name node01 -p 2221:22 mock-linux-node:latest
docker run -d --net monitoring-net --name node02 -p 2222:22 mock-linux-node:latest
```

### 2. Run Ansible Automation

```bash
# Verify connectivity
ansible all -m ping

# Execute Node Exporter deployment playbook
ansible-playbook playbooks/deploy_monitoring_agent.yml
```

### 3. Launch Observability Stack

```bash
docker compose up -d
```

Access Grafana at `http://localhost:3001` (Credentials: `admin` / `admin`).

---

## 📊 PromQL & LogQL Queries Used

| Component | Query / Metric | Description |
| :--- | :--- | :--- |
| **Node Status** | `up{job="linux_nodes"}` | Reports `1` (UP) or `0` (DOWN) |
| **CPU Saturation** | `100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100)` | Real-time CPU Utilization % |
| **Memory Saturation** | `(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100` | Real-time Memory Utilization % |
| **Live Logs** | `{environment="production"}` | Streams real-time system logs via Loki |
