# Phase 2: Tailscale remote access

**Goal:** the laptop and phone reach the server from anywhere as if they were at home, with no ports opened on the router. The Proxmox web UI is reachable remotely too.

**Time:** about 50 minutes.

```
              Tailscale private network (encrypted, works from anywhere)
   ┌──────────────┬──────────────┬──────────────┬──────────────┬──────────────┐
[docker VM]   [pve host]     [Desktop]      [Laptop]       [MacBook]      [Phone]
 ssh toj@docker  https://pve:8006
```

---

## 1. Snapshot first (1 min)

Proxmox → **100 (docker) → Snapshots → Take Snapshot**
- Name: `before-tailscale`
- Include RAM: unchecked

## 2. Create a Tailscale account (2 min)

Go to https://tailscale.com and sign up with Google, Microsoft or GitHub. It's free for personal use (up to 100 devices).

## 3. Install it on the Ubuntu VM (5 min)

SSH in from the desktop: `ssh toj@192.168.68.53`

```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

```bash
sudo tailscale up
```

Open the login link it prints, then approve the device. Check it with:

```bash
tailscale status
```

## 4. Install it on the Proxmox host (5 min)

In the Proxmox web UI: click **pve → Shell** (you're already root there, so there's no `sudo`).

```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

```bash
tailscale up --accept-dns=false
```

Open the login link and approve it.

> **Why `--accept-dns=false`:** Proxmox manages its own DNS settings (`/etc/resolv.conf`, set in the UI under *pve → System → DNS*). Letting Tailscale rewrite that file on the host can break name resolution for Proxmox updates. The host still gets a Tailscale name and is reachable. It just doesn't use Tailscale's DNS itself.

> **Why on the host and not just the VM:** it lets you open the Proxmox web UI from anywhere, to start or stop the VM, roll back a snapshot, or check storage, even if the VM itself is broken. No snapshot is possible for the host, but the install only adds one package and one service.

## 5. Install it on the desktop, laptop and phone (10 min)

- **Windows (desktop + laptop):** download it from https://tailscale.com/download and sign in with the **same account**
- **MacBook:** Mac App Store (easiest) or tailscale.com/download → macOS. Log in from the menu bar icon, and allow the VPN configuration / system extension in System Settings → Privacy & Security.
- **Phone:** the Tailscale app from the app store, same account

## 6. Admin console settings (3 min)

At https://login.tailscale.com/admin/machines:

- **docker** → `…` → **Disable key expiry**
- **pve** → `…` → **Disable key expiry**
  - Otherwise servers drop off the network every 180 days until someone logs in again.
- Under **DNS**, make sure **MagicDNS** is on. Then names work instead of IPs:
  - `ssh toj@docker`
  - `https://pve:8006`

## 7. Add the laptop's SSH key (5 min, at home)

On the **laptop**, in a normal (not admin) PowerShell:

```powershell
ssh-keygen -t ed25519
```

```powershell
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh toj@docker "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```

Test it: `ssh toj@docker` should log in with no password.

On the **MacBook**, in Terminal (`ssh-copy-id` comes with macOS):

```bash
ssh-keygen -t ed25519
```

```bash
ssh-copy-id toj@docker
```

## 8. Turn off SSH password logins (5 min)

**Only after** the desktop, laptop and MacBook all log in without a password. On the VM:

```bash
echo "PasswordAuthentication no" | sudo tee /etc/ssh/sshd_config.d/01-keys-only.conf
```

```bash
sudo systemctl restart ssh && sudo sshd -T | grep -i passwordauthentication
```

It must print **`passwordauthentication no`**.

> **Why `01-` and not `99-`:** SSH reads the files in `sshd_config.d/` in alphabetical order and **the first value it finds wins**. Ubuntu ships `50-cloud-init.conf` with `PasswordAuthentication yes`, so the file has to sort **before** it. (An earlier version of this guide used `99-`, which was silently overridden. Fixed 2026-10-28.)

**Keep your current SSH window open** and test from a **new** window. If the new login fails, use the open window to undo it:

```bash
sudo rm /etc/ssh/sshd_config.d/01-keys-only.conf && sudo systemctl restart ssh
```

> If you're ever fully locked out, the Proxmox **Console** for VM 100 still works with your password, because this setting only affects SSH.

## 9. Test from outside your home (5 min)

Put the laptop on your **phone's hotspot** (off your home Wi-Fi), then check that:

- [ ] `ssh toj@docker` connects
- [ ] `https://pve:8006` opens the Proxmox login (click through the certificate warning as usual)
- [ ] The phone, also off Wi-Fi, shows both machines as connected in the Tailscale app

## 10. Snapshot again (1 min)

Take a snapshot of VM 100 named `tailscale-done`.

---

## 11. Share one machine with a friend (added 2026-11-28)

A friend on another network can open Immich **without your login and without joining your tailnet**. They make their own Tailscale account, and you share only `docker` with it.

| Option | Verdict |
|---|---|
| **Tailscale machine sharing** (chosen) | They see one machine, keep their own account, and you can stop sharing at any time. Included on every plan. |
| Sign their device in with your account | Tailscale then treats that device as you, so it gets everything your own devices can reach. Don't do this. |
| Invite them as a user of your tailnet | They become a member, so the member rule below would let them reach everything. |
| Cloudflare Tunnel or port forwarding | Puts Immich on the public internet. |

**1. Limit what shared users can reach, before sharing.** Tailscale admin console → **Access controls** → **JSON editor**. Replace the single allow-all line inside `"grants"` with these two lines, and leave the rest of the file alone:

```json
{"src": ["autogroup:member"], "dst": ["*"], "ip": ["*"]},
{"src": ["autogroup:shared"], "dst": ["100.x.y.z"], "ip": ["tcp:443"]},
```

> **Why replace and not add:** rules only ever allow things. While an allow-all rule is still there, a narrower rule next to it limits nothing.
> **Why port 443 only:** 443 is Immich. SSH (22), the Photo Assistant (8443) and ntfy (8444) stay closed to shared users.
> **Why 100.x.y.z:** that's the Tailscale address of `docker`.

Save, then check that Immich and `https://pve:8006` still open on your own devices. To undo it, put `{"src": ["*"], "dst": ["*"], "ip": ["*"]},` back.

**2. Make their Immich login.** Immich → **Administration → Users → Create user**. Require a password change at first login, set a storage quota, and leave admin off.

**3. Share.** Admin console → **Machines** → `docker` → **Share** → **Copy invite link**, with **Reusable link** off. Send it only to them. An unused link expires after 30 days.

**4. On their computer:** install Tailscale, sign in with **their own** account, open the invite link in the same account, then go to the full address `https://docker.your-tailnet.ts.net`. The short name `docker` doesn't work for shared users. They don't install Immich: it's a website (or the phone app with that same address).

> The website and the app must be signed in to the same account. Accepting the invite on the website shows `docker` as **Shared in**, but nothing connects until the Tailscale **app** on that computer is signed in too.

**5. Test from their computer:** `https://docker.your-tailnet.ts.net` should open, and ports `:8443` and `:8444` should not.

**Photo Assistant:** keep friends off it. It runs on a personal Claude subscription, which can't be used to serve other people.

> **Status 2026-11-30:** the rules are saved and checked on Toj's devices. The invite was accepted, and `docker` sees one device from another account. Still to do: create the friend's Immich login and run the step 5 test.

---

## Done when

- [ ] All 6 devices show up in the Tailscale admin console
- [ ] Key expiry is disabled on `docker` and `pve`
- [ ] `ssh toj@docker` and `https://pve:8006` work from the hotspot
- [ ] SSH password login is off, and the desktop, laptop and MacBook keys all work
- [ ] The `tailscale-done` snapshot exists

**Next:** Phase 3, the photo drive and Immich.

## Troubleshooting

- **`ssh toj@docker` says "could not resolve hostname":** MagicDNS is off, or Tailscale isn't running on that device. Use the Tailscale IP from `tailscale status` (100.x.x.x) in the meantime.
- **It works at home but not on the hotspot:** check that the Tailscale app on the laptop says **Connected**, not just installed.
- **The Proxmox host lost internet after installing Tailscale:** `--accept-dns=false` was missed. Run `tailscale up --accept-dns=false --reset` in the pve Shell.

- **A phone or laptop suddenly can't reach anything:** check that its Tailscale app says **Connected** first. On 2026-11-26 the Immich app showed only "an error occurred" because the phone had been off Tailscale for 7 days.
- **A shared user can't open Immich:** the Tailscale app on their computer isn't signed in to the account that accepted the invite, or they used the short name instead of the full address.
