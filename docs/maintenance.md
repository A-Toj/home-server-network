# Maintenance: updating everything

Do this every month or two, or when Immich puts out a release you want. It takes about 30 minutes, and most of that is waiting. The order matters: update everything first, then reboot the host **once**, so the VM also comes back up on its new kernel.

## Before you start

1. **Check what's new.** Read the Immich release notes (github.com/immich-app/immich/releases) for anything marked *breaking*. Patch and minor releases within v3 have needed nothing special so far.
2. **Snapshot VM 100** in Proxmox (VM 100, then Snapshots, then Take Snapshot) without RAM. If something breaks, you roll back.

> **Why a snapshot:** it's the only "undo" until Phase 4 backups exist. Delete it after a week or so, once everything is fine, because snapshots slowly fill `local-lvm`.

## 1. Proxmox host (web UI)

`https://pve:8006`, then **pve**, then **Updates**, then **Refresh**, then **Upgrade**. In the shell that opens, type `Y`. Press Enter to keep the defaults for config-file questions. **Don't reboot yet.**

## 2. Ubuntu VM (`ssh toj@docker`)

```bash
sudo apt update && sudo apt full-upgrade -y
```

## 3. Immich

The compose file pins Valkey by digest. Before you pull, compare the pin with the one in the new release's `docker-compose.yml` (in the release's assets), and swap it with `sed` if it changed:

```bash
cd ~/immich-app
grep -o 'valkey:9@sha256:[0-9a-f]*' docker-compose.yml        # current pin
sed -i 's/valkey:9@sha256:OLD/valkey:9@sha256:NEW/' docker-compose.yml   # only if the release changed it
docker compose pull && docker compose up -d
```

> **Why the pin matters:** `immich-server:v3` follows the latest v3 release by itself, but the Valkey digest doesn't. If you leave an old one, Immich may run against a cache version it wasn't tested with.

## 4. ntfy and the Photo Assistant

```bash
cd ~/ntfy && docker compose pull && docker compose up -d
cd ~/photo-agent && docker compose build --pull --no-cache && docker compose up -d
```

`--no-cache` makes pip fetch the newest `claude-agent-sdk` allowed by `requirements.txt`. If you changed `requirements.txt` on the desktop, first copy it across from the **desktop** (after `cd C:\Users\<you>\Documents\Projects\HomeServerNetwork`): `scp photo-agent\requirements.txt toj@docker:~/photo-agent/`.

## 5. Clean up

```bash
docker image prune -f && docker builder prune -f
```

Images left behind under an old digest pin (like the previous Valkey) aren't "dangling", so the prune skips them. Remove them by ID from `docker images` (`docker rmi <id>`) if you want the space back.

## 6. Reboot the host

In Proxmox, click **Reboot** at the top right of the pve page (never **Shutdown**: nobody is there to press the power button). The host and VM come back on their own in a couple of minutes.

## 7. Check

```bash
uname -r; ls /var/run/reboot-required 2>/dev/null || echo "no reboot needed"
docker ps --format '{{.Names}}\t{{.Status}}'
curl -s http://127.0.0.1:2283/api/server/version
docker exec photo_agent pip list | grep claude
systemctl --failed
```

Then send the assistant one message and make sure it answers. While you're at it, look at the Tailscale admin console's **Machines** list and remove any device you don't recognize.

---

## Log

| Date | What changed | Notes |
|---|---|---|
| 2026-11-25 | Proxmox host: 41 Debian updates. VM: 24 packages, kernel 7.0.0-42 to 7.0.0-44. Immich 3.3.5 to **3.4.2** (Valkey pin `c123e3715db6…` to `418652cfb58e…`). Agent SDK 0.2.174 to **0.2.189** (`requirements.txt` now `>=0.2.189`). ntfy refreshed. Tailscale 1.104.7. | Snapshot first. All containers healthy after the reboot, and ntfy is healthy. The assistant answered a test chat. The Immich API had no breaking changes for the assistant's tools: I compared the 3.3.5 and 3.4.2 OpenAPI specs. Disk: 18% on `/`, 3% on `/mnt/photos`. The audit log since Oct 30 is clean, and the only SSH logins came from the desktop. One new MacBook on the tailnet was added by Toj (confirmed 2026-11-26). |
| 2026-11-26 | Phone uploads fixed: Tailscale was disconnected on the phone. Immich app on the phone updated to 3.4.2. | 13 files (835 MB) uploaded once it reconnected. |
| 2026-11-28 | Tailscale access rules: members reach everything, shared users reach only port 443 on `docker`. `docker` shared with a friend's own account. | Immich and Proxmox still open on Toj's devices. The friend's Immich login and the port test are still to do. Details: Phase 2, step 11. |
| 2026-11-30 | Health check only. | All six containers up, Immich 3.4.2. Disk: 18% on `/`, 8% on `/mnt/photos` (31 GB). |
