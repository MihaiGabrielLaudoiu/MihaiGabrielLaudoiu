# Mihai Gabriel Laudoiu

[English](README.md) | [Español](README.es.md)

<p align="center">
  <img src="assets/banner.svg" alt="Mihai Gabriel Laudoiu — Hybrid Systems, Networking, Web Dev & Cybersecurity" width="100%" />
</p>

```text
┌─[ mihai@homelab ]─[ ~/profile ]
└──$ cat /etc/hybrid-profile
  01 · Systems & Networks (SMR)  ──▶ Physical cabling, switches, VLANs, Linux/Windows servers
  10 · Web Development (DAW)     ──▶ Full-stack apps, Web Components, Three.js, Docker, CI
  11 · Erasmus+ Turkey (Bursa)   ──▶ Networking, Robotics, CNC Machining/Laser & Metal 3D Print
  00 · Defensive Security (SOC / blue team) ──▶ Hardening, Detection, Network Defense (see Featured Projects)
```

---

### `01` · Hybrid Background

- **SMR — Microcomputer Systems & Networks** (*IES Gregorio Prieto, Valdepeñas*):
  Hands-on from **Layer 1 up to production services** — crimping structured cabling from scratch, configuring switches, patch panels, VLANs and routing, administering Linux & Windows Server, and deploying core network services (DNS, DHCP, SSH, HTTP/TLS, Docker homelab).
- **Erasmus+ Mobility — Bursa, Turkey** (*IES Gregorio Prieto → Mehmet Kemal Coşkunöz Vocational and Technical High School*):
  12-day international technical mobility under *"How Internet works"* (eTwinning / Erasmus+): physical cabling & network service labs (DHCP/DNS/routing on Raspberry Pi), **CNC machining**, **CNC laser**, **metal 3D printing**, **robotics automation**, and web programming.
- **DAW — Web Application Development** (*IES Maestre de Calatrava, Ciudad Real*):
  Full-stack web architecture, native **Web Components**, Java/Node.js/Python/PHP, relational databases, and containerized deployments. Collaborative class showcase: [`DAW-MaestreCalatrava`](https://github.com/DAW-MaestreCalatrava).
- **Cybersecurity (In Progress · IFCT0216)**:
  Currently focused on **IT Security Planning & Management (IFCT0216)**, network hardening, secret hygiene and homelab monitoring. Training toward a **SOC / blue-team** role: TryHackMe SOC paths and CompTIA Security+ are planned. *Four cybersecurity repositories are public, see Featured Projects*.

---

### `10` · Featured Projects

Documentation repos describe real configurations that run on a home lab server. Code repos carry their own license, stated in each repo. Portfolio: [mihai.laudoiu.com](https://mihai.laudoiu.com)

#### 🛡️ Cybersecurity

| Project | What it is | Stack | Status |
|---------|------------|-------|--------|
| [homelab-docker-hardening](https://github.com/MihaiGabrielLaudoiu/homelab-docker-hardening) | Least-privilege Docker hardening: socket proxy, segmentation, secrets policy | Docker, Compose, docker-socket-proxy | 📖 Docs |
| [bug-bounty-workflow](https://github.com/MihaiGabrielLaudoiu/bug-bounty-workflow) | Scope-first bug bounty methodology and report templates | Markdown templates | 📖 Docs |
| [homelab-dns-network](https://github.com/MihaiGabrielLaudoiu/homelab-dns-network) | DNS and network: AdGuard Home, Cloudflare Tunnel, Tailscale, firewall policy | AdGuard Home, Cloudflare Tunnel, Tailscale | 📖 Docs |
| [nextcloud-secure-homelab](https://github.com/MihaiGabrielLaudoiu/nextcloud-secure-homelab) | Nextcloud with a custom image, split DNS and hardening | Nextcloud, MariaDB, Redis, Cloudflare Tunnel | 📖 Docs |

#### 🖥️ Systems & Homelab

| Project | What it is | Stack | Status |
|---------|------------|-------|--------|
| [homelab-agents-stack](https://github.com/MihaiGabrielLaudoiu/homelab-agents-stack) | Self-hosted multi-agent Docker Compose stack | Docker Compose, Hermes, Graphiti, Neo4j, n8n | 🟢 Running |
| [homelab-ops-monitoring](https://github.com/MihaiGabrielLaudoiu/homelab-ops-monitoring) | Uptime monitoring, Duplicati backups, ntfy alerts, Watchtower | Uptime Kuma, Duplicati, ntfy, Watchtower | 📖 Docs |
| [homelab-media-library](https://github.com/MihaiGabrielLaudoiu/homelab-media-library) | Media library: comics, manga, books and music servers | Komga, Komf, Suwayomi, Navidrome | 📖 Docs |
| [SysPortal](https://github.com/MihaiGabrielLaudoiu/SysPortal) | FastAPI server dashboard with an autonomous sysadmin agent | FastAPI, HTMX, psutil, Docker | 🟢 Production |
| [mihai-home](https://github.com/MihaiGabrielLaudoiu/mihai-home) | Homelab dashboard: containers, system metrics and grouped services | Next.js 16, React 19, Tailwind 4, TypeScript | 🟢 Production |

#### 🌐 Web

| Project | What it is | Stack | Status |
|---------|------------|-------|--------|
| [portfolio-docs](https://github.com/MihaiGabrielLaudoiu/portfolio-docs) | Self-hosted personal portfolio site | Astro, Three.js, TypeScript | 📖 Docs |
| [kaimancorp-docs](https://github.com/MihaiGabrielLaudoiu/kaimancorp-docs) | Public docs for a corporate web platform and an industrial ERP | Node.js, Express, Three.js | 📖 Docs (ERP code proprietary) |
| [webcomponents-3d-showcase](https://github.com/MihaiGabrielLaudoiu/webcomponents-3d-showcase) | Native Web Components integrated with Three.js | Web Components, Three.js | 🟢 Demo |
| [lifeos-docs](https://github.com/MihaiGabrielLaudoiu/lifeos-docs) | Self-hosted personal life management deployment | Laravel, MySQL, Docker | 📖 Docs |
| [List-Save](https://github.com/MihaiGabrielLaudoiu/List-Save) | Supermarket price comparator and shopping lists (showcase) | Web app | 📖 Presentation |

#### 🤖 AI & Automation

| Project | What it is | Stack | Status |
|---------|------------|-------|--------|
| [ai-council](https://github.com/MihaiGabrielLaudoiu/ai-council) | Same question to several LLM engines, answers side by side | Shell, Ollama, OpenRouter | 🟢 Code |
| [free-agents-bench](https://github.com/MihaiGabrielLaudoiu/free-agents-bench) | Benchmark for free-tier LLMs and coding agents | Python, OpenRouter | 🟢 Code |
| [free-ai-gateway](https://github.com/MihaiGabrielLaudoiu/free-ai-gateway) | TTS, STT, OCR and search gateway over free-tier APIs | Python stdlib, OmniRoute | 🟢 Running |
| [harness](https://github.com/MihaiGabrielLaudoiu/harness) | Regression tests for AI agent behaviour: decisions as assertions | Shell | 🟢 Active |
| [job-hunter](https://github.com/MihaiGabrielLaudoiu/job-hunter) | Job-offer aggregator with profile filters and affinity scoring | Python, Click, Rich | 📖 Presentation |
| [marcus-omarchy-docs](https://github.com/MihaiGabrielLaudoiu/marcus-omarchy-docs) | Architecture and safety decisions of Marcus, a local voice assistant | Markdown, Mermaid | 📖 Docs |
| [open-design-docs](https://github.com/MihaiGabrielLaudoiu/open-design-docs) | Self-hosted web UI for the Kimi Code coding agent | Docker | 📖 Docs |
| [finanzas-docs](https://github.com/MihaiGabrielLaudoiu/finanzas-docs) | Personal finance automation pipeline (synthetic data) | Python, pandas, Firefly III | 📖 Docs |

#### 🎮 Games & Creative

| Project | What it is | Stack | Status |
|---------|------------|-------|--------|
| [tidebound](https://github.com/MihaiGabrielLaudoiu/tidebound) | Server-authoritative pirate multiplayer game | Luau, Rojo, Wally | 🟢 Code |
| [survive-the-meme](https://github.com/MihaiGabrielLaudoiu/survive-the-meme) | Round-based multiplayer party game | Luau | 🟢 Code |
| [kimodo-r15-animations](https://github.com/MihaiGabrielLaudoiu/kimodo-r15-animations) | Text-to-animation pipeline for Roblox R15 rigs | Python, Luau | 📖 Docs and scripts |
| [orca-roblox-learning-mcp](https://github.com/MihaiGabrielLaudoiu/orca-roblox-learning-mcp) | Read-only MCP server over a local learning corpus | Python, FastMCP | 🟢 Code |

#### 🔧 Tools

| Project | What it is | Stack | Status |
|---------|------------|-------|--------|
| [basstab](https://github.com/MihaiGabrielLaudoiu/basstab) | WAV bass stem to editable ASCII tab | Rust | 🧪 Prototype |

---

### `11` · Stack by Layer

```text
┌─[ Hardware ]─────────────────────────────────────┐
│  Home Lab Server (Ubuntu 24.04)                  │
│  32 GB RAM • 4 vCPU • 1 TB NVMe                  │
│  50+ Docker containers on custom bridge net      │
└──────────────────────────────────────────────────┘
       │
       ▼
┌─[ Infrastructure ]───────────────────────────────┐
│  Docker Compose • docker-socket-proxy (read-only) │
│  Tailscale mesh VPN • Cloudflare Tunnel           │
│  Nginx reverse proxy • AdGuard DNS               │
│  MariaDB • Redis • Neo4j • MinIO                 │
└──────────────────────────────────────────────────┘
       │
       ▼
┌─[ Platform Services ]────────────────────────────┐
│  Orca ADE • Hermes Agents (sysadmin/finance/sec) │
│  Graphiti MCP + Neo4j • n8n workflows            │
│  Firefly III (finance) • OpenHands • Open Design │
│  Uptime Kuma • Watchtower • Duplicati            │
└──────────────────────────────────────────────────┘
       │
       ▼
┌─[ Applications ]─────────────────────────────────┐
│  mihai-home (Next.js 16 dashboard)               │
│  SysPortal (FastAPI + autonomous sysadmin agent) │
│  KaimanCorp ERP (industrial, proprietary)        │
│  Job Hunter (Python CLI + scrapers)              │
│  Nextcloud • Komga • Readarr • Prowlarr • qBittorrent │
│  Lidarr • Navidrome • Mylar3 • Suwayomi          │
└──────────────────────────────────────────────────┘
```

---

### `00` · Cybersecurity Focus (SOC / blue team)

- **Network hardening**: VLAN segmentation, firewall rules, fail2ban, SSH key-only, port knocking
- **Secret hygiene**: `.env` files never committed, `.secrets/` dir (600), GitHub secret scanning enabled
- **Supply chain**: Multi-stage Docker builds, pinned base images, SBOM generation, Dependabot
- **Observability**: Grafana + Prometheus, Sentry error tracking, Uptime Kuma, structured logging
- **Upcoming repos**: Network defense tools, hardening scripts, audit automation, CTF writeups

---

### 📸 Screenshots (from production)

| Job Hunter Dashboard | Job Hunter Filters |
|:--------------------:|:------------------:|
| ![JH Dashboard](https://raw.githubusercontent.com/MihaiGabrielLaudoiu/job-hunter/main/docs/screenshots/dashboard.png) | ![JH Filters](https://raw.githubusercontent.com/MihaiGabrielLaudoiu/job-hunter/main/docs/screenshots/filters.png) |

---

### 🔗 Connect

- **GitHub**: [@MihaiGabrielLaudoiu](https://github.com/MihaiGabrielLaudoiu)
- **LinkedIn**: [linkedin.com/in/mihai-laudoiu](https://linkedin.com/in/mihai-laudoiu)
- **Web**: [mihai.laudoiu.com](https://mihai.laudoiu.com)

---

<p align="center">
  <sub><code>01001101 01000111 01001100</code> · Built cleanly without exposing internal infrastructure · More security repos coming soon</sub>
</p>
