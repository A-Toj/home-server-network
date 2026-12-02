# Phase 4: Backups

**Goal:** if any single thing dies (the SanDisk, the mini PC's SSD, a bad update, or the whole house), no photos are lost and the server can be rebuilt.

**Time:** about 2 hours. Part A needs you **at home**. The rest can be done remotely.

## The 3-2-1 rule

**3** copies of your data, on **2** different devices, **1** of them offsite.

| Copy | Where | Protects against |
|---|---|---|
| 1. Original | SanDisk (`/mnt/photos`) | Nothing, since it's the live copy |
| 2. Local backup | **Backup drive** plugged into the mini PC | SanDisk failure, accidental deletion, a bad Immich update |
| 3. Offsite | **Backblaze B2** cloud storage (optional, about $3/month for 500 GB) | Fire, theft, power surge killing both drives |

Plus **VM backups** of the Docker VM's system disk (Ubuntu, Docker, Immich config and database), so the whole server can be restored in minutes.

```
                Mini PC (Proxmox host)
 ┌─────────────────────────────────────────────────┐
 │  VM 100 "docker"                                │
 │   /mnt/photos (SanDisk) ──restic nightly──┐     │
 │                                           ▼     │
 │   /mnt/backup  ◄────── virtiofs share ─── /mnt/backup-drive (Backup drive)
 │                                           ▲     │
 │  Proxmox: VM 100 system disk ──vzdump nightly──┘│
 └─────────────────────────────────────────────────┘
                     │ restic (optional)
                     ▼
               Backblaze B2 (offsite)
```

---

## What you need

- A **backup drive at least as big as the SanDisk** (500 GB or more). **1 TB or more is recommended**, since it also holds VM backups and the photo library will grow.
  - A cheap external **USB hard drive** is fine here (e.g. WD Elements / Seagate Expansion 1 to 2 TB). Backups don't need to be fast.
- (Optional) a **Backblaze B2** account for the offsite copy.

---

## Part A: Attach the backup drive to the Proxmox host (at home)

Plug it into another **rear USB 3 port**.

> **Important:** this drive goes to the **Proxmox host**, **not** passed through to the VM like the SanDisk. That way, Proxmox can write VM backups to it, and the backups survive even if the VM is broken.

In **pve → Shell**, find it:

```bash
lsblk
```

It will be the new disk of the right size (e.g. `sdb`). Then format it. ⚠ Double-check the name first:

```bash
wipefs -a /dev/sdX
```

```bash
parted /dev/sdX --script mklabel gpt mkpart backup ext4 0% 100%
```

```bash
mkfs.ext4 -L backup /dev/sdX1
```

Mount it permanently:

```bash
mkdir -p /mnt/backup-drive
```

```bash
blkid /dev/sdX1
```

```bash
echo "UUID=PASTE-UUID-HERE /mnt/backup-drive ext4 defaults,nofail 0 2" >> /etc/fstab
```

```bash
systemctl daemon-reload && mount -a && df -h /mnt/backup-drive
```

```bash
mkdir -p /mnt/backup-drive/photos
```

> These are the same commands as Phase 3, without `sudo`, because the Proxmox Shell is already root.

---

## Part B: Nightly VM backups (Proxmox)

**1. Add the drive as Proxmox storage:** **Datacenter → Storage → Add → Directory**

| Field | Value |
|---|---|
| ID | `backup-drive` |
| Directory | `/mnt/backup-drive/proxmox` |
| Content | **Backup** (VZDump backup file) only |
| ✔ | **Is Mountpoint**: set it to `/mnt/backup-drive` (under the Advanced checkbox) |

> **Why "Is Mountpoint":** if the drive is unplugged, Proxmox refuses to write backups instead of silently filling up the mini PC's own SSD.

**2. Schedule the backups:** **Datacenter → Backup → Add**

| Field | Value | Why |
|---|---|---|
| Storage | `backup-drive` | |
| Schedule | `01:00` (daily) | Runs while you're asleep |
| Selection | VM **100** | |
| Mode | **Snapshot** | The VM keeps running. The guest agent freezes the disk briefly for a clean copy. |
| Compression | **ZSTD** | Fast, with good compression |
| Retention tab | Keep Daily **7**, Weekly **4**, Monthly **3** | About 3 months of history without filling the drive |

**3. Test it now:** select the job → **Run now**. Watch the task log for **TASK OK**.

> **What's in a VM backup:** the 100 GB system disk (Ubuntu, Docker, Immich config, Immich database). **Not** the SanDisk. Proxmox skips USB-passthrough drives automatically. Photos are handled in Part D.
>
> **Snapshots vs. backups:** snapshots live on the **same** SSD as the VM, so they're for quick undo and are useless if that SSD dies. Backups are on a **different** drive.

---

## Part C: Share the backup drive with the VM (virtiofs)

The VM needs somewhere to write photo backups. **virtiofs** lets the VM use a folder on the host directly, without any network share.

**1. Create the mapping:** **Datacenter → Directory Mappings → Add**
- Name: `backup-photos`
- Path: `/mnt/backup-drive/photos`
- Node: `pve`

**2. Give it to the VM:** **100 (docker) → Hardware → Add → Virtiofs**
- Directory ID: `backup-photos`

Then **shut down** the VM and **start** it again (a reboot from inside isn't enough for new hardware).

**3. Mount it inside the VM** (`ssh toj@docker`):

```bash
sudo mkdir -p /mnt/backup
```

```bash
echo "backup-photos /mnt/backup virtiofs defaults,nofail 0 0" | sudo tee -a /etc/fstab
```

```bash
sudo systemctl daemon-reload && sudo mount -a && df -h /mnt/backup
```

> **Why virtiofs over the alternatives:** an NFS or SMB share needs a file-sharing service running on the host, and that's another thing to secure. Passing the backup drive to the VM like the SanDisk would stop Proxmox from writing VM backups to it.

---

## Part D: Nightly photo backups with restic (in the VM)

**restic** makes encrypted, deduplicated, versioned backups. Only changed files are copied each night, and you can restore any file from any night it kept.

**1. Install it and make a backup password:**

```bash
sudo apt install -y restic
```

```bash
openssl rand -hex 32 | sudo tee /root/.restic-pass > /dev/null && sudo chmod 600 /root/.restic-pass
```

> ⚠ **Save a copy of this password in your password manager** (`sudo cat /root/.restic-pass`, then copy it straight into the password manager, not into chats or notes). **Without it, the backups cannot be decrypted.** If the VM dies, this file dies with it.

**2. Create the backup repository:**

```bash
sudo restic -r /mnt/backup/restic --password-file /root/.restic-pass init
```

**3. Run the first backup by hand:**

```bash
sudo restic -r /mnt/backup/restic --password-file /root/.restic-pass backup /mnt/photos/immich --exclude /mnt/photos/immich/thumbs --exclude /mnt/photos/immich/encoded-video
```

> **Why exclude `thumbs` and `encoded-video`:** Immich can regenerate both from the originals, so backing them up would only waste space. What matters is `library/`, `upload/`, `profile/` and **`backups/`** (Immich's nightly database dumps, which hold albums, faces and favorites).

**4. Automate it nightly.** Create the script:

```bash
sudo nano /usr/local/bin/backup-photos.sh
```

Paste this:

```bash
#!/bin/bash
set -euo pipefail
REPO=/mnt/backup/restic
PASS=/root/.restic-pass

# Don't run if either drive is missing
mountpoint -q /mnt/photos
mountpoint -q /mnt/backup

restic -r "$REPO" --password-file "$PASS" backup /mnt/photos/immich \
  --exclude /mnt/photos/immich/thumbs \
  --exclude /mnt/photos/immich/encoded-video

restic -r "$REPO" --password-file "$PASS" forget --prune \
  --keep-daily 7 --keep-weekly 4 --keep-monthly 12
```

```bash
sudo chmod +x /usr/local/bin/backup-photos.sh
```

Then the schedule (a systemd timer, the modern version of cron):

```bash
sudo tee /etc/systemd/system/backup-photos.service > /dev/null <<'EOF'
[Unit]
Description=Back up Immich photos with restic

[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup-photos.sh
EOF
```

```bash
sudo tee /etc/systemd/system/backup-photos.timer > /dev/null <<'EOF'
[Unit]
Description=Nightly photo backup

[Timer]
OnCalendar=*-*-* 03:30
Persistent=true

[Install]
WantedBy=timers.target
EOF
```

```bash
sudo systemctl daemon-reload && sudo systemctl enable --now backup-photos.timer
```

```bash
systemctl list-timers backup-photos.timer
```

> **Why 03:30:** Immich dumps its database at 02:00 by default, so the 03:30 photo backup includes a fresh copy. The VM backup runs at 01:00, so the two jobs don't overlap.
> **Why `Persistent=true`:** if the server was off at 03:30, the backup runs as soon as it's back on.
> **Why `mountpoint -q` checks:** if a drive is unplugged, the script stops instead of backing up an empty folder or writing to the wrong disk.

---

## Part E: Offsite copy to Backblaze B2 (optional, recommended)

Without this, a fire, theft or power surge could take out both drives at once.

1. Create a **Backblaze** account → **B2 Cloud Storage** → create a **private bucket** (e.g. `toj-immich-backup`).
2. Create an **Application Key** limited to that bucket. Copy the **keyID** and **applicationKey** straight into a file (next step), not into chat.
3. Store the keys on the VM:

```bash
sudo nano /root/.b2-env
```

```
export B2_ACCOUNT_ID=your-key-id
export B2_ACCOUNT_KEY=your-application-key
```

```bash
sudo chmod 600 /root/.b2-env
```

4. Initialize the offsite repository (same restic password):

```bash
sudo bash -c 'source /root/.b2-env && restic -r b2:toj-immich-backup:immich --password-file /root/.restic-pass init'
```

5. Add these lines to the end of `/usr/local/bin/backup-photos.sh`:

```bash
source /root/.b2-env
restic -r b2:toj-immich-backup:immich --password-file "$PASS" backup /mnt/photos/immich \
  --exclude /mnt/photos/immich/thumbs \
  --exclude /mnt/photos/immich/encoded-video
restic -r b2:toj-immich-backup:immich --password-file "$PASS" forget --prune \
  --keep-daily 7 --keep-weekly 4 --keep-monthly 12
```

> **Cost:** about $6 per TB per month, so roughly **$3/month** for a full 500 GB. The first upload takes a while (hours to a day, depending on your upload speed).
> **Alternatives:** an external drive kept at a friend's or family member's house and swapped monthly (free, but manual), or other S3-compatible storage. restic supports most of them.

---

## Part F: Restore test (the most skipped and most important step)

A backup you've never restored from is a guess.

**1. Photo restore test:**

```bash
sudo restic -r /mnt/backup/restic --password-file /root/.restic-pass snapshots
```

```bash
sudo restic -r /mnt/backup/restic --password-file /root/.restic-pass restore latest --target /tmp/restore-test --include /mnt/photos/immich/library
```

```bash
sudo find /tmp/restore-test -type f | head
```

You should see your photos. Clean up with `sudo rm -rf /tmp/restore-test`.

**2. VM restore test:** **backup-drive (pve) → Backups** → pick the latest → **Restore** → give it a **new VM ID** (e.g. `900`), and **uncheck "Start after restore"**. Check that it appears, then **delete VM 900** (so two copies of the server never run at once).

---

## Done when

- [ ] The backup drive is mounted on the host at `/mnt/backup-drive`
- [ ] The nightly Proxmox backup job ran once by hand with **TASK OK**
- [ ] The VM sees `/mnt/backup` through virtiofs
- [ ] The first restic backup finished, and the `backup-photos.timer` is listed
- [ ] The restic password is saved in your password manager
- [ ] (Optional) The B2 offsite backup finished once
- [ ] The photo restore test shows your files
- [ ] The VM restore test worked (and test VM 900 was deleted)

**Next:** Phase 5, the Claude agent.

## Checking on backups later

| Check | Command / place |
|---|---|
| Last photo backup ran OK | `systemctl status backup-photos.service` |
| List photo backup versions | `sudo restic -r /mnt/backup/restic --password-file /root/.restic-pass snapshots` |
| Space left on the backup drive | `df -h /mnt/backup` |
| VM backups | Proxmox → **backup-drive (pve) → Backups** |
| Backup job history | Proxmox → **Datacenter → Backup**, and the Tasks log |
