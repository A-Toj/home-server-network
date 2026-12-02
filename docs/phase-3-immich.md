# Phase 3: Photo drive and Immich

**Goal:** a dedicated photo drive attached to the Docker VM, with **Immich** running on it, reachable from every device at `https://docker.your-tailnet.ts.net` and backing up the phone automatically.

**Time:** about 1.5 to 2 hours (plus shopping). Part A needs you **at home**. Everything after that can be done remotely.

```
Phone / laptops ──Tailscale HTTPS──► tailscale serve (VM) ──► Immich on 127.0.0.1:2283
                                                                  │
                     VM SSD (100 GB): Immich database ◄───────────┤
                     Photo drive (/mnt/photos): originals ◄───────┘
```

---

## Part A: Pick and attach the photo drive (at home)

### A1. Check for an internal 2.5" bay

Power the mini PC off from Proxmox (**pve → Shutdown**, only when you're at home), unplug it, and remove the top cover.

- Look for a **2.5" drive caddy/bracket** and a **SATA data/power cable** plugged into the motherboard.
- Many of these HP Minis ship **without** the SATA cable and caddy. If the connector is there but there's no cable, the HP part is cheap but model-specific, so search for "EliteDesk 705 G4 DM SATA cable".

### A2. Choose the drive

| Option | Pros | Cons |
|---|---|---|
| **Internal 2.5" SATA SSD** (recommended if the bay and cable exist) | Fastest, nothing to bump or unplug, simplest to pass through | Needs the bay and cable. You have to open the case. |
| **External USB SSD** (e.g. Samsung T7, Crucial X9) | No case opening, fast | Can be knocked loose. USB passthrough is slightly more fragile. |
| **External USB HDD** (e.g. WD Elements) | Cheapest per TB | Slower thumbnails and scrolling, noisier, more fragile |

**Size:** 1 TB minimum, **2 TB recommended**. Immich also stores thumbnails and transcoded videos next to your originals, about 10 to 20% extra.

> **Buy two.** Phase 4 needs a backup drive at least as big as this one. A cheap external HDD is fine for the backup.

### A3. Attach it to the VM

**Internal SATA drive:** whole-disk passthrough. In **pve → Shell**:

```bash
ls -l /dev/disk/by-id/ | grep -v part
```

Find the new drive (e.g. `ata-Samsung_SSD_870_EVO_2TB_S6xxxx`), then:

```bash
qm set 100 -scsi1 /dev/disk/by-id/ata-YOUR_DRIVE_ID,backup=0
```

**External USB drive:** plug it into a **rear blue (USB 3) port**, then go to **100 (docker) → Hardware → Add → USB Device**:
- **Use USB Vendor/Device ID** → pick the drive
- ✔ **Use USB3**

Restart the VM (**Reboot**).

> **Why whole-disk / USB passthrough:** the VM gets the real drive directly, with no extra layer in between. The alternative, formatting it in Proxmox and adding a virtual disk on it, adds a layer to manage and makes the drive unreadable if you plug it into another computer.
>
> **Why `backup=0`:** Proxmox VM backups (Phase 4) should cover the small system disk, not hundreds of GB of photos. Photos get their own backup method.
>
> **Why Vendor/Device ID instead of port:** the VM still finds the drive if you move it to a different USB port.

> **Snapshot note:** VM snapshots won't include a passthrough drive. That's expected. Snapshots protect the system, and Phase 4 backups protect the photos.

---

## Part B: Format and mount the drive in the VM (remote OK)

SSH in: `ssh toj@docker`

**1. Find the drive.** It will be the new ~1 to 2 TB disk, usually `sdb`:

```bash
lsblk
```

**2. Partition and format it.** ⚠ Double-check the name. This erases that disk.

```bash
sudo parted /dev/sdb --script mklabel gpt mkpart photos ext4 0% 100%
```

```bash
sudo mkfs.ext4 -L photos /dev/sdb1
```

**3. Mount it permanently:**

```bash
sudo mkdir -p /mnt/photos
```

```bash
sudo blkid /dev/sdb1
```

Copy the `UUID="..."` value, then add it to the file of drives to mount at boot:

```bash
echo "UUID=PASTE-UUID-HERE /mnt/photos ext4 defaults,nofail 0 2" | sudo tee -a /etc/fstab
```

```bash
sudo systemctl daemon-reload && sudo mount -a && df -h /mnt/photos
```

> **Why ext4:** the standard Linux filesystem. It's reliable and fast, and Immich's docs assume it.
> **Why mount by UUID:** `sdb` can change names between boots, but the UUID never changes.
> **Why `nofail`:** if the drive is unplugged, the VM still boots (and SSH still works) instead of hanging.

---

## Part C: Install Immich (remote OK)

**Snapshot first:** 100 (docker) → Snapshots → `before-immich` (RAM unchecked).

**1. Get Immich's official files:**

```bash
mkdir -p ~/immich-app && cd ~/immich-app
```

```bash
wget -O docker-compose.yml https://github.com/immich-app/immich/releases/latest/download/docker-compose.yml
```

```bash
wget -O .env https://github.com/immich-app/immich/releases/latest/download/example.env
```

**2. Edit the settings** with `nano .env`:

| Setting | Set to | Why |
|---|---|---|
| `UPLOAD_LOCATION` | `/mnt/photos/immich` | Photos go on the photo drive |
| `DB_DATA_LOCATION` | `./postgres` (keep the default) | The database stays on the VM's fast SSD. Immich warns against putting it on USB or network drives. |
| `TZ` | `America/Los_Angeles` | So photo dates and times show correctly |
| `DB_PASSWORD` | A long random string, letters and numbers only | Generate one with `openssl rand -hex 24` |

Save with **Ctrl+O**, **Enter**, then exit with **Ctrl+X**.

**3. Make Immich listen only on the VM itself.** Open `nano docker-compose.yml`, find the `immich-server` section, and change:

```yaml
    ports:
      - '2283:2283'
```

to:

```yaml
    ports:
      - '127.0.0.1:2283:2283'
```

> **Why:** remember the Phase 1 gotcha, where Docker bypasses `ufw`. With `2283:2283`, Immich would be open to every device on your home Wi-Fi regardless of the firewall. `127.0.0.1` means only the VM itself can reach it, and Tailscale (next step) is the only way in.

**4. Start it:**

```bash
docker compose up -d
```

```bash
docker compose ps
```

All containers should show **running** or **healthy** after a minute or two (the first start downloads about 2 GB).

---

## Part D: Secure HTTPS access through Tailscale (remote OK)

**1.** In the Tailscale admin console → **DNS** → turn on **HTTPS Certificates**.

**2.** On the VM:

```bash
sudo tailscale serve --bg 2283
```

```bash
tailscale serve status
```

It shows a URL like **`https://docker.your-tailnet.ts.net`**. That's your Immich address from any Tailscale device.

> **Why `tailscale serve`:** you get a real HTTPS certificate (no browser warnings, and the phone app is happy), Immich stays private to your Tailscale devices, and no ports open on the router or the home network. `--bg` keeps it running in the background, including after reboots.
>
> **Alternatives:** opening port 2283 to the LAN (exposed to every Wi-Fi device, and no HTTPS); a reverse proxy like Caddy or Nginx (more to maintain); Cloudflare Tunnel (puts it on the public internet). Any of these can come later if you ever want to share albums publicly.

---

## Part E: First-time setup and the phone

1. Open `https://docker.your-tailnet.ts.net` and create the **admin account**. Use a password manager-quality password.
2. **Administration → Settings**:
   - **Storage Template:** enable it with a readable pattern such as `{{y}}/{{y}}-{{MM}}/{{filename}}`, so files on the drive are organized by date instead of random IDs.
3. **Phone:** install the **Immich** app, server URL `https://docker.your-tailnet.ts.net`, and log in.
   - Turn on **Backup**, choose your albums (Camera/Recents), and allow background backup.
   - The phone's Tailscale must be connected for backups to reach the server.
4. Start with a **small test** (one album) before backing up everything.

> **The first full backup is heavy:** Immich generates thumbnails, runs face detection and builds the AI search index for every photo. Expect high CPU for hours (on a big library, a day or two). It's normal, and the VM's 4 cores are plenty.

**Snapshot again:** `immich-installed`.

---

## Done when

- [ ] The photo drive is mounted at `/mnt/photos` and survives a VM reboot (`df -h /mnt/photos`)
- [ ] `docker compose ps` shows all Immich containers healthy
- [ ] `https://docker.your-tailnet.ts.net` loads from the desktop, laptop and Mac
- [ ] The phone app backs up a test album
- [ ] Files appear under `/mnt/photos/immich/library/...`
- [ ] Immich is **not** reachable at `http://192.168.68.53:2283` from another device (it should fail, which proves the lockdown works)
- [ ] The `immich-installed` snapshot exists

**Next:** Phase 4, backups (Proxmox VM backups, plus a photo copy to a second drive and offsite).

## Updating Immich later

```bash
cd ~/immich-app && docker compose pull && docker compose up -d
```

Read Immich's release notes first, because breaking changes are announced there. Snapshot before updating.

## Photo quality

Immich stores the **original file** and doesn't compress it on upload. It also makes smaller copies for fast viewing: thumbnails, a preview, and (for videos a browser may not play) a 720p version. Those are extra files, so **Download** always gives the original. Checked on 2026-11-29: 4K videos up to 2.3 GB and photos up to 5712 pixels wide were stored at full resolution.

A file that was already shrunk by another app (Messages, Instagram, TikTok) before you saved it stays shrunk.

## Sharing between accounts

| You want to | Do this | Who owns the files |
|---|---|---|
| Let someone see some photos | Shared album | You |
| Let both people add photos | Shared album with the **Editor** role | Each person owns what they add |
| Let someone see nearly everything | Partner sharing | You |
| Give someone their own copy | They download from the shared album and upload to their account | They get a separate copy that uses their quota |

Immich 3.4.2 has **no way to transfer ownership** between accounts (checked in its API). If you delete a shared photo, they lose it too.

## Troubleshooting

- **The phone app says "an error occurred" when uploading:** check Tailscale on the phone first. Found on 2026-11-26: it had been disconnected for 7 days. After reconnecting, 13 files (835 MB) uploaded in about two minutes. Keep the Immich app open with the screen on for big videos, because iOS pauses background uploads.

- **`lsblk` doesn't show the drive:** for USB, check it's added under Hardware and the VM was rebooted. For internal, check `qm config 100` shows `scsi1`.
- **A container keeps restarting:** run `docker compose logs -f immich-server`. Usually it's a typo in `.env` or the photo drive not being mounted.
- **The phone says it can't connect:** the phone's Tailscale is off, or the URL is missing `https://`.
- **`tailscale serve` says HTTPS isn't enabled:** turn on HTTPS Certificates in the admin console's DNS page and retry.
