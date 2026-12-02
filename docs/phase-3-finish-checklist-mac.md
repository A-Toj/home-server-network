# Phase 3: Finish checklist (from the MacBook)

Status so far: the SanDisk is mounted at `/mnt/photos`, Immich v3.3.5 is running, 2 test photos are uploaded and stored in `library/` on the SanDisk.

**Before you start:** make sure **Tailscale is connected** on the Mac (menu bar icon → Connected).

| What | Address |
|---|---|
| Immich | https://docker.your-tailnet.ts.net |
| Proxmox | https://pve:8006 |
| SSH | `ssh toj@docker` (in Terminal) |

---

## 1. Phone backup test

1. Install the **Immich** app on the phone.
2. Make sure the phone's **Tailscale app is connected**.
3. Open Immich → Server URL: `https://docker.your-tailnet.ts.net` → log in with the admin account.
4. Tap the **cloud icon** (Backup) → **Select albums** → pick **one small album**.
5. Start the backup and wait for it to finish.
6. Check that the photos appear at https://docker.your-tailnet.ts.net on the Mac.

Once that works:
- [ ] Add your main album (Recents / Camera Roll)
- [ ] Turn on **background backup**
- [ ] Do the first big backup **on Wi-Fi, plugged in**

## 2. Check the files on the SanDisk

In **Terminal** on the Mac:

```bash
ssh toj@docker
```

```bash
sudo du -sh /mnt/photos/immich/*
```

`library` and `thumbs` should grow as the phone uploads. (`sudo` asks for your Ubuntu password.)

## 3. Lockdown test

This only works when the Mac is **on home Wi-Fi**. In Safari or Chrome, open:

```
http://192.168.68.53:2283
```

- [ ] It should **fail to load** ("can't connect"). That's the goal. It proves Immich is only reachable through Tailscale's HTTPS address.
- If it **does** load, stop and tell Claude.

## 4. Reboot test

In the SSH session:

```bash
sudo reboot
```

Wait about 1 minute, then check:

- [ ] https://docker.your-tailnet.ts.net loads by itself (no commands needed)
- [ ] `ssh toj@docker` works, then run `df -h /mnt/photos`, which should still show `/dev/sdb1`
- [ ] `cd ~/immich-app && docker compose ps`: all 4 containers say **healthy**

## 5. Snapshot

At https://pve:8006 → **100 (docker)** → **Snapshots** → **Take Snapshot**

- Name: `immich-installed`
- Include RAM: **unchecked**

---

## Done when

- [ ] The phone backed up a test album
- [ ] The lockdown test fails to load (good)
- [ ] Immich comes back by itself after a reboot
- [ ] The `immich-installed` snapshot exists

Send Claude screenshots of the lockdown test and the post-reboot page, and Phase 3 gets marked complete.

## Handy commands

| Command | What it does |
|---|---|
| `exit` or Ctrl+D | Leave the SSH session |
| `docker compose ps` | Container status (run inside `~/immich-app`) |
| `docker compose logs -f immich-server` | Live Immich logs (Ctrl+C to stop watching) |
| `df -h /mnt/photos` | Space left on the SanDisk |

## If something goes wrong

- **Immich page won't load:** check Tailscale is connected on the Mac. Then SSH in, `cd ~/immich-app`, and `docker compose ps`.
- **A container isn't healthy:** `docker compose logs -f immich-server` and send Claude a screenshot.
- **`/mnt/photos` is empty after the reboot:** the SanDisk may have come unplugged. Immich will refuse to start, which is intentional, so it doesn't write to the wrong disk. Check the cable on the mini PC.
- **The phone can't connect:** the phone's Tailscale is off, or the URL is missing `https://`.
