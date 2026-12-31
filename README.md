# Homelab Network & Service Monitoring Stack

A lightweight, containerized monitoring and alerting stack deployed on Ubuntu Server using Docker Compose. Combines real-time system telemetry (**Glances**) with service availability checks (**Uptime Kuma v2**) and automated **Discord** webhook notifications so outages are caught immediately rather than discovered by accident.

## Why This Project
In a self-hosted environment, setting up services is only half the job — knowing when something degrades or goes down is just as important. This stack provides a single, low-overhead solution to:
- **Track host and container health** (CPU, RAM, disk I/O, network traffic, and Docker status) in real time.
- **Monitor critical availability** across local services (SSH, Glances Web UI) and external connectivity (ICMP ping, DNS resolution).
- **Automate incident alerting** with real-time Down/Up notifications via Discord webhooks, including downtime duration and error details.

## Architecture & Tech Stack
- **Hypervisor / OS:** Ubuntu Server 26.04 LTS (VirtualBox VM with Bridged Networking)
- **Containerization:** Docker & Docker Compose
- **Uptime & Alerting:** [Uptime Kuma v2](https://github.com/louislam/uptime-kuma) (`louislam/uptime-kuma:2`, SQLite backend)
- **System & Container Metrics:** [Glances](https://nicolargo.github.io/glances/) (`nicolargo/glances:latest-full`)
- **Notifications:** Discord Webhook integration

### Service Overview
| Service | Port | Network Mode | Key Configuration |
| :--- | :--- | :--- | :--- |
| **Uptime Kuma v2** | `3001` | Bridge (`monitoring`) | Persistent volume (`./uptime-kuma-data:/app/data`), SQLite DB |
| **Glances** | `61208` | `host` | `pid: host`, read-only access to `/var/run/docker.sock` & `/etc/os-release` |

## What's Monitored
- **Glances System Monitor** (`HTTP(s)`) — `http://192.168.1.112:61208`
- **Ubuntu Server SSH** (`TCP Port`) — `192.168.1.112:22`
- **Cloudflare DNS** (`Ping`) — `1.1.1.1`
- **External DNS Resolution** (`DNS`) — `google.com` via `1.1.1.1`
- **Local Gateway** (`Ping`) — LAN router health check

## Key Challenges & Troubleshooting
1. **Uptime Kuma v2 Upgrade & Volume Permissions:**
   After upgrading the image tag from `:1` to `:2`, the container-owned SQLite data directory (`uptime-kuma-data`) required `sudo rm -rf` for a clean reset before initializing the fresh v2 instance with SQLite.
2. **Glances HTTP `405 Method Not Allowed`:**
   Testing the Glances endpoint with `curl -I` returned `405 Method Not Allowed` (`allow: GET`). Ensuring the Uptime Kuma monitor uses `HTTP(s)` with a `GET` request (instead of `Ping` or `HEAD`) resolved the check immediately.
3. **Notification Association:**
   Creating a webhook in Uptime Kuma doesn't automatically attach it to pre-existing monitors — notifications must be explicitly toggled on per monitor (or enabled as default *before* creating them).

## Repository Structure
```text
.
├── assets/
│   ├── error.png         # Simulated DOWN status in Uptime Kuma
│   ├── glances.png       # Glances host & container telemetry dashboard
│   ├── kumapanel.png     # Uptime Kuma dashboard & response-time graph
│   ├── okay.png          # Service recovery (200 - OK) in Uptime Kuma
│   ├── webhook.png       # Discord webhook DOWN alert
│   └── webhook-up.png    # Discord webhook UP recovery alert
├── .gitignore            # Excludes SQLite DB, uptime-kuma-data/, and .env
└── docker-compose.yml    # Full monitoring stack definition
```

> **Security Note:** The `uptime-kuma-data/` directory is excluded via `.gitignore` because the SQLite database (`kuma.db`) stores admin credentials and the secret Discord webhook URL.

## Deployment

### 1. Clone the repository
```bash
git clone [https://github.com/TiagoGouveiaDev/homelab-monitoring-stack.git](https://github.com/TiagoGouveiaDev/homelab-monitoring-stack.git)
cd homelab-monitoring-stack
```

### 2. Start the stack
```bash
docker compose up -d
```

### 3. Verify containers are healthy
```bash
docker compose ps
```

### 4. Access the dashboards
- **Uptime Kuma:** `http://<VM-IP>:3001`
- **Glances Web UI:** `http://<VM-IP>:61208`

## Screenshots & Proof of Execution

### Dashboards

| Uptime Kuma — Monitors & Response Time | Glances — System & Docker Telemetry |
| :---: | :---: |
| ![Uptime Kuma Dashboard](assets/kumapanel.png) | ![Glances Dashboard](assets/glances.png) |

### Fault Simulation & Recovery Verification
To validate end-to-end alerting, the `glances` container was manually stopped (`docker stop glances`) and restarted (`docker start glances`), triggering real-time state changes in both Uptime Kuma and Discord.

| Uptime Kuma — DOWN (`ECONNREFUSED`) | Uptime Kuma — UP (`200 - OK`) |
| :---: | :---: |
| ![Uptime Kuma Down](assets/error.png) | ![Uptime Kuma Up](assets/okay.png) |

| Discord Webhook — DOWN Alert | Discord Webhook — UP Recovery Alert |
| :---: | :---: |
| ![Discord Down Alert](assets/webhook.png) | ![Discord Up Alert](assets/webhook-up.png) |
