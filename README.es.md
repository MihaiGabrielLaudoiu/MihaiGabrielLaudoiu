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
  00 · Seguridad Defensiva (SOC / blue team) ──▶ Hardening, detección y defensa de red (ver Proyectos Destacados)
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
  Actualmente cursando *Planificación y Gestión de la Seguridad Informática (IFCT0216)*, enfocado en *hardening*, higiene de secretos, seguridad en red y monitorización del homelab. Orientado a un puesto **SOC / blue team**: rutas SOC de TryHackMe y CompTIA Security+ planificadas. *Cuatro repositorios de ciberseguridad son públicos, ver Proyectos Destacados*.

---

### `10` · Proyectos Destacados

Los repos de documentación describen configuraciones reales que corren en un servidor homelab. Los repos de código tienen su propia licencia, indicada en cada repo. Portfolio: [mihai.laudoiu.com](https://mihai.laudoiu.com)

#### 🛡️ Ciberseguridad

| Proyecto | Qué es | Stack | Estado |
|----------|--------|-------|--------|
| [homelab-docker-hardening](https://github.com/MihaiGabrielLaudoiu/homelab-docker-hardening) | Hardening Docker con mínimo privilegio: socket proxy, segmentación, política de secretos | Docker, Compose, docker-socket-proxy | 📖 Docs |
| [bug-bounty-workflow](https://github.com/MihaiGabrielLaudoiu/bug-bounty-workflow) | Metodología de bug bounty con alcance primero y plantillas de informe | Plantillas Markdown | 📖 Docs |
| [homelab-dns-network](https://github.com/MihaiGabrielLaudoiu/homelab-dns-network) | DNS y red: AdGuard Home, Cloudflare Tunnel, Tailscale, política de firewall | AdGuard Home, Cloudflare Tunnel, Tailscale | 📖 Docs |
| [nextcloud-secure-homelab](https://github.com/MihaiGabrielLaudoiu/nextcloud-secure-homelab) | Nextcloud con imagen propia, DNS dividido y hardening | Nextcloud, MariaDB, Redis, Cloudflare Tunnel | 📖 Docs |

#### 🖥️ Sistemas y Homelab

| Proyecto | Qué es | Stack | Estado |
|----------|--------|-------|--------|
| [homelab-agents-stack](https://github.com/MihaiGabrielLaudoiu/homelab-agents-stack) | Stack Docker Compose multi-agente autoalojado | Docker Compose, Hermes, Graphiti, Neo4j, n8n | 🟢 Corriendo |
| [homelab-ops-monitoring](https://github.com/MihaiGabrielLaudoiu/homelab-ops-monitoring) | Monitorización, backups con Duplicati, alertas ntfy, Watchtower | Uptime Kuma, Duplicati, ntfy, Watchtower | 📖 Docs |
| [homelab-media-library](https://github.com/MihaiGabrielLaudoiu/homelab-media-library) | Biblioteca multimedia: cómics, manga, libros y música | Komga, Komf, Suwayomi, Navidrome | 📖 Docs |
| [SysPortal](https://github.com/MihaiGabrielLaudoiu/SysPortal) | Dashboard FastAPI del servidor con agente sysadmin autónomo | FastAPI, HTMX, psutil, Docker | 🟢 Producción |
| [mihai-home](https://github.com/MihaiGabrielLaudoiu/mihai-home) | Dashboard del homelab: contenedores, métricas y servicios por grupos | Next.js 16, React 19, Tailwind 4, TypeScript | 🟢 Producción |

#### 🌐 Web

| Proyecto | Qué es | Stack | Estado |
|----------|--------|-------|--------|
| [portfolio-docs](https://github.com/MihaiGabrielLaudoiu/portfolio-docs) | Portfolio personal autoalojado | Astro, Three.js, TypeScript | 📖 Docs |
| [kaimancorp-docs](https://github.com/MihaiGabrielLaudoiu/kaimancorp-docs) | Docs públicas de una plataforma web corporativa y un ERP industrial | Node.js, Express, Three.js | 📖 Docs (código ERP propietario) |
| [webcomponents-3d-showcase](https://github.com/MihaiGabrielLaudoiu/webcomponents-3d-showcase) | Web Components nativos integrados con Three.js | Web Components, Three.js | 🟢 Demo |
| [lifeos-docs](https://github.com/MihaiGabrielLaudoiu/lifeos-docs) | Despliegue autoalojado de gestión de vida personal | Laravel, MySQL, Docker | 📖 Docs |
| [List-Save](https://github.com/MihaiGabrielLaudoiu/List-Save) | Comparador de precios de supermercados y listas de compra (showcase) | Aplicación web | 📖 Presentación |

#### 🤖 IA y Automatización

| Proyecto | Qué es | Stack | Estado |
|----------|--------|-------|--------|
| [ai-council](https://github.com/MihaiGabrielLaudoiu/ai-council) | La misma pregunta a varios motores LLM, respuestas en paralelo | Shell, Ollama, OpenRouter | 🟢 Código |
| [free-agents-bench](https://github.com/MihaiGabrielLaudoiu/free-agents-bench) | Benchmark de LLM y agentes de código de nivel gratuito | Python, OpenRouter | 🟢 Código |
| [free-ai-gateway](https://github.com/MihaiGabrielLaudoiu/free-ai-gateway) | Gateway TTS, STT, OCR y búsqueda sobre APIs gratuitas | Python stdlib, OmniRoute | 🟢 Corriendo |
| [harness](https://github.com/MihaiGabrielLaudoiu/harness) | Tests de regresión para el comportamiento de agentes IA: decisiones como aserciones | Shell | 🟢 Activo |
| [job-hunter](https://github.com/MihaiGabrielLaudoiu/job-hunter) | Agregador de ofertas de empleo con filtros de perfil y puntuación de afinidad | Python, Click, Rich | 📖 Presentación |
| [marcus-omarchy-docs](https://github.com/MihaiGabrielLaudoiu/marcus-omarchy-docs) | Decisiones de arquitectura y seguridad de Marcus, asistente de voz local | Markdown, Mermaid | 📖 Docs |
| [open-design-docs](https://github.com/MihaiGabrielLaudoiu/open-design-docs) | Interfaz web autoalojada para el agente de código Kimi Code | Docker | 📖 Docs |
| [finanzas-docs](https://github.com/MihaiGabrielLaudoiu/finanzas-docs) | Pipeline de automatización de finanzas personales (datos sintéticos) | Python, pandas, Firefly III | 📖 Docs |

#### 🎮 Juegos y Creativo

| Proyecto | Qué es | Stack | Estado |
|----------|--------|-------|--------|
| [tidebound](https://github.com/MihaiGabrielLaudoiu/tidebound) | Juego pirata multijugador con autoridad en el servidor | Luau, Rojo, Wally | 🟢 Código |
| [survive-the-meme](https://github.com/MihaiGabrielLaudoiu/survive-the-meme) | Juego de fiesta multijugador por rondas | Luau | 🟢 Código |
| [kimodo-r15-animations](https://github.com/MihaiGabrielLaudoiu/kimodo-r15-animations) | Pipeline de texto a animación para rigs R15 de Roblox | Python, Luau | 📖 Docs y scripts |
| [orca-roblox-learning-mcp](https://github.com/MihaiGabrielLaudoiu/orca-roblox-learning-mcp) | Servidor MCP de solo lectura sobre un corpus de aprendizaje local | Python, FastMCP | 🟢 Código |

#### 🔧 Herramientas

| Proyecto | Qué es | Stack | Estado |
|----------|--------|-------|--------|
| [basstab](https://github.com/MihaiGabrielLaudoiu/basstab) | Del stem de bajo en WAV a una tablatura ASCII editable | Rust | 🧪 Prototipo |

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

### `00` · Enfoque Ciberseguridad (SOC / blue team)

- **Hardening de red**: Segmentación VLAN, reglas firewall, fail2ban, SSH solo claves, port knocking
- **Higiene de secretos**: `.env` nunca commiteados, directorio `.secrets/` (600), GitHub secret scanning activo
- **Supply chain**: Builds Docker multi-etapa, imágenes base pinned, generación SBOM, Dependabot
- **Observabilidad**: Grafana + Prometheus, Sentry error tracking, Uptime Kuma, logging estructurado
- **Próximos repos**: Herramientas defensa de red, scripts hardening, automatización auditoría, writeups CTF

---

### 📸 Capturas (desde producción)

| Job Hunter Dashboard | Job Hunter Filtros |
|:--------------------:|:------------------:|
| ![JH Dashboard](https://raw.githubusercontent.com/MihaiGabrielLaudoiu/job-hunter/main/docs/screenshots/dashboard.png) | ![JH Filtros](https://raw.githubusercontent.com/MihaiGabrielLaudoiu/job-hunter/main/docs/screenshots/filters.png) |

---

### 🔗 Contacto

- **GitHub**: [@MihaiGabrielLaudoiu](https://github.com/MihaiGabrielLaudoiu)
- **LinkedIn**: [linkedin.com/in/mihai-laudoiu](https://linkedin.com/in/mihai-laudoiu)
- **Web**: [mihai.laudoiu.com](https://mihai.laudoiu.com)

---

<p align="center">
  <sub><code>01001101 01000111 01001100</code> · Documentado sin exponer infraestructura interna · Próximamente repos de ciberseguridad</sub>
</p>
