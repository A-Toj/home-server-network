# Phase 1: Proxmox on the mini PC, with an Ubuntu VM for Docker

**Goal:** the mini PC runs **Proxmox VE**, and inside it an **Ubuntu Server VM** runs Docker. That VM is where Immich, the Claude agent and the web app will live.

```
[Immich] [Claude agent] [Web app]     ← Docker containers (later phases)
[Ubuntu Server 24.04 VM]  [room for more VMs later]
[Proxmox VE]                          ← web UI at https://<ip>:8006
[HP EliteDesk 705 G4 Mini]
```

**Time:** about 2 hours.

> **Warning:** this erases Windows and everything on the mini PC's drive. Back up first.

> **For this mini PC (HP EliteDesk 705 G4 DM):**
> - **Ethernet is required.** Proxmox doesn't do Wi-Fi. Plug it into the Deco (or the router).
> - Proxmox host's ethernet MAC: **`XX:XX:XX:XX:XX:XX`**
> - BIOS key: **F10**. Boot menu: **F9**.
> - One disk (238 GB SSD), shared by Proxmox and the VMs.

---

## What you need

- A USB flash drive, 8 GB or larger (it will be erased)
- The desktop, to make the USB and to use the Proxmox web interface
- A monitor and keyboard on the mini PC (only during install)
- An ethernet cable from the mini PC to the Deco or router

---

## Step 0: Before wiping Windows

- [ ] Back up any files on the mini PC
- [ ] Specs are already recorded in `README.md`

## Step 1: Make the installer USB (on the desktop)

1. Download the latest **Proxmox VE 9.x ISO Installer** from
   https://www.proxmox.com/en/downloads (under Proxmox Virtual Environment → ISO Images).
2. Also download the **Ubuntu Server 24.04 LTS** ISO from https://ubuntu.com/download/server.
   You'll upload it to Proxmox later, so you don't need to make a USB for it.
3. Open **Rufus**, choose the USB drive and the **Proxmox** ISO, then click **Start**.
   When it asks, pick **"Write in DD Image mode"**. Proxmox needs DD mode, not ISO mode.

## Step 2: BIOS settings (F10 at power-on)

Look through the menus (HP usually puts these under *Advanced*) and set:

- [ ] **Virtualization Technology (AMD-V / SVM)** → **Enabled**. Proxmox can't run VMs without it.
- [ ] **IOMMU** → **Enabled**, if the option exists (for passing devices like the USB photo drive to a VM)
- [ ] **After Power Loss / AC Recovery** → **Power On**
- [ ] **Secure Boot** → **Disabled** (simplest for Proxmox)

Save and exit. Tap **F9** and boot from the USB.

## Step 3: Install Proxmox

Choose **"Install Proxmox VE (Graphical)"**.

| Screen | What to choose |
|---|---|
| License (EULA) | I agree |
| Target harddisk | The 238 GB SSD. Leave **Options** at the default **ext4**. ZFS isn't worth it with one disk and 16 GB RAM. |
| Location / time zone | Your country, time zone and keyboard |
| Password + email | A **strong root password** (write it down). The email is for alerts, so use a real one you check. |
| Management network | See below |

**Management network screen:**
- **Interface:** the Realtek ethernet (e.g. `enp1s0`)
- **Hostname (FQDN):** `pve.home.arpa`
- **IP address / gateway / DNS:** the installer fills these in from the Deco. **Keep what it suggests, and write the IP down** (e.g. `192.168.68.50/22`). Proxmox uses a **fixed** IP, so in Step 5 you'll reserve this same address in the Deco app.

Click **Install**. When it reboots, remove the USB. The screen then shows something like:

```
https://192.168.68.50:8006/
```

From here on, everything happens from the **desktop's browser**.

## Step 4: First login and updates

1. On the desktop, open `https://<proxmox-ip>:8006`. The browser warns about the certificate, which is expected for a home server, so click *Advanced → Continue*.
2. Log in: user **`root`**, your password, realm **Linux PAM**. Close the "No valid subscription" popup. It's normal, because the free version is fully functional.
3. **Switch to the free update channel.** Click your node (`pve`) → **Updates → Repositories**:
   - Select each **enterprise** repository (`pve-enterprise`, and `ceph` enterprise if listed) → **Disable**
   - **Add** → choose **No-Subscription** → Add
4. **Updates** → **Refresh**, then **Upgrade**. A console opens, so type `y` when it asks. Reboot when it's done (top right, **Reboot**).

## Step 5: Reserve the IPs in the Deco app

In the Deco app, go to **More → Advanced → Address Reservation** and add:

| Device | MAC | IP |
|---|---|---|
| Proxmox host | `XX:XX:XX:XX:XX:XX` | the IP from Step 3 |
| Ubuntu VM | (from Step 7) | (from Step 7) |

The VM gets its **own** MAC and IP, so come back and add it after Step 7.

## Step 6: Create the Ubuntu VM

**Upload the Ubuntu ISO:** click **local (pve)** → **ISO Images** → **Upload**, and choose the Ubuntu Server ISO.

**Create the VM:** click **Create VM** (top right):

| Tab | Setting |
|---|---|
| General | VM ID `100`, Name `docker`, ✔ **Start at boot** |
| OS | ISO image: the Ubuntu Server ISO |
| System | ✔ **Qemu Agent**. Leave the rest at the defaults. |
| Disks | Storage `local-lvm`, size **100 GB**, ✔ **Discard**, ✔ **SSD emulation** |
| CPU | Cores **4**, Type **host** |
| Memory | **10240** MB (10 GB, which leaves ~6 GB for Proxmox and future VMs) |
| Network | Bridge `vmbr0`, Model **VirtIO** |

Click **Finish**. Select VM 100 → **Start** → **Console**.

## Step 7: Install Ubuntu inside the VM

This is the regular Ubuntu Server installer, running in the console window:

| Screen | What to choose |
|---|---|
| Type of install | Ubuntu Server |
| Network | Picks up an IP from the Deco automatically. **Write it down.** |
| Storage | Use an entire disk (the 100 GB virtual disk), LVM ✔, encryption ✘ |
| Storage summary | Edit `ubuntu-lv` → set the size to the **max** |
| Profile | Server name **`docker`**, your username and password |
| SSH | ✔ **Install OpenSSH server** |
| Featured snaps | **Nothing** (skip the Docker snap) |

When it finishes, **Reboot**. If it gets stuck on "remove installation medium," go to VM 100 → **Hardware** → CD/DVD → **Do not use any media**, then **Reset** the VM.

**Reserve the VM's IP:** VM 100 → **Hardware → Network Device** shows its MAC. Add that MAC and IP to the Deco's Address Reservation (Step 5).

## Step 8: Set up the VM over SSH

From PowerShell on the **desktop**:

```powershell
ssh yourusername@<vm-ip>
```

Then, inside the VM:

```bash
sudo apt update && sudo apt full-upgrade -y
```

```bash
sudo apt install -y qemu-guest-agent && sudo systemctl enable --now qemu-guest-agent
```

```bash
sudo timedatectl set-timezone America/Los_Angeles
```

**SSH keys, so you don't need a password** (run these on the desktop):

```powershell
ssh-keygen -t ed25519
```

```powershell
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh yourusername@<vm-ip> "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```

**Docker** (back in the VM):

```bash
curl -fsSL https://get.docker.com | sudo sh
```

```bash
sudo usermod -aG docker $USER
```

Log out, SSH back in, and test:

```bash
docker run --rm hello-world
```

**Firewall:**

```bash
sudo ufw allow OpenSSH && sudo ufw enable
```

## Step 9: Take your first snapshot

In Proxmox, go to VM 100 → **Snapshots** → **Take Snapshot**, name it `clean-docker`, and click Take.

This is the homelab safety net. Before any risky change, take a snapshot. If something breaks, select it → **Rollback**.

---

## Done when

- [ ] `https://<proxmox-ip>:8006` opens from the desktop and shows no updates pending
- [ ] Both IPs (host and VM) are reserved in the Deco app
- [ ] VM 100 starts by itself when the mini PC reboots (test it: reboot the host)
- [ ] `ssh yourusername@<vm-ip>` works with no password
- [ ] `docker run --rm hello-world` works in the VM
- [ ] The `clean-docker` snapshot exists

**Next:** Phase 2, installing Tailscale (inside the VM, and on the desktop, laptop and phone).

## Notes for later phases

- **Photo drive (Phase 3):** an external USB drive gets passed through to the VM: VM 100 → Hardware → Add → **USB Device** → *Use USB Port*. An internal 2.5" drive gets added as a passthrough disk instead. Phase 3 covers both.
- **Disk budget:** Proxmox ~10 GB, Docker VM 100 GB, leaving ~100 GB free on `local-lvm` for snapshots and future VMs.
- **Backups:** Proxmox can back up whole VMs on a schedule (Datacenter → Backup). Set this up once the backup drive arrives.

## Troubleshooting

- **"KVM virtualisation configured, but not available"** when starting the VM: AMD-V/SVM is off in the BIOS (Step 2).
- **The USB doesn't boot:** remake it in Rufus in **DD mode**.
- **The web UI won't load:** check the IP on the mini PC's screen, use **https** and port **8006**, and make sure the desktop is on the same network.
- **The Proxmox IP changed after you moved the mini PC to the Deco:** Proxmox keeps a fixed IP, so if the network changed it needs updating. Edit `/etc/network/interfaces` and `/etc/hosts` on the host (ask Claude), or reinstall since it's fresh.
