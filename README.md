# Home Server Network

A local network built around an always-on **mini PC** that hosts:

- **Photo storage**: a self-hosted "personal cloud" for photos (Immich)
- **A Claude agent**: a backend service that can search and organize the photo library
- **A web app**: the front end that talks to the agent

Client devices: a **desktop** (at home) and a **laptop** (often away from home).

These are my build notes and step-by-step guides for each phase. The chat app lives in its own repo, [photo-assistant](https://github.com/A-Toj/photo-assistant). Device names, addresses and IDs in this public copy are replaced with placeholders.

---

## Architecture

```
                 Internet
                    │
               [Your Router]
          ┌─────────┼──────────┐
     (ethernet)  (ethernet/wifi) (wifi / away)
          │         │            │
      [Mini PC]  [Desktop]    [Laptop] ──► Tailscale when away from home
   ├─ Photo storage (Immich)
   ├─ Claude agent backend
   └─ Web app
```

```
Web app (browser) ──► Backend on mini PC ──► Claude API
                              │
                              └──► Tools: Immich API, file system, etc.
```

---

## 1. Network foundation

- **Connect the mini PC by ethernet** (recommended, not required; see [Ethernet vs Wi-Fi](#ethernet-vs-wi-fi)).
- **Give it a fixed IP address** with a DHCP reservation in the router (e.g. `192.168.1.50`).
- **Keep it always on:** in the BIOS, turn on "restore on AC power loss". A small UPS is a nice extra.

### Ethernet vs Wi-Fi

| | Ethernet | Wi-Fi |
|---|---|---|
| Speed | Steady ~110 MB/s (gigabit) | Often 20–60 MB/s, varies |
| Reliability | Almost never drops | Interference, sleep, dropouts |
| Latency | Low and steady | Higher, jumps around |

- Photo uploads and browsing feel the difference most. The Claude agent barely cares.
- If you can't run a cable, in order of preference: **MoCA** (over coax), **powerline adapters**, a **mesh node** near the mini PC, or **plain 5 GHz Wi-Fi** with power saving turned off.

## 2. Mini PC operating system

**Chosen: Proxmox VE (homelab base) → Ubuntu Server 24.04 LTS VM → Docker.**

```
[Immich] [Claude agent] [Web app]     ← Docker containers
[Ubuntu Server VM "docker"]  [future VMs: Home Assistant, test boxes...]
[Proxmox VE]                          ← https://<ip>:8006
[HP EliteDesk 705 G4 Mini]
```

- Proxmox gives snapshots and rollback, scheduled VM backups and room to add more VMs.
- All apps run in Docker inside the Ubuntu VM.
- Optional: **Portainer** for managing containers from a web interface.

## 3. Photo storage

- **[Immich](https://immich.app)**: self-hosted alternative to Google Photos
  - Automatic phone backup, albums, face recognition, search
  - Full REST API, which the Claude agent uses
- Keep photos on a **dedicated drive**, separate from the OS drive.
- **Backups (3-2-1 rule):** nightly `restic`/`rsync` to a second drive, plus an offsite copy (e.g. Backblaze B2).
- Optional: a **Samba (SMB) share** so the desktop can open the photo folder as a network drive.

## 4. Claude agent

**Built as the Photo Assistant** ([guide](docs/phase-5-photo-assistant.md), code in [photo-assistant](https://github.com/A-Toj/photo-assistant)):

- **Claude Agent SDK (Python)**, signed in with Toj's own **Claude Pro subscription** (`CLAUDE_CODE_OAUTH_TOKEN` from `claude setup-token`, valid 1 year). Personal use only.
- Six in-process MCP tools over the Immich API: `search_photos`, `find_photos_by_details`, `get_photo_details`, `list_albums`, `create_album`, `add_to_album`. **No delete or edit.**
- All built-in Claude Code tools are off (`tools=[]`), `permission_mode="dontAsk"`, and settings files are ignored.
- FastAPI + one-page chat UI with thumbnails, in a Docker container on Immich's network, bound to `127.0.0.1:8000`, served at **https://docker.your-tailnet.ts.net:8443** (tailnet only).
- An API-key version is kept unused in `photo-agent/extras/api_agent.py`.

## 5. Remote access (laptop away from home)

- **Recommended: [Tailscale](https://tailscale.com)**. Install it on the mini PC, desktop, laptop and phone.
  - Reach services as `http://minipc:<port>` from anywhere
  - No port forwarding, nothing exposed to the public internet
- **Cloudflare Tunnel:** only if the web app needs a public URL. It needs real authentication.
- **Avoid:** router port forwarding.

## 6. Security checklist

- [ ] Strong passwords and SSH key-only login
- [ ] Automatic security updates (`unattended-upgrades`)
- [ ] Firewall (`ufw`) allowing only the local network and the Tailscale interface
- [ ] Login on the web app
- [ ] Backups tested (restore at least one photo)

---

## Build order

- [x] 1. Install Proxmox, create the Ubuntu VM, install Docker ([guide](docs/phase-1-proxmox-install.md)), done 2026-10-22
- [x] 2. Install Tailscale on all devices, including the Proxmox host ([guide](docs/phase-2-tailscale.md)), done 2026-10-23
- [x] 3. Set up Immich and the storage drive, upload test photos ([guide](docs/phase-3-immich.md)), done 2026-10-24
- [ ] 4. Set up and test backups ([guide](docs/phase-4-backups.md))
- [x] 5. Build the Claude agent with Immich tools ([guide](docs/phase-5-photo-assistant.md), code in [photo-assistant](https://github.com/A-Toj/photo-assistant)), done 2026-10-28
- [x] 6. Web app front end on top of the agent (built together with Phase 5: same guide), live at https://docker.your-tailnet.ts.net:8443, done 2026-10-28
- [ ] Still open: Phase 4 backups (waiting on a backup drive)
- [x] 7. Login page and multiple users, plus hardening: audit log, phone alerts (ntfy), SSH only over Tailscale, SSH login alerts ([guide](docs/phase-7-multi-user.md)), done 2026-10-30
- [ ] 8. (Optional) Cloudflare Tunnel for public access

**Upkeep:** [maintenance.md](docs/maintenance.md) is the update routine (host, VM, Immich, ntfy, assistant, then one reboot) and a log of each run. Last run: 2026-11-25.

- [ ] 9. Share Immich with a friend on another network ([guide, step 11](docs/phase-2-tailscale.md)): access rules saved and invite accepted 2026-11-28, still needs the friend's Immich login and the port test


## Hardware notes

- RAM: 8 GB minimum, 16 GB recommended (Immich face recognition)
- CPU: 4+ cores
- Storage: sized for your photo library, plus an equal-size backup drive
- No GPU needed, because the AI model runs in Anthropic's cloud

## Mini PC specs

- Model: HP EliteDesk 705 G4 DM 35W (TAA)
- CPU: AMD Ryzen 5 PRO 2400GE, 4 cores / 8 threads, 35 W (Radeon Vega graphics)
- RAM: 16 GB (Windows shows 15 because the graphics reserve some)
- Storage: 238 GB SSD (FPI256MWR7), fine for the OS, Docker and Immich's database and thumbnails, **too small for the photo library itself**
- Ethernet: Realtek PCIe GbE, MAC `XX:XX:XX:XX:XX:XX` (use this for the router's DHCP reservation)
- Wi-Fi: Realtek 8851BU USB Wi-Fi 6 adapter, likely **unsupported by Ubuntu 24.04's default kernel**, so use ethernet
- OS: Proxmox VE 9.2 (installed 2026-10-22)

## Current setup

| | Proxmox host | Ubuntu VM 100 (`docker`) |
|---|---|---|
| Address | `192.168.68.50` (web UI `https://192.168.68.50:8006`) | `192.168.68.53` (`ssh toj@192.168.68.53`) |
| MAC (reserved in Deco) | `XX:XX:XX:XX:XX:XX` | `XX:XX:XX:XX:XX:XX` |
| Hostname | `pve.home.arpa` | `docker` |
| Tailscale (works anywhere) | `100.a.b.c`, `https://pve:8006` | `100.x.y.z`, `ssh toj@docker` |
| Software | Proxmox VE 9.2, no-subscription repo | Ubuntu 26.04.1 LTS, Docker, qemu-guest-agent, ufw (SSH only) |
| Resources | 16 GB RAM, 238 GB SSD (ext4 + local-lvm) | 4 cores (host), 10 GB RAM, 100 GB disk, start at boot |

- Network: Deco W3000 mesh (subnet `192.168.68.0/22`, gateway/DNS `192.168.68.1`), mini PC wired to a Deco
- Login: `toj` with SSH key from the desktop (`C:\Users\<you>\.ssh\id_ed25519`)
- Snapshots: `DockerInstallationComplete` (2026-10-22, includes RAM), plus a VM 100 snapshot on 2026-10-23 (Phase 2)
- Tailscale account: A-Toj@github (free plan). Devices: pve, docker, desktop, Windows laptop, MacBook, phone. Key expiry disabled on docker. On pve, the menu was greyed out (expires around April 2027 unless disabled).
- SSH keys: desktop, Windows laptop, MacBook
- Tailscale access rules (2026-11-28): members reach everything; shared users reach only `100.x.y.z` on `tcp:443` (Immich). `docker` is shared with one friend's own account.
- a friend's MacBook is signed in as A-Toj, so the shared-user limit doesn't apply to it. If it's the friend's, remove it from Machines and sign it in with their own account.
- Immich accounts (2026-11-30): Toj (admin) and Big Bird (test)
- Photo drive: SanDisk external SSD, 500 GB, USB passthrough (Vendor/Device ID) to VM 100. ext4, label `photos`, mounted at `/mnt/photos` (mounted by UUID, `nofail`)
- Immich v3.4.2 (updated 2026-11-25) in `~/immich-app` (Docker Compose). Photos at `/mnt/photos/immich`, database at `~/immich-app/postgres`. Bound to `127.0.0.1:2283`, served by `tailscale serve` at **https://docker.your-tailnet.ts.net** (tailnet only). Storage Template on.
- Kernel 7.0.0-44, Claude Agent SDK 0.2.189, Tailscale 1.104.7 (as of 2026-11-25)
- Watch `local-lvm` usage in Proxmox and keep it under ~80%. Remove old snapshots.

### Storage plan (original notes; went with a 500 GB external SanDisk SSD for now)

Photos need a second, bigger drive. Options:

1. **Internal 2.5" SATA SSD/HDD:** check whether this unit has the 2.5" drive bay (open it up or check HP's spec sheet). This is the cleanest option.
2. **External USB 3 drive:** the easiest option. Use a powered drive or a decent enclosure.

Either way, you also need a separate backup drive (see section 3).
