# uni-devops-lab — Automated University Student Portal Infrastructure

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-App-0F172A?style=flat-square&logo=flask&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-7_Alpine-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker-Compose_v2-2496ED?style=flat-square&logo=docker&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-Idempotent_Deploy-EE0000?style=flat-square&logo=ansible&logoColor=white)

A containerized **University Student Portal** built with **Python (Flask)** and **Redis**, packaged with **Docker Compose**, and deployed automatically and idempotently to remote Linux servers using **Ansible**.

---

## Architecture

```mermaid
flowchart LR
    ANS["Ansible Control Node<br/>ansible/playbook.yml"] -->|"SSH · Installs Docker, Syncs Files & Deploys"| HOST

    subgraph HOST["Target Linux Server (or Local Docker Host)"]
        C(["Client / Browser"]) -->|"HTTP :8080"| PORTAL["portal container<br/>Flask :5000 (python:3.12-slim)"]
        PORTAL -->|"REDIS_HOST=redis :6379"| REDIS["redis container<br/>redis:7-alpine (AOF + Healthcheck)"]
        REDIS -.-> VOL[("Named Volume<br/>redis-data:/data")]
    end
```

---

## API Endpoints

| Method & Path | Response | Description |
| :--- | :--- | :--- |
| `GET /` | `University Student Portal is running` | Confirms the portal web service is reachable |
| `GET /health` | `{"status": "healthy"}` | Service health check used by Ansible post-deploy verification |
| `GET /visits` | `{"visits": <count>}` | Atomically increments and returns the Redis-backed visit counter |

---

## Local Setup (Docker Compose)

### Prerequisites

- **Docker Engine** with the **Docker Compose v2** plugin

### Run & Verify Persistence

```bash
git clone https://github.com/ShahriyarHuseynli11/uni-devops-lab.git
cd uni-devops-lab

# Optional: customize image tag or host port
cp .env.example .env

# Build the portal image and start portal + Redis
docker compose up -d --build

# Verify health and persistent counter
curl http://localhost:8080/health
curl http://localhost:8080/visits      # increments on each call

# Restart stack and confirm Redis AOF + named volume preserve state
docker compose down && docker compose up -d
curl http://localhost:8080/visits      # count continues without resetting
```

### Local Configuration (`.env`)

| Variable | Default | Description |
| :--- | :--- | :--- |
| `IMAGE_NAME` | `student-portal` | Portal container image name |
| `IMAGE_TAG` | `1.0` | Portal container image tag |
| `PORTAL_PORT` | `8080` | Host port mapped to container port `5000` |

---

## Automated Server Deployment (Ansible)

The playbook (`ansible/playbook.yml`) provisions a clean Ubuntu/Debian target from scratch and is designed to be **fully idempotent** (subsequent runs with no code changes report `changed=0`):

1. Installs Docker Engine, CLI, `containerd`, Buildx, and the Compose v2 plugin via official signed `deb822` apt repositories.
2. Creates `/opt/uni-devops-lab` and syncs `Dockerfile`, `.dockerignore`, `compose.yml`, and `app/`.
3. Renders `.env` on the server with restricted permissions (`0600`) from `ansible/templates/env.j2`.
4. Deploys the stack with `community.docker.docker_compose_v2` (rebuilding only when `Dockerfile` or `app/` changes).
5. Polls `http://127.0.0.1:<portal_port>/health` until HTTP `200` is confirmed.

### Deployment Steps

1. Configure passwordless SSH from the control node to the target server:
   ```bash
   ssh-keygen -t ed25519
   ssh-copy-id <user>@<server-ip>
   ```
2. Set your target server IP and SSH user in `ansible/inventory.ini`.
3. Install the required Ansible Docker collection and run the playbook:
   ```bash
   cd ansible
   ansible-galaxy collection install -r requirements.yml
   ansible-playbook playbook.yml
   ```
4. Access the deployed portal at `http://<server-ip>:8080`.

### Ansible Variables (`ansible/group_vars/all.yml`)

| Variable | Default | Description |
| :--- | :--- | :--- |
| `project_dir` | `/opt/uni-devops-lab` | Deployment path on the target host |
| `image_name` / `image_tag` | `student-portal` / `"1.0"` | Built image name and tag |
| `portal_port` | `8080` | Exposed host port |
| `docker_apt_arch` | auto (`amd64` / `arm64`) | Automatically detected from target architecture |

---

## Troubleshooting & Engineering Notes

Two real-world deployment issues were encountered and resolved during development:

1. **Container Networking (`Connection refused` to Redis):**
   - *Cause:* `app/app.py` defaults `REDIS_HOST` to `localhost`. Inside a Docker container, `localhost` resolves to the portal container itself rather than the Redis container.
   - *Fix:* Set `REDIS_HOST: redis` in `compose.yml` (using Docker Compose internal DNS) and added `depends_on: condition: service_healthy` backed by a `redis-cli ping` healthcheck.
2. **Ansible First-Run Image Pull Failure (`No such image: redis:7-alpine`):**
   - *Cause:* The initial `docker_compose_v2` task used `pull: never`, which prevented Docker from pulling `redis:7-alpine` on a fresh server.
   - *Fix:* Switched to `pull: missing` and conditional `build` (`always` only when `Dockerfile` or `app/` changes), ensuring clean initial installs while keeping re-runs idempotent (`changed=0`).

---

## Project Structure

```text
uni-devops-lab/
├── Dockerfile                    # python:3.12-slim container image for Flask portal
├── compose.yml                   # Portal + Redis 7 Alpine (AOF persistence + healthcheck)
├── .env.example                  # Sample local environment variables
├── app/
│   ├── app.py                    # Flask app (/, /health, /visits)
│   └── requirements.txt          # Python dependencies
└── ansible/
    ├── ansible.cfg               # Inventory and connection defaults
    ├── inventory.ini             # Target app server definition
    ├── requirements.yml          # community.docker collection dependency
    ├── group_vars/all.yml        # Centralized deployment variables
    ├── templates/env.j2          # .env Jinja2 template rendered on target host
    └── playbook.yml              # End-to-end idempotent provisioning & deploy playbook
```

---

## Security Practices

- No secrets, tokens, or SSH private keys are committed to Git (`.env`, `*.log`, and key files are excluded in `.gitignore`).
- Remote `.env` files rendered by Ansible are created with `0600` owner-only permissions.
