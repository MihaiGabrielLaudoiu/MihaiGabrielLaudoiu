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
  00 · Cybersecurity (IFCT0216)  ──▶ Hardening, Auditing, Network Defense (repos coming soon)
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
  Currently focused on **IT Security Planning & Management (IFCT0216)**, network hardening, secret hygiene, and offensive/defensive labs (HTB/THM). *Dedicated cybersecurity repositories coming soon*.

---

### `10` · Featured Projects

All projects run on a **home lab server** (Ubuntu, 192.168.0.250, 50+ Docker containers) and are documented with real screenshots, architecture diagrams, and AGPL-3.0 licensed code.

| Project | Type | Stack | Status | Links |
|---------|------|-------|--------|-------|
| **[mihai-home](https://github.com/MihaiGabrielLaudoiu/mihai-home)** | Homelab Dashboard | Next.js 16, React 19, Tailwind 4, TypeScript, SWR, Docker | 🟢 Production (port 3080) | [Code](https://github.com/MihaiGabrielLaudoiu/mihai-home) • [Screenshots](https://github.com/MihaiGabrielLaudoiu/mihai-home/tree/main/docs/screenshots) |
| **[SysPortal](https://github.com/MihaiGabrielLaudoiu/SysPortal)** | Server Monitoring + Sysadmin Agent | FastAPI, HTMX, Tailwind, psutil, Docker, Python | 🟢 Production (port 3010) | [Code](https://github.com/MihaiGabrielLaudoiu/SysPortal) • [Screenshots](https://github.com/MihaiGabrielLaudoiu/SysPortal/tree/main/docs/screenshots) |
| **[job-hunter](https://github.com/MihaiGabrielLaudoiu/job-hunter)** | Job Radar (Presentation) | Python, Click, Playwright, Anthropic, Rich | 📖 Presentation only | [Repo](https://github.com/MihaiGabrielLaudoiu/job-hunter) • [Screenshots](https://github.com/MihaiGabrielLaudoiu/job-hunter/tree/main/docs/screenshots) |
| **[kaimancorp-docs](https://github.com/MihaiGabrielLaudoiu/kaimancorp-docs)** | Industrial ERP Documentation | Markdown, Mermaid, Prisma Schema, OpenAPI | 📖 Docs only (ERP proprietary) | [Repo](https://github.com/MihaiGabrielLaudoiu/kaimancorp-docs) |
| **[homelab-agents-stack](https://github.com/MihaiGabrielLaudoiu/homelab-agents-stack)** | Multi-Agent Docker Stack | Docker Compose, Hermes, AgentCore, Graphiti, Neo4j, n8n, Firefly III | 🟢 Running | [Repo](https://github.com/MihaiGabrielLaudoiu/homelab-agents-stack) |
| **[free-ai-gateway](https://github.com/MihaiGabrielLaudoiu/free-ai-gateway)** | TTS/STT/OCR/Search Gateway | Python stdlib, OmniRoute, free-tier APIs | 🟢 Running | [Repo](https://github.com/MihaiGabrielLaudoiu/free-ai-gateway) |
| **[List-Save](https://github.com/MihaiGabrielLaudoiu/List-Save)** | Grocery Price Comparator | Presentation | 📖 Presentation only | [Repo](https://github.com/MihaiGabrielLaudoiu/List-Save) |
| **[webcomponents-3d-showcase](https://github.com/MihaiGabrielLaudoiu/webcomponents-3d-showcase)** | Three.js + Web Components | Three.js, Custom Elements, Shadow DOM | 🟢 Demo | [Repo](https://github.com/MihaiGabrielLaudoiu/webcomponents-3d-showcase) |
| **[harness](https://github.com/MihaiGabrielLaudoiu/harness)** | AI Agent Regression Tests | TypeScript, decisions-as-assertions | 🟢 Active | [Repo](https://github.com/MihaiGabrielLaudoiu/harness) |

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

### `00` · Cybersecurity Focus (IFCT0216)

- **Network hardening**: VLAN segmentation, firewall rules, fail2ban, SSH key-only, port knocking
- **Secret hygiene**: `.env` files never committed, `.secrets/` dir (600), GitHub secret scanning enabled
- **Supply chain**: Multi-stage Docker builds, pinned base images, SBOM generation, Dependabot
- **Observability**: Grafana + Prometheus, Sentry error tracking, Uptime Kuma, structured logging
- **Upcoming repos**: Network defense tools, hardening scripts, audit automation, CTF writeups

---

### 📸 Screenshots (from production)

| mihai-home Dashboard | SysPortal System Metrics |
|:--------------------:|:------------------------:|
| ![mihai-home](https://raw.githubusercontent.com/MihaiGabrielLaudoiu/mihai-home/main/docs/screenshots/mihai-home-dashboard.png) | ![SysPortal](https://raw.githubusercontent.com/MihaiGabrielLaudoiu/SysPortal/main/docs/screenshots/sysportal-dashboard.png) |

| SysPortal Services | SysPortal Network |
|:------------------:|:-----------------:|
| ![Services](https://raw.githubusercontent.com/MihaiGabrielLaudoiu/SysPortal/main/docs/screenshots/services.png) | ![Network](https://raw.githubusercontent.com/MihaiGabrielLaudoiu/SysPortal/main/docs/screenshots/network.png) |

| Job Hunter Dashboard | Job Hunter Filters |
|:--------------------:|:------------------:|
| ![JH Dashboard](https://raw.githubusercontent.com/MihaiGabrielLaudoiu/job-hunter/main/docs/screenshots/dashboard.png) | ![JH Filters](https://raw.githubusercontent.com/MihaiGabrielLaudoiu/job-hunter/main/docs/screenshots/filters.png) |

---

### 🔗 Connect

- **Email**: mihai@laudoiu.com
- **Web**: [mihai.laudoiu.com](https://mihai.laudoiu.com)
- **GitHub**: [@MihaiGabrielLaudoiu](https://github.com/MihaiGabrielLaudoiu)
- **LinkedIn**: [linkedin.com/in/mihai-laudoiu](https://linkedin.com/in/mihai-laudoiu)

---

<p align="center">
  <sub><code>01001101 01000111 01001100</code> · Built cleanly without exposing internal infrastructure · More security repos coming soon</sub>
</p>
