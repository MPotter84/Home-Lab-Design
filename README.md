# Home Lab Design — AI Engineering

**Stack:** Proxmox · macOS · Unifi · Docker · HashiCorp Vault  
**Purpose:** Self-hosted infrastructure for an AI Engineering curriculum, built around a structured 6-month lesson plan.

---

## Design Philosophy

Everything in this lab serves a specific phase of the lesson plan. Nothing is added for complexity's sake. If a service isn't used by month 6, it doesn't belong here.

Three constraints shaped every decision:

**1. Time-constrained setup (≈5 hours/week)**  
Setup friction is the enemy. Every VM starts from a clean Ubuntu LTS image with Docker — no custom distros, no exotic configs. The goal is reproducibility, not novelty.

**2. Mac-first development**  
The Mac is the primary development machine. Proxmox hosts services the Mac talks *to*, not the other way around. VS Code with Remote SSH keeps the editing experience native — no context switching between environments.

**3. Security mindset applied to the lab itself**  
Secrets live in Vault, not in `.env` files committed to repos. API keys are never hardcoded. Unifi VLAN segmentation isolates the lab from the home network — mirroring production-grade network design.

---

## Hardware

| Device | Role | Specs |
|---|---|---|
| Mac (dev machine) | Primary coding environment | 24 GB RAM · macOS · Docker |
| Proxmox server | VM host | SSD (fast I/O) + HDD (bulk storage) |
| Unifi router | Network segmentation | VLAN-capable |
| NAS | Shared storage + backups | Accessible from lab VLAN |

---

## Network Design — Unifi VLAN Segmentation

The baseline Unifi setup is flat — everything on one network. The target state is three VLANs. This prevents AI services (which call external APIs and receive webhooks) from having direct access to home devices, and mirrors how production environments are segmented.

**Implementation order:** Stand up VLAN 20 (lab) first. Work begins immediately while VLANs 10 and 30 are configured in the background — no disruption to the home network during the transition.

| VLAN | Purpose | Members | Firewall Rules |
|---|---|---|---|
| **10** — Trusted | Home devices | Mac, phones, laptops | Can reach lab (VLAN 20) via SSH. Blocks IoT (VLAN 30). |
| **20** — Lab | Proxmox + all VMs | Proxmox host, all VMs | Outbound internet + API calls permitted. Inbound from VLAN 10 for SSH only. |
| **30** — IoT / Misc | Non-trusted devices | NAS, smart devices | NAS accessible from lab VLAN for storage mounts and backups. |

All VLANs: create subnet, enable DHCP, assign Proxmox port to VLAN 20 (tagged), NAS to VLAN 30.

---

## Proxmox VM Layout

Six VMs across 32 GB RAM. All run Ubuntu 22.04 LTS. All have Docker installed. SSD stores fast-I/O disks (databases, indexes). HDD handles bulk storage, NFS mounts, and VM backups.

**RAM allocation:** 26 GB allocated across VMs, 4 GB reserved for the Proxmox host. Do not over-provision — if a VM doesn't need 8 GB, resize it down.

| VM | Role | RAM | Disk | Key Services |
|---|---|---|---|---|
| **VM 1** | Dev environment | 6 GB | 40 GB SSD | Python 3.11, pip, venv, Git, Node.js 20, Claude Code, VS Code server (Remote SSH target), n8n (Docker), ChromaDB, LangSmith OSS (optional), webhook receiver |
| **VM 2** | AI services | 8 GB | 40 GB SSD | n8n workflows, Portainer, Uptime Kuma, ngrok (webhook exposure) |
| **VM 3** | Data layer | 6 GB | 60 GB SSD | PostgreSQL 16 + pgvector, Redis (session/cache), MinIO (S3-compatible object storage) |
| **VM 4** | Monitoring | 4 GB | 20 GB SSD | Grafana + Prometheus, Portainer CE (Docker UI), Uptime Kuma (service health) |
| **VM 5** | Secrets | 2 GB | 20 GB SSD | HashiCorp Vault (dev mode initially, HA-capable later) — used by all other VMs for API key retrieval |
| **VM 6** | Source control | 2 GB | 20 GB SSD | Gitea (local Git server, mirrors GitHub repos, webhook-triggered CI) |

---

## Mac Development Setup

The Mac is where code is written. This environment stays clean and separate from the lab VMs.

**Core tools:**

- **VS Code** with Remote SSH extension — connects directly to VM 1 for editing without file syncing
- **Claude Desktop** — permanent AI project tooling
- **Homebrew packages:** `pyenv`, `nvm`, `awscli`, `httpie` (API testing)
- **TablePlus** — GUI client for the PostgreSQL instance on VM 3
- **Insomnia / Bruno** — webhook and LangGraph endpoint testing

**SSH config** (`~/.ssh/config`):

```
Host lab-dev
  HostName [LAB_VLAN_20_DEV_VM_IP]
  User [VM_USER]
  IdentityFile ~/.ssh/[KEY_NAME]
```

Connect: `Ctrl+Shift+P` → Remote-SSH: Connect to Host.

---

## Bring-Up Order — Don't Do Everything at Once

A big-bang deployment will eat a full month of your time. Each phase maps to exact lesson plan milestones.

### Week 1 — Dev Environment (VM 1)

| Action | Command / Note |
|---|---|
| Create VM 1 (dev environment) | Ubuntu 22.04, 6 GB RAM, 40 GB SSD. Install: `git`, `python3.11`, `pip`, `venv`, `node 20` |
| Set up SSH from Mac | `ssh-keygen -t ed25519` → `ssh-copy-id [VM_USER]@[VM1_IP]` → add to `~/.ssh/config` as `lab-dev` |
| Connect VS Code | Remote-SSH extension → open `/home/[VM_USER]/projects` |
| Create virtualenv | `python3 -m venv .venv && source .venv/bin/activate` |
| Install Anthropic SDK | `pip install anthropic langchain-core python-dotenv pydantic` |
| Store API keys | `echo 'ANTHROPIC_API_KEY=[your_key]' > .env` — add `.env` to `.gitignore`, **never commit** |
| Smoke test | Write a 10-line script calling the API. If it returns a response, the environment is ready. |

### Week 2 — Tracing (LangSmith)

| Action | Command / Note |
|---|---|
| Install LangGraph | `pip install langgraph langchain-anthropic` |
| Create LangSmith account | Sign up at `smith.langchain.com` (free tier). Get API key. |
| Set env vars | `LANGCHAIN_TRACING_V2=true`, `LANGCHAIN_API_KEY=[your_key]`, `LANGCHAIN_PROJECT=ai-homelab` |
| Run first traced agent | Build the two-node agent from the Week 4 lesson plan. Verify traces appear in the LangSmith UI. |

### Week 3 — Data Layer (VM 3)

| Action | Command / Note |
|---|---|
| Create VM 3 (data layer) | Ubuntu 22.04, 6 GB RAM, 60 GB SSD. Install Docker + Docker Compose. |
| Run PostgreSQL + pgvector | `docker run -e POSTGRES_PASSWORD=[secret] -p 5432:5432 pgvector/pgvector:pg16` |
| Run ChromaDB | `docker run -p 8000:8000 chromadb/chroma` |
| Test from dev VM | `pip install chromadb psycopg2-binary` → verify connections |

### Week 4 — Secrets (Vault on VM 5)

| Action | Command / Note |
|---|---|
| Start Vault in dev mode | `docker run --cap-add=IPC_LOCK -p 8200:8200 hashicorp/vault server -dev` |
| Store all API keys | Use `vault kv put [path] [field]=[value]` for each service credential |
| Mount Vault in scripts | Replace `.env` file references with `vault kv get -field=[field] [path]/[service]`. Update all scripts. |

### Week 5 — AI Services (VM 2)

| Action | Command / Note |
|---|---|
| Create VM 2 (AI services) | Ubuntu 22.04, 8 GB RAM, 40 GB SSD. Install Docker + Docker Compose. |
| Run n8n | `docker run -p 5678:5678 -v ~/.n8n:/home/node/.n8n n8nio/n8n` |
| Expose webhooks | `ngrok http [port]` — for receiving external webhook events during development |
| Set up monitoring | Portainer, Uptime Kuma |
| Connect n8n to Slack | `api.slack.com` → create app → get webhook URL. Test from Vault-sourced credentials. |

### Week 6+ (Optional, Low Priority) — Source Control + Full Network

| Action | Command / Note |
|---|---|
| Create VM 6 (Gitea) | Local Git mirror. Useful for private repos and local CI webhook triggers. |
| Configure Unifi VLANs 10 + 30 | Add trusted VLAN 10, move NAS to VLAN 30, apply firewall rules |
| Set up NFS mounts on Proxmox | Mount NAS at `/mnt/nas` as backup target |
| Enable Proxmox scheduled backups | `vzdump` to NAS. Snapshot all VMs before major changes. |

---

## Secrets Management — Non-Negotiable

Any AI engineering portfolio project that hardcodes API keys or commits `.env` files to GitHub fails a basic security check. Vault eliminates that risk and demonstrates production-grade practices.

**All secrets are stored in Vault. No exceptions.**

Keys stored in Vault:

| Secret | Purpose |
|---|---|
| `ANTHROPIC_API_KEY` | Primary LLM API access |
| `OPENAI_API_KEY` | Secondary model access / tracing integrations |
| `LANGCHAIN_API_KEY` | LangSmith trace ingestion |
| `[DB_PASSWORD]` | PostgreSQL, Redis |
| `[SERVICE_TOKEN]` | Any third-party integration (Slack, webhooks, etc.) |

**Retrieval pattern (Python):**

```python
import subprocess, os

def get_secret(path: str, field: str) -> str:
    result = subprocess.run(
        ['vault', 'kv', 'get', '-field=' + field, path],
        capture_output=True, text=True
    )
    return result.stdout.strip()

ANTHROPIC_API_KEY = get_secret('secret/anthropic', 'api_key')
```

During early development, `.env` is acceptable locally — but it must be in `.gitignore`, never committed to GitHub, and replaced with Vault before any portfolio-facing README is published.

---

## Cost Breakdown

| Service | Monthly Cost | Notes |
|---|---|---|
| Proxmox, Ubuntu, Docker, n8n, Gitea, Vault, Grafana, Portainer | **$0** | All open source, self-hosted |
| ChromaDB, pgvector, Redis, MinIO | **$0** | Self-hosted on lab hardware |
| LangSmith | **$0** | Free tier: 5,000 traces/month — sufficient for portfolio volume |
| Anthropic API | **~$20** | `claude-sonnet-4-6` at typical dev usage. **Set a hard budget limit.** |
| ngrok | **$0–$10** | 1 static endpoint covers Project 2. Free tier may be sufficient. |
| GitHub | **$0** | Public repos live here |

**Total: ~$20–30/month** for a full AI engineering stack with production-grade secrets management and network segmentation.

---

## Quick Reference — Service URLs

| Service | URL / Access | Used For |
|---|---|---|
| VM 1 (dev) | `ssh lab-dev` | Primary coding environment, VS Code Remote SSH |
| n8n | `http://[VM2_IP]:5678` | Build and monitor automation workflows |
| LangSmith | `smith.langchain.com` | Agent trace visualization, reasoning debugger |
| ChromaDB | `http://[VM3_IP]:8000` | Project 1: RAG pipeline vector store |
| PostgreSQL | `[VM3_IP]:5432` | Relational + pgvector queries |
| Portainer | `http://[VM4_IP]:9000` | Docker container management across VMs |
| Uptime Kuma | `http://[VM4_IP]:3001` | Service health dashboard |
| Vault | `http://[VM5_IP]:8200` | API key and secrets retrieval |
| Gitea | `http://[VM6_IP]:3000` | Local Git server + webhook trigger |
