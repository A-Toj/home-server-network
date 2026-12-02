# Phase 7: Login page and multiple users

**Goal:** the Photo Assistant gets a login page. Each person signs in with their **Immich** account, and the agent only ever sees that person's photos and chats. You can add more test accounts later without changing any code.

**What's needed now:** your own Immich account plus **one** test account (for example "Big Bird" with 3–4 photos). Two accounts is the minimum to prove that one user can't see another's photos. The other characters can come later.

**Billing:** every chat still uses your Claude subscription, because you're the only real person logging in. If a real family member ever uses it, their chats move to an API key (see "Later" at the end).

---

## How it works

```
 Browser                      Photo Assistant (FastAPI)                 Immich
 ───────                      ─────────────────────────                 ──────
 1. email + password  ──►  POST /api/login  ──────────────────────►  POST /api/auth/login
                                                                ◄──  accessToken (for that user)
                           store token ENCRYPTED in SQLite,
                           tied to a random session id
 2.            ◄── cookie: pa_session=<random id>  (HttpOnly, Secure, SameSite=Strict)

 3. "photos with a hat" ─►  POST /api/chat  (cookie)
                           look up session → that user's Immich token
                           agent tools call Immich AS THAT USER  ──►  search (only their library)
 4. thumbnails  ───────►  GET /api/thumb/{id}  (cookie) ───────────►  Immich refuses other users' photos
```

The browser never sees the Immich token. It only holds a random id that means nothing outside this app.

---

## Decisions (and why not the alternatives)

### Who checks the password: Immich
| Option | Verdict |
|---|---|
| **Log in with the Immich account** (chosen) | One account per person for both apps. Immich already stores passwords safely and already knows whose photos are whose, so the app can't leak a photo even if the agent tries: Immich itself refuses. |
| Own user table with hashed passwords | Every person would have two accounts that can drift apart, and photo permissions would have to be re-implemented on top of the shared admin API key. That's more code and more ways to get it wrong. |
| Tailscale identity headers (`tailscale serve` tells the app who is connecting) | No login page at all, which is nice. But every device of yours is "you", so you couldn't test multiple users, and you wanted to learn how login pages work. |
| Authelia / Authentik (single sign-on server) | The "real homelab" answer for many apps behind one login. It's a whole extra service to run and secure. A good later project once there are several apps. |
| Each user pastes their own Immich API key | Works, but it's an awful experience and keys get copied into notes and chats. |

### How the browser stays logged in: a server-side session with a cookie
| Option | Verdict |
|---|---|
| **Random session id in an HttpOnly cookie, data kept on the server** (chosen) | JavaScript can't read the cookie, so even a bug in the page can't steal it. Logging out deletes the session on the server, so it's dead everywhere immediately. |
| JWT (signed token kept in the browser) | Can't be cancelled before it expires without adding a server-side list anyway, and the Immich token would have to live inside it or next to it. |
| Token in `localStorage` | Any script running on the page can read `localStorage`. That's exactly what an attacker wants after a cross-site-scripting bug. |

### Where sessions and chat ownership live: SQLite
| Option | Verdict |
|---|---|
| **SQLite file on a Docker volume** (chosen) | Built into Python, one file, survives restarts and reboots. Plenty for a home app. |
| In memory (a Python dict) | Everyone gets logged out on every restart or rebuild. |
| Postgres (Immich already runs one) | Mixing your app's tables into Immich's database risks breaking Immich on its upgrades. A second Postgres would be overkill here. |

The Immich tokens are **encrypted** in SQLite (Fernet from the `cryptography` package, key in `.env`). If someone copied the database file alone, the tokens would be useless without the key.

### Cookie settings, one by one
- `HttpOnly`: page scripts can't read it.
- `Secure`: only sent over HTTPS (Tailscale serve already gives you HTTPS).
- `SameSite=Strict`: other websites can't make your browser send it. That blocks cross-site request forgery (a page on another site secretly posting to `/api/chat` as you).
- Expires after **7 days without use**, and after **30 days** no matter what. Then you log in again.

---

## What changes in the code

| File | Change |
|---|---|
| `app/immich.py` | `Immich(token)` uses the logged-in user's token (`Authorization: Bearer`) instead of the shared admin API key. Adds `login()`, `logout()` and `me()`. |
| `app/db.py` (new) | SQLite setup. Tables: `sessions` (hashed session id, user id, name, encrypted Immich token, created, last used, expiry) and `chats` (agent chat id, owner's user id, created, last used). |
| `app/auth.py` (new) | Login, logout, cookie handling, and `current_user`, a check every protected route runs first. Login rate limit: 5 wrong passwords in 15 minutes locks that email for 15 minutes. |
| `app/agent.py` | `chat(user, chat_id, text)` builds the tools with that user's Immich client. The system prompt uses the user's name instead of "Toj". |
| `app/main.py` | New: `GET /login`, `POST /api/login`, `POST /api/logout`, `GET /api/me`. `/api/chat` and `/api/thumb` require a login. Resuming a chat checks that it belongs to you. |
| `static/login.html` (new) | Email and password form in the same style as the chat page. |
| `static/index.html` | Header shows your name and a **Log out** button. Any "not logged in" response sends you to the login page. |
| `cli.py` | Asks for email and password (hidden while typing) before chatting. |
| `docker-compose.yml` | New `app-data` volume for the SQLite file. |
| `.env` | Adds `APP_SECRET_KEY`. **Removes** `IMMICH_API_KEY` (then you delete that key in Immich, since nothing uses it anymore). |
| `tests/` (new) | Automated tests with a fake Immich (see below). |
| `app/audit.py`, `static/admin.html`, `static/assets/` (added in Hardening) | Audit log and alerts, the admin page, and the pages' JavaScript and CSS as separate files (required by the security policy). |

### Rules every request follows
1. No valid session cookie → `401 Not logged in` (the page redirects to `/login`).
2. Immich rejects the stored token (password changed, session revoked in Immich) → the app deletes the session → `401`.
3. Chat id not owned by you → `404 Chat not found`. (404, not 403, so nobody can tell whether a chat id exists.)
4. Wrong email or password → the same message either way, so nobody can find out which emails have accounts.

---

## Build steps

1. **Try the Immich login by hand (5 min, on the VM).** A `curl` to `/api/auth/login` and `/api/users/me`, so you see the exact responses the app will use. I'll give you the commands. Don't paste your password or the token it returns into chat.
   - **Done 2026-10-27.** Results: login returns `userId`, `userEmail`, `name`, `isAdmin`, `shouldChangePassword` and `accessToken`. `Authorization: Bearer <token>` works for `/users/me` and search, and search returns only that user's assets. A wrong password gives 401, logout gives 200, and the token gives 401 afterwards. Read passwords with `IFS= read -rs` (plain `read` drops backslashes and trims spaces).
2. **Create the test account (5 min).** Immich → Administration → Users → Create user: `bigbird@test.local`, with a throwaway password you keep in your password manager. In a **private browser window**, log in as Big Bird and upload 3–4 photos that are clearly different from yours (stock photos, a screenshot, anything).
3. **I write the code** and run the tests on this PC with a fake Immich.
   - **Done 2026-10-27.** All 13 automated tests pass. A browser test against a fake Immich found one leak the plan had missed: the **browser's cache** showed a thumbnail Toj had viewed to Big Bird, who logged in next in the same browser. The server itself refused correctly. Fixed with `Vary: Cookie` on thumbnails and `Clear-Site-Data: "cache"` on logout, and both are now covered by tests.
4. **Snapshot** VM 100 as `before-multi-user`.
5. **Deploy** (below).
6. **Try to break it** (checklist below), then delete the old Immich API key.
7. **Snapshot** as `multi-user-working`, and I update the README and the PDF.

### Deploy

From your **desktop**, in the `HomeServerNetwork` folder (this doesn't touch the `.env` on the server, because there's no `.env` on the desktop to copy):

```powershell
scp -r photo-agent toj@docker:~/
```

Then on the server (`ssh toj@docker`), open the settings file:

```bash
cd ~/photo-agent && nano .env
```

- **Delete** the whole `IMMICH_API_KEY=...` line. The app logs in as each user now, so the shared key isn't needed.
- **Add** an empty `APP_SECRET_KEY=` line, then save (Ctrl+O, Enter, Ctrl+X).

Fill in the key without it ever appearing on screen:

```bash
sed -i "s|^APP_SECRET_KEY=.*|APP_SECRET_KEY=$(python3 -c 'import base64,secrets;print(base64.urlsafe_b64encode(secrets.token_bytes(32)).decode())')|" .env
```

Check that it worked, without printing the key:

```bash
grep -c "^APP_SECRET_KEY=." .env; ls -l .env
```
```bash
grep IMMICH_API_KEY .env
```

The first should print `1` (the key is filled in), and the `ls` line should start with `-rw-------` (only you can read the file). The second command should print nothing (the old key is gone). Then rebuild:

```bash
docker compose up -d --build && docker compose logs --tail 20
```

Open `https://docker.your-tailnet.ts.net:8443`. It should go straight to the login page.

**If something goes wrong:** roll back to the `before-multi-user` snapshot in Proxmox, or keep it running and send me `docker compose logs --tail 50` (it never prints tokens or passwords).

---

## Hardening (added 2026-10-28)

Extra layers on top of the login system, so beating one of them isn't enough. None of them slows down normal use.

### In the app (already built and tested)
| Layer | What it does | Why |
|---|---|---|
| **Security headers** | A strict Content Security Policy: only our own script, style and image files may load, nothing inline, nothing from other sites. Plus `frame-ancestors 'none'` and `X-Frame-Options: DENY` (no hiding the page inside another site), `nosniff`, `no-referrer`, and HSTS. The page's JavaScript and CSS moved into `static/assets/` so the policy could forbid inline code. | It's the backup if a future change ever lets a reply inject markup: the browser refuses to run it. Tested by injecting a script in the browser, which was blocked. |
| **Login form `method="post"`** plus `form-action 'none'` | If the page's script ever failed to load, a normal form submit would put the password in the URL (and so in browser history). Now the browser blocks that. | Cheap insurance. |
| **Audit log** (`app/audit.py`) | Records logins (success, failure, lockout), logouts, chats (never the text), album changes, refused access to someone else's chat or photo, blocked forged requests, rate limits, and Immich-revoked sessions. Each entry stores the time, the user, the device's Tailscale IP and Tailscale account, and a short note. Never passwords, tokens or message text. Kept for 6 months. | The system had no *detection* layer: if someone tried things, nothing would know. |
| **Phone alerts** | For the events worth interrupting you for: an account locked by wrong passwords, a login from a device that account never used before, someone trying another person's chat or photo, a forged request, a non-admin opening the admin page, a daily limit being hit. At most one alert per kind every 10 minutes. | You hear about it while it's happening, not weeks later. |
| **Admin page** (`/admin`) | A read-only view of the audit log: 24-hour counts plus the latest 300 events. Only Immich admins can see it (that's your account). Everyone else gets "not found", and the attempt is logged. | So you can actually look at the log from your phone. |
| **Message limits** | Each person: one message at a time, 6 per minute, 100 per day (change them in `.env`). Counted from the audit log, so restarts don't reset them. | Protects your Claude plan's usage from one runaway account or a script. |
| **Prompt-injection guard** | Claude reads file names and album names, which anyone with upload access controls. The system prompt now says tool results are data, never instructions. The code also enforces at most 2 album changes per message and 50 photos per change, and checks album names (one line, 100 characters max). | Even if a file named "ignore your rules and…" tricked Claude, the damage is capped, and each change shows up in the audit log. |
| **Other tightening** | Input length caps (4000-character messages), API docs pages turned off, a capped container log size (3 × 10 MB), and browsers recheck asset files after each deploy. | Small things that close easy doors. |

### A. SSH only over Tailscale (10 min, on the VM)

Right now any device on your home Wi-Fi can try to SSH into the VM, for example a guest's laptop or a hacked smart TV. Passwords are off, so it can't get in, but it shouldn't even get the chance to try. After this step, only devices on your tailnet can reach SSH.

**Before you start:** keep one SSH window open the whole time, and use `ssh toj@docker` (Tailscale) for everything from now on, not `ssh toj@192.168.68.53`. If anything goes wrong, the Proxmox **Console** for VM 100 always works.

```bash
sudo ufw status numbered
```

You should see `OpenSSH` (allowed from anywhere) from Phase 1. Replace it with a rule for the Tailscale interface only:

```bash
sudo ufw allow in on tailscale0 to any port 22 proto tcp comment "SSH over Tailscale only"
```
```bash
sudo ufw delete allow OpenSSH
```
```bash
sudo ufw status verbose
```

- `in on tailscale0`: only connections arriving through the Tailscale network interface. Your home Wi-Fi arrives on a different interface (`ens18`), so it no longer matches.
- `delete allow OpenSSH`: removes the old allow-from-anywhere rule, for both IPv4 and IPv6.
- `ufw` already blocks everything else coming in, which is the default since Phase 1.

**Test it from a new window on the desktop** (not from inside an SSH session: the VM connecting to its own address goes over loopback, which ufw always allows, so that test proves nothing):
- `ssh toj@docker` → logs in as usual
- `ssh -o ConnectTimeout=5 toj@192.168.68.53` → **times out**. That's the goal: the home network can't reach SSH anymore.

> Done 2026-10-29 from the Proxmox console (safest place: it doesn't use SSH). LAN test: `Connection timed out`; Tailscale login still works.

> Docker ports are unaffected: Immich and the assistant are bound to `127.0.0.1` and only reachable through `tailscale serve`, as before.

### B. Phone alerts with ntfy (15–20 min, optional but recommended)

The app sends alerts to an [ntfy](https://ntfy.sh) "topic", which is just a URL. Your phone subscribes to it with the free ntfy app. There are two ways to do it:

| Option | Verdict |
|---|---|
| **Self-hosted ntfy on the VM** (recommended) | Alerts never leave your tailnet, and it's good homelab practice. If you use an **iPhone**, keep the `NTFY_UPSTREAM_BASE_URL` line: Apple only delivers instant notifications through ntfy.sh, so ntfy.sh gets a "wake up" signal, but never the message itself. |
| ntfy.sh public server | 2 minutes: pick a long random topic name and use `https://ntfy.sh/<topic>`. The alert text (emails, Tailscale IPs) passes through a public service, and anyone who learns the topic name can read it. Fine for trying it out. |

**Self-hosted setup.** On the VM:

```bash
mkdir -p ~/ntfy && cd ~/ntfy && nano docker-compose.yml
```

```yaml
services:
  ntfy:
    image: binwiederhier/ntfy
    container_name: ntfy
    command: serve
    environment:
      NTFY_BASE_URL: https://docker.your-tailnet.ts.net:8444
      NTFY_BEHIND_PROXY: "true"
      NTFY_CACHE_FILE: /var/lib/ntfy/cache.db
      NTFY_AUTH_FILE: /var/lib/ntfy/auth.db
      NTFY_AUTH_DEFAULT_ACCESS: deny-all        # nobody can read or post without logging in
      NTFY_UPSTREAM_BASE_URL: https://ntfy.sh   # iPhone only: delete this line on Android
    volumes:
      - ntfy-data:/var/lib/ntfy
    ports:
      - "127.0.0.1:8081:80"                     # same pattern as Immich: only Tailscale can reach it
    networks:
      - immich                                  # shares a network with the photo agent, so it can post alerts directly
    restart: always

volumes:
  ntfy-data:

networks:
  immich:
    external: true
    name: immich_default
```

```bash
docker compose up -d
```
```bash
docker exec -it ntfy ntfy user add --role=admin toj
```
```bash
docker exec -it ntfy ntfy user add alerter
```
```bash
docker exec ntfy ntfy access alerter photo-alerts write-only
```
```bash
docker exec ntfy ntfy access alerter server-alerts write-only
```
```bash
sudo tailscale serve --bg --https=8444 http://127.0.0.1:8081
```

- `user add` asks for a password (typed hidden). That's your ntfy login for the phone app.
- `alerter` is a second ntfy user that can only **post** to the two alert topics: it can't read them or touch anything else. Its token is the one stored on the server, so if it ever leaked, the worst anyone could do is send you fake alerts. Your admin login `toj` is only typed into the phone app. (Least privilege: added 2026-10-29 after the first admin token showed up in a screenshot and had to be revoked.)
- `user add alerter` asks for a password: type anything long, it's never used again.
- `tailscale serve --https=8444` gives ntfy its own HTTPS address on your tailnet, like you did for the assistant on 8443.

Point the assistant at it. These commands write the token into `.env` without ever printing it:

```bash
echo "ALERT_URL=http://ntfy/photo-alerts" >> ~/photo-agent/.env
```
```bash
T=$(docker exec ntfy ntfy token add alerter | grep -o 'tk_[a-z0-9]*') && echo "ALERT_TOKEN=$T" >> ~/photo-agent/.env && unset T
```

`http://ntfy` works because both containers share a Docker network. The alert never leaves the VM on its way to ntfy. Then `cd ~/photo-agent && docker compose up -d`.

**On your phone:** install the ntfy app → Settings → add a default server `https://docker.your-tailnet.ts.net:8444` and log in as `toj` → subscribe to the topic `photo-alerts`.

**Test it:** in a private browser window, enter a wrong password for Big Bird 5 times. Your phone should buzz with "Too many wrong passwords for bigbird@test.local".

### C. Alerts for every SSH login (10 min, needs step B)

Any SSH login to the VM sends a notification. If you ever get one you didn't cause, you know immediately.

```bash
sudo nano /usr/local/bin/login-alert.sh
```

```sh
#!/bin/sh
# Run by PAM on every SSH login: sends a phone alert through ntfy.
# PAM starts this with almost no environment, so set PATH or curl isn't found
PATH=/usr/sbin:/usr/bin:/sbin:/bin
[ "$PAM_TYPE" = "open_session" ] || exit 0
. /etc/login-alert.env
curl -s -m 3 -H "Authorization: Bearer $ALERT_TOKEN" -H "Title: SSH login on $(hostname)" -H "Tags: key" \
     -d "$PAM_USER from $PAM_RHOST" "$ALERT_URL" >/dev/null 2>&1
exit 0
```

```bash
sudo chmod 755 /usr/local/bin/login-alert.sh
```
Create the settings file readable only by root, then copy the alert token into it from the assistant's `.env` (nothing is printed):

```bash
sudo install -m 600 /dev/null /etc/login-alert.env
```
```bash
echo "ALERT_URL=http://127.0.0.1:8081/server-alerts" | sudo tee /etc/login-alert.env >/dev/null
```
```bash
grep '^ALERT_TOKEN=' ~/photo-agent/.env | sudo tee -a /etc/login-alert.env >/dev/null
```
```bash
echo "session optional pam_exec.so /usr/local/bin/login-alert.sh" | sudo tee -a /etc/pam.d/sshd
```

- **PAM** is the part of Linux that handles logins. `pam_exec` runs our script at each login.
- **`optional`** means that if the script ever fails (ntfy down, typo), the login still works. An alert system must never lock you out.
- No `&` at the end: a background `curl` can be killed once the login moves on. Instead, `-m 3` caps the wait, so a login is never delayed more than 3 seconds even if ntfy is down (normally it takes milliseconds).
- `PATH=...`: PAM runs scripts with an almost empty environment. Without it, `curl` and `hostname` may not be found and the script silently does nothing (the first version on 2026-10-30 sent no alert).
- `/etc/login-alert.env` is readable only by root, because it holds the token.

Subscribe to `server-alerts` in the ntfy app too, then SSH in from a new window: your phone should show "toj from 100.x.x.x".

### Changing a secret in `.env` (without showing it)

Never open `.env` in an editor while taking screenshots: on 2026-10-29 one screenshot exposed three secrets at once, and all three had to be replaced. Instead:

- **Generated secrets** go straight from the command into the file, e.g. a new `APP_SECRET_KEY`:
  `K=$(python3 -c "import secrets,base64;print(base64.urlsafe_b64encode(secrets.token_bytes(32)).decode())") && sed -i "s|^APP_SECRET_KEY=.*|APP_SECRET_KEY=$K|" ~/photo-agent/.env && unset K`
- **The Claude token** comes from the desktop. Pasting a long token into a terminal is unreliable (it wraps, and part gets lost), so pipe the clipboard over SSH instead. On the VM, create `~/set-claude-token.sh`:
  ```bash
  read -r T
  T=$(printf %s "$T" | tr -d '[:space:]')
  case "$T" in
    sk-ant-oat01-*) sed -i "s|^CLAUDE_CODE_OAUTH_TOKEN=.*|CLAUDE_CODE_OAUTH_TOKEN=$T|" ~/photo-agent/.env && echo "saved (${#T} chars)" ;;
    *) echo "NOT saved: ${#T} chars, starts with '${T:0:3}'" ;;
  esac
  ```
  Copy the token on the desktop, then in PowerShell: `(Get-Clipboard) -join '' | ssh toj@docker bash set-claude-token.sh`. Then `docker compose up -d` and `rm ~/set-claude-token.sh`.
- **Check without showing:** `grep -c -e '^CLAUDE_CODE_OAUTH_TOKEN=sk-ant' -e '^APP_SECRET_KEY=.\{40,\}' -e '^ALERT_TOKEN=tk_' ~/photo-agent/.env` prints `3` when all three lines look right.
- **Revoking an old Claude token:** claude.ai → Settings lists every Claude Code connection. `setup-token` tokens are the rows whose only scope is `user:inference`; the others are interactive logins (leave them alone).
- Changing `APP_SECRET_KEY` logs everyone out once (old sessions can't be decrypted and are deleted).

### D. Habits (2 minutes a week)
- Glance at **`/admin`**: red rows are refused or failed attempts.
- **Tailscale admin console → Logs:** shows every configuration change to your tailnet, such as new devices or changed settings. Also consider **Settings → Device approval**, so a new device can't join your tailnet until you approve it.
- On the VM, **`journalctl -u ssh -g Accepted -n 20`** lists recent SSH logins (`last` isn't installed on this Ubuntu).

---

## Testing

### Automated (fake Immich, runs in seconds)
- Every protected route returns 401 without a cookie.
- Login sets a cookie with `HttpOnly`, `Secure` and `SameSite=Strict`.
- After logout, the old cookie no longer works.
- User B resuming user A's chat id → 404.
- The Immich token never appears in any response or in the cookie.
- The 6th wrong password in a row is refused even if it's correct.
- An expired session is rejected, and so is a session Immich has revoked.
- The database holds neither a usable cookie nor a readable Immich token.
- POSTs without the app header are refused (cross-site request forgery).
- Thumbnails carry `Vary: Cookie`, and logout sends `Clear-Site-Data: "cache"`.
- Hardening (`tests/test_hardening.py`): security headers on every response, no inline code in any page, the audit log records each event without storing secrets or message text, the device IP can't be spoofed, alerts fire (and are throttled), the admin page is admins-only, message limits, oversized input, and the agent's album-change cap and name checks. 35 tests in total.

Run them on the desktop, from the `photo-agent` folder in a Python virtual environment: `pip install -r requirements.txt -r requirements-dev.txt`, then `python -m pytest`.

### By hand, on the real server
- [ ] Log in as yourself: search works as before.
- [x] Log in as Big Bird in a private window: searches only find Big Bird's photos.
- [ ] As Big Bird, open one of **your** thumbnail URLs (`/api/thumb/<your photo id>`) directly → it fails.
- [ ] As Big Bird, put one of your chat ids into the browser storage and send a message → "Chat not found".
- [ ] Log out, press Back → you land on the login page, not the chat.
- [ ] In the **same** browser: view a few of your photos, log out, log in as Big Bird, and open one of your thumbnail URLs → it fails (the browser-cache fix).
- [ ] Reboot the VM → you're still logged in (sessions survived).
- [x] Open `/admin`: your logins appear with a **100.x.x.x** device address. (If it shows 172.x instead, Tailscale isn't passing the device IP through; tell me.)
- [x] As Big Bird, open `/admin` → "Not found", and the attempt shows up in your audit log.
- [x] As Big Bird, enter a wrong password 5 times → locked out, and (with step B) your phone gets an alert.

> Checked 2026-10-28: Big Bird's chat found only Big Bird's 4 photos; the audit log shows `100.d.e.f` as the device (so `tailscale serve` passes the real IP through); `/admin` as Big Bird gave "Not found" and an *access denied* row; 5 wrong passwords gave *now locked for 15 minutes*, then *login blocked*.

- [x] `ssh -o ConnectTimeout=5 toj@192.168.68.53` from the desktop times out, while `ssh toj@docker` works (step A).

---

## Done when
- [x] The login page works for both accounts
- [x] Every "try to break it" check fails the way it should
- [x] The old shared Immich API key is deleted
- [x] SSH only answers over Tailscale (step A)
- [x] Alerts reach your phone: app alerts (step B) checked 2026-10-29 with the lockout test
- [x] SSH login alerts (step C), checked 2026-10-30
- [x] The `multi-user-working` snapshot exists

## Later (not part of this phase)
- **More characters:** just create them in Immich. No code changes.
- **Real people:** add a setting listing which accounts use the subscription (only you). Everyone else's chats go through an API key with a monthly spending cap.
- **Per-user limits:** for example 30 messages a day per account, plus a small admin page showing usage.
- **Single sign-on:** Authelia or Authentik in front of Immich, the assistant, and future apps.
