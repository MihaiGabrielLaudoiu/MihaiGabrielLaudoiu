# Mihai Gabriel Laudoiu

[English](README.md) | [Español](README.es.md)

<p align="center">
  <img src="assets/banner.svg" alt="Mihai Gabriel Laudoiu — Sistemas, Redes, Desarrollo Web y Ciberseguridad" width="100%" />
</p>

```text
┌─[ mihai@homelab ]─[ ~/perfil ]
└──$ cat /etc/hybrid-profile
  01 · Sistemas y Redes (SMR)    ──▶ Cableado físico, switches, VLANs, servidores Linux/Windows
  10 · Desarrollo Web (DAW)      ──▶ Apps full-stack, Web Components, Three.js, Docker, CI
  11 · Erasmus+ Turquía (Bursa)  ──▶ Redes, Robótica, CNC mecanizado/láser e impresión 3D metal
  00 · Ciberseguridad (IFCT0216) ──▶ Hardening, auditoría y defensa de red (próximos repos)
```

---

### `01` · Perfil Híbrido y Trayectoria

- **SMR — Sistemas Microinformáticos y Redes** (*IES Gregorio Prieto, Valdepeñas*):
  Base práctica desde **Capa 1 hasta servicios en producción**: montaje y crimpado de cableado de red desde 0, *patch panels*, configuración de *switches*, VLANs y enrutamiento, administración de Linux y Windows Server, y despliegue de servicios de red (DNS, DHCP, SSH, HTTP/TLS, homelab en Docker).
- **Movilidad Erasmus+ — Bursa, Turquía** (*IES Gregorio Prieto → Mehmet Kemal Coşkunöz Vocational and Technical High School*):
  Estancia técnica internacional de 12 días en el proyecto *"How Internet works"* (eTwinning / Erasmus+): cableado y servicios de red (DHCP/DNS/routing en Raspberry Pi), **CNC mecanizado**, **CNC láser**, **impresión 3D en metal**, **automatización con robótica** y programación web.
- **DAW — Desarrollo de Aplicaciones Web** (*IES Maestre de Calatrava, Ciudad Real*):
  Desarrollo web full-stack, **Web Components** nativos, Java/Node.js/Python/PHP, bases de datos SQL y despliegues con Docker. Referencia de proyectos de clase: [`DAW-MaestreCalatrava`](https://github.com/DAW-MaestreCalatrava).
- **Ciberseguridad (En curso · IFCT0216)**:
  Actualmente cursando *Planificación y Gestión de la Seguridad Informática (IFCT0216)*, enfocado en *hardening*, higiene de secretos, seguridad en red, y labs ofensivos/defensivos (HTB/THM). *Repositorios dedicados de ciberseguridad próximamente*.

---

### `10` · Proyectos Destacados

Todos los proyectos corren en un **home lab servidor** (Ubuntu, 192.168.0.250, 50+ contenedores Docker) y están documentados con capturas reales, diagramas de arquitectura, y código bajo AGPL-3.0.

| Proyecto | Tipo | Stack | Estado | Enlaces |
|----------|------|-------|--------|---------|
| **[mihai-home](https://github.com/MihaiGabrielLaudoiu/mihai-home)** | Dashboard Homelab | Next.js 16, React 19, Tailwind 4, TypeScript, SWR, Docker | 🟢 Producción (puerto 3080) | [Código](https://github.com/MihaiGabrielLaudoiu/mihai-home) • [Capturas](https://github.com/MihaiGabrielLaudoiu/mihai-home/tree/main/docs/screenshots) |
| **[SysPortal](https://github.com/MihaiGabrielLaudoiu/SysPortal)** | Monitor + Agente Sysadmin | FastAPI, HTMX, Tailwind, psutil, Docker, Python | 🟢 Producción (puerto 3010) | [Código](https://github.com/MihaiGabrielLaudoiu/SysPortal) • [Capturas](https://github.com/MihaiGabrielLaudoiu/SysPortal/tree/main/docs/screenshots) |
| **[job-hunter](https://github.com/MihaiGabrielLaudoiu/job-hunter)** | Radar Empleo (Presentación) | Python, Click, Playwright, Anthropic, Rich | 📖 Solo presentación | [Repo](https://github.com/MihaiGabrielLaudoiu/job-hunter) • [Capturas](https://github.com/MihaiGabrielLaudoiu/job-hunter/tree/main/docs/screenshots) |
| **[kaimancorp-docs](https://github.com/MihaiGabrielLaudoiu/kaimancorp-docs)** | Documentación ERP Industrial | Markdown, Mermaid, Schema Prisma, OpenAPI | 📖 Solo docs (ERP propietario) | [Repo](https://github.com/MihaiGabrielLaudoiu/kaimancorp-docs) |
| **[homelab-agents-stack](https://github.com/MihaiGabrielLaudoiu/homelab-agents-stack)** | Stack Multi-Agente Docker | Docker Compose, Hermes, AgentCore, Graphiti, Neo4j, n8n, Firefly III | 🟢 Corriendo | [Repo](https://github.com/MihaiGabrielLaudoiu/homelab-agents-stack) |
| **[free-ai-gateway](https://github.com/MihaiGabrielLaudoiu/free-ai-gateway)** | Gateway TTS/STT/OCR/Search | Python stdlib, OmniRoute, APIs free-tier | 🟢 Corriendo | [Repo](https://github.com/MihaiGabrielLaudoiu/free-ai-gateway) |
| **[List-Save](https://github.com/MihaiGabrielLaudoiu/List-Save)** | Comparador Precios Supermercado | Presentación | 📖 Solo presentación | [Repo](https://github.com/MihaiGabrielLaudoiu/List-Save) |
| **[webcomponents-3d-showcase](https://github.com/MihaiGabrielLaudoiu/webcomponents-3d-showcase)** | Three.js + Web Components | Three.js, Custom Elements, Shadow DOM | 🟢 Demo | [Repo](https://github.com/MihaiGabrielLaudoiu/webcomponents-3d-showcase) |
| **[harness](https://github.com/MihaiGabrielLaudoiu/harness)** | Tests Regresión Agentes IA | TypeScript, decisions-as-assertions | 🟢 Activo | [Repo](https://github.com/MihaiGabrielLaudoiu/harness) |

---

### `11` · Stack por Capa

```text
┌─[ Hardware ]─────────────────────────────────────┐
│  Servidor Home Lab (Ubuntu 24.04)                │
│  32 GB RAM • 4 vCPU • 1 TB NVMe                  │
│  50+ contenedores Docker en red bridge custom    │
└──────────────────────────────────────────────────┘
       │
       ▼
┌─[ Infraestructura ]───────────────────────────────┐
│  Docker Compose • docker-socket-proxy (solo lectura) │
│  VPN mesh Tailscale • Cloudflare Tunnel            │
│  Nginx reverse proxy • AdGuard DNS                 │
│  MariaDB • Redis • Neo4j • MinIO                   │
└──────────────────────────────────────────────────┘
       │
       ▼
┌─[ Servicios de Plataforma ]────────────────────────┐
│  Orca ADE • Hermes Agents (sysadmin/finanzas/sec)  │
│  Graphiti MCP + Neo4j • n8n workflows              │
│  Firefly III (finanzas) • OpenHands • Open Design  │
│  Uptime Kuma • Watchtower • Duplicati              │
└──────────────────────────────────────────────────┘
       │
       ▼
┌─[ Aplicaciones ]───────────────────────────────────┐
│  mihai-home (Dashboard Next.js 16)                 │
│  SysPortal (FastAPI + agente sysadmin autónomo)    │
│  KaimanCorp ERP (industrial, propietario)          │
│  Job Hunter (Python CLI + scrapers)                │
│  Nextcloud • Komga • Readarr • Prowlarr • qBittorrent │
│  Lidarr • Navidrome • Mylar3 • Suwayomi            │
└──────────────────────────────────────────────────┘
```

---

### `00` · Enfoque Ciberseguridad (IFCT0216)

- **Hardening de red**: Segmentación VLAN, reglas firewall, fail2ban, SSH solo claves, port knocking
- **Higiene de secretos**: `.env` nunca commiteados, directorio `.secrets/` (600), GitHub secret scanning activo
- **Supply chain**: Builds Docker multi-etapa, imágenes base pinned, generación SBOM, Dependabot
- **Observabilidad**: Grafana + Prometheus, Sentry error tracking, Uptime Kuma, logging estructurado
- **Próximos repos**: Herramientas defensa de red, scripts hardening, automatización auditoría, writeups CTF

---

### 📸 Capturas (desde producción)

| mihai-home Dashboard | SysPortal Métricas Sistema |
|:--------------------:|:------------------------:|
| ![mihai-home](https://raw.githubusercontent.com/MihaiGabrielLaudoiu/mihai-home/main/docs/screenshots/mihai-home-dashboard.png) | ![SysPortal](https://raw.githubusercontent.com/MihaiGabrielLaudoiu/SysPortal/main/docs/screenshots/sysportal-dashboard.png) |

| SysPortal Servicios | SysPortal Red |
|:------------------:|:-----------------:|
| ![Servicios](https://raw.githubusercontent.com/MihaiGabrielLaudoiu/SysPortal/main/docs/screenshots/services.png) | ![Red](https://raw.githubusercontent.com/MihaiGabrielLaudoiu/SysPortal/main/docs/screenshots/network.png) |

| Job Hunter Dashboard | Job Hunter Filtros |
|:--------------------:|:------------------:|
| ![JH Dashboard](https://raw.githubusercontent.com/MihaiGabrielLaudoiu/job-hunter/main/docs/screenshots/dashboard.png) | ![JH Filtros](https://raw.githubusercontent.com/MihaiGabrielLaudoiu/job-hunter/main/docs/screenshots/filters.png) |

---

### 🔗 Contacto

- **Email**: mihai@laudoiu.com
- **Web**: [mihai.laudoiu.com](https://mihai.laudoiu.com)
- **GitHub**: [@MihaiGabrielLaudoiu](https://github.com/MihaiGabrielLaudoiu)
- **LinkedIn**: [linkedin.com/in/mihai-laudoiu](https://linkedin.com/in/mihai-laudoiu)

---

<p align="center">
  <sub><code>01001101 01000111 01001100</code> · Documentado sin exponer infraestructura interna · Próximamente repos de ciberseguridad</sub>
</p>
