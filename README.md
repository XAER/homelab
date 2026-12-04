<div align="center">

# 🏠 My Homelab

**Self-hosted, tinkered with, and occasionally broken on purpose.**

![Proxmox](https://img.shields.io/badge/Proxmox-VE-E57000?style=for-the-badge&logo=proxmox&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-containers-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Home Assistant](https://img.shields.io/badge/Home%20Assistant-automation-18BCF2?style=for-the-badge&logo=homeassistant&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-remote%20access-242424?style=for-the-badge&logo=tailscale&logoColor=white)

<br>

<img src="homelab.png" alt="Network diagram of my homelab" width="100%">

</div>

---

## 🧱 Hardware

| Machine | Role |
|---|---|
| 2× Proxmox VE nodes | LXCs and VMs |
| Synology DS1522+ (5× 8 TB IronWolf) | Storage, backups, containers |
| Mac Mini M1 (16 GB) | Local AI inference |
| Raspberry Pi 3 | Camera server |
| Ryzen 5 7600X + RX 7800 XT | Desktop and game streaming host |

## 📦 Services

| Area | Stack |
|---|---|
| 🌐 **Network** | Caddy · AdGuard Home · Tailscale · Cloudflare Tunnel |
| 🔐 **Identity** | PocketID (OIDC) · Vaultwarden |
| 🎬 **Media** | Jellyfin · Plex · Seerr · Radarr · Sonarr · Prowlarr · qBittorrent |
| 📚 **Books** | Shelfmark · Calibre-Web Automated · Kavita |
| 📷 **Files and photos** | Immich · Syncthing |
| 🛠️ **Dev** | Forgejo + Actions runner · Supabase · IT Tools |
| 📊 **Ops** | Portainer · Uptime Kuma · WUD · Homarr · Speedtest Tracker |
| 🏡 **Smart home** | Home Assistant · Zigbee / Thread · motionEye |
| 🎮 **Games** | Pterodactyl (Minecraft) · Sunshine + Moonlight Web |
| 🤖 **AI** | Ollama |

## 🔀 How a request travels

```text
📱 Client  ──(LAN / Tailscale)──▶  🔀 Caddy  ──▶  📦 Services  ──▶  💾 NAS
    │                          reverse proxy + TLS
    └──── DNS lookup ────▶  🛡️ AdGuard Home
```

## 🧭 Principles

- **Own the infrastructure.** If it can reasonably run at home, it does.
- **Keep it simple.** One container beats a five-service stack.
- **Private by default.** Remote access goes through a VPN; public exposure is the exception.
- **Learn by doing.** This is a playground as much as a production setup.

## 🗺️ Explore the diagram

1. Open [homelab-diagram](https://goblinmine.github.io/homelab-diagram/)
2. Press `Ctrl+O`
3. Load [`homelab.json`](homelab.json)

---

<div align="center">
<sub>Diagram made with <a href="https://github.com/Goblinmine/homelab-diagram">Goblinmine/homelab-diagram</a></sub>
</div>
