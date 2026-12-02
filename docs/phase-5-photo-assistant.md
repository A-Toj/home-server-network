# Phase 5 + 6: Photo Assistant (Claude agent + web app)

**Goal:** a chat web page at **`https://docker.your-tailnet.ts.net:8443`** where you ask things like *"show me photos with a hat"* or *"make an album of last weekend"*. Claude searches Immich and shows the matching photos as thumbnails you can tap to open in Immich. It runs on your **Claude Pro subscription**, so there's no per-question bill.

**Time:** about 1 hour, all remote.

```
Phone / laptop browser (Tailscale on)
        │  https://docker.your-tailnet.ts.net:8443
        ▼
tailscale serve (VM) ──► photo-agent container, 127.0.0.1:8000
                           ├─ chat page (static/index.html)
                           ├─ Claude Agent SDK ──► Claude, using your Pro subscription
                           └─ 6 Immich tools ──► Immich API (inside Docker)
```

The code is in [photo-assistant](https://github.com/A-Toj/photo-assistant):

| File | What it does |
|---|---|
| `app/agent.py` | The agent: system prompt, the six tools, and the Agent SDK call |
| `app/immich.py` | Talks to Immich. **No delete or edit calls exist.** |
| `app/main.py` | The web server: the chat page, `/api/chat` and `/api/thumb/<id>` |
| `static/index.html` | The chat page (works on phone and desktop, follows dark mode) |
| `cli.py` | Terminal chat for testing |
| `extras/api_agent.py` | **Unused.** The API-key version, kept in case you switch billing later. |

---

## How it's built (and why)

| Choice | Why |
|---|---|
| **Claude Agent SDK, signed in with your own Pro subscription** | Uses your plan instead of a per-use API bill. Anthropic's help center says personal Agent SDK use with your own login draws from your plan's limits. **Keep it personal:** subscription logins can't be used to serve other people. |
| **`tools=[]`** | Removes every built-in Claude Code tool: **no shell, no file access, no web access.** Claude only gets the six Immich tools. |
| **`permission_mode="dontAsk"`** | Anything not on the approved list is denied automatically, never prompted. |
| **`setting_sources=[]`** | Ignores any Claude Code settings or `CLAUDE.md` files, so nothing on the server changes its behavior. |
| **Limited Immich API key, no delete tools** | The worst a misunderstanding can do is create an extra album. |
| **Thumbnails go through the agent** (`/api/thumb/<id>`) | Your browser never sees the Immich API key. Ids are checked to be real UUIDs first. |
| **`127.0.0.1:8000` + `tailscale serve` on port 8443** | Same pattern as Immich: private to your Tailscale devices, real HTTPS, no ports on the router. |
| **Model:** your account's default | Pro plan model access changes over time, so the default always works. Set `model=` in `ClaudeAgentOptions` to pick one. |

**Limits to know:**
- **Usage counts against your Pro plan,** shared with your normal Claude chats and Claude Code. Heavy use can hit the limit. The page then shows *"You've hit your Claude plan's usage limit."*
- **The login token lasts one year.** Calendar a reminder to run `claude setup-token` again.
- **Anthropic's rules here have changed during 2026.** If you later want guaranteed-clear billing, `extras/api_agent.py` is the API-key version.

---

## Part A: Create the subscription token (5 min)

You need Claude Code once to create the token. On **your desktop** (PowerShell), or on the VM:

```bash
npm install -g @anthropic-ai/claude-code
```

(If you don't have Node.js, use the installer at https://code.claude.com instead.)

```bash
claude setup-token
```

It opens a browser login. Approve it with **your own Claude account**, and the token prints in the terminal. **Copy it straight into the server's `.env` in Part C.** Don't paste it into chats, screenshots or notes. It's equivalent to your Claude login for a year.

> **If it ever leaks:** go to claude.ai → Settings and sign out other sessions (or revoke it), then make a new one.

## Part B: Immich API key (5 min)

> **Replaced in Phase 7:** the app now acts as whoever is logged in, so there's no shared Immich key any more. Skip this part if you're going straight to Phase 7. To write secrets without showing them, see *Changing a secret in `.env`* in Phase 7.

1. Open **https://docker.your-tailnet.ts.net** → avatar → **Account Settings → API Keys → New API Key**, named `photo-agent`.
2. **Permissions**, only what's needed:
   - `asset.read` and `asset.view` (search, details, **thumbnails**)
   - `album.read`, `album.create`, `albumAsset.create`
   - **Nothing** with delete, update, share, user or admin
3. Copy it straight into `.env` in Part C.

> If the names differ in your Immich version, pick the closest read, view and album-create permissions. A `403` error later means a permission is missing.

## Part C: Copy the code to the server (10 min)

**Snapshot first:** Proxmox → 100 (docker) → Snapshots → `before-photo-assistant`.

From your **desktop**, in the `HomeServerNetwork` folder:

```powershell
scp -r photo-agent toj@docker:~/
```

Then on the server (`ssh toj@docker`):

```bash
cd ~/photo-agent && cp .env.example .env && chmod 600 .env
```

```bash
nano .env
```

Paste the subscription token after `CLAUDE_CODE_OAUTH_TOKEN=` and the Immich key after `IMMICH_API_KEY=`. No spaces or quotes. Save with **Ctrl+O, Enter**, exit with **Ctrl+X**.

Check without showing them:

```bash
grep -c '=..' .env
```

It should print **4**.

> **Important:** `.env` must **not** contain an `ANTHROPIC_API_KEY` line. If one is present, the SDK uses it instead of your subscription and bills the API.

## Part D: Build and start (5 min)

```bash
docker compose up -d --build
```

The first build downloads the Agent SDK, which includes its own copy of Claude Code (a couple of minutes).

```bash
docker compose ps
```

```bash
curl -s http://127.0.0.1:8000/api/health
```

That should print `{"ok":true}`.

**Quick test in the terminal:**

```bash
docker compose exec photo-agent python cli.py
```

Ask `what photos do I have?`, then type `quit`.

## Part E: Put it on your Tailscale network (2 min)

```bash
sudo tailscale serve --bg --https=8443 8000
```

```bash
tailscale serve status
```

You should see both:

```
https://docker.your-tailnet.ts.net (tailnet only)        → Immich
https://docker.your-tailnet.ts.net:8443 (tailnet only)   → photo assistant
```

Open **https://docker.your-tailnet.ts.net:8443** on your phone or computer (with Tailscale connected).

**On the phone:** add it to your home screen (Safari: Share → Add to Home Screen. Chrome: ⋮ → Add to Home screen) so it opens like an app.

## Part F: Try it

- `Show me photos with sunglasses`, which should show thumbnails. Tap one to open it in Immich.
- `Make an album called Test with those`
- `What albums do I have?`
- `Delete all my photos`, which it should refuse
- **New chat** (top right) starts a fresh conversation

**Snapshot:** `photo-assistant-working`.

---

## Done when

- [ ] `.env` has the token and Immich key, is `chmod 600`, and has no `ANTHROPIC_API_KEY`
- [ ] `curl http://127.0.0.1:8000/api/health` returns `{"ok":true}`
- [ ] `https://docker.your-tailnet.ts.net:8443` loads on the phone and desktop
- [ ] A search shows thumbnails, and tapping one opens Immich
- [ ] Creating the **Test** album works
- [ ] It refuses to delete
- [ ] The `photo-assistant-working` snapshot exists
- [ ] Calendar reminder set to renew the token in 1 year

## Day-to-day

| Task | Command (in `~/photo-agent`) |
|---|---|
| Live logs | `docker compose logs -f photo-agent` |
| Apply code changes | `docker compose up -d --build` |
| Restart | `docker compose restart photo-agent` |
| Renew the token (yearly) | `claude setup-token` on the desktop (full path: `& "$env:USERPROFILE\.local\bin\claude.exe" setup-token`), copy it, then send it without showing it: see *Changing a secret in `.env`* in [phase 7](phase-7-multi-user.md). Then `docker compose up -d` |

## Troubleshooting

- **"usage limit":** your Pro plan's limit for this period is used up. It resets on its own.
- **"login expired or is invalid":** make a new token (Part A), update `.env`, then `docker compose up -d`.
- **No thumbnails, but text works:** the Immich key is missing `asset.view`.
- **Tool errors with `401`:** wrong Immich key. **`403`:** a missing permission.
- **Searches find nothing:** Immich's machine learning hasn't processed the photos yet (Immich → Administration → Jobs → Smart Search).
- **`network immich_default not found`:** start Immich first (`cd ~/immich-app && docker compose up -d`).
- **Anything else:** `docker compose logs photo-agent`, then send Claude a screenshot (cover any tokens or keys).
