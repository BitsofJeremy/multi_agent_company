# Multi-Agent Company

> Spin up a fully autonomous AI company on a Debian VM in one command. Real agents. Real coordination. Zero drama.

**Stack:** Matrix Synapse · Hermes Agent · Mnemosyne memory · Obsidian vault · Element Desktop · Paperclip (optional) · A2A server (optional)

Your agents run as independent systemd services, each with its own Futurama robot persona, LLM model, skill set, and private memory. **Donbot** (your CEO — a smooth-talking Robot Mafia don) is the only agent who talks to you via Matrix. All peer-agent task delegation flows through Matrix coordination rooms. Add or remove agents anytime.

```bash
git clone https://github.com/BitsofJeremy/multi_agent_company.git
cd multi_agent_company
bash launch.sh
```

---

## What You Get

| Component | Details |
|-----------|---------|
| **Matrix Synapse** | Private homeserver at `http://0.0.0.0:8008` — LAN-reachable; use `http://<VM-IP>:8008` from other devices |
| **Hermes Agent** | Donbot (CEO) as your default profile, connected to Matrix — inference provider set via `hermes model` |
| **Agent Memory** | Every agent gets a private Mnemosyne fact store (SQLite, hybrid semantic + full-text recall) under `~/.hermes/profiles/<name>/mnemosyne/` |
| **Company Vault** | Obsidian vault at `~/vault` — the CEO keeps a daily diary, issues log, and project notes; `matins`/`vespers` cron rituals open and close each day |
| **Paperclip** *(optional)* | Agent-orchestration dashboard (org chart, tasks, budgets) at `http://localhost:3100` — opt in with `--with-paperclip` |
| **A2A server** *(optional)* | Agent-to-Agent protocol server on the CEO, port 9900 — bearer-token auth, LAN-reachable — opt in with `--with-a2a`; lets other agents/machines dispatch tasks to the CEO (and the CEO send tasks to peers) |
| **Element Desktop** | Your window into the Matrix — chat with Donbot directly |
| **Hermes Intelligence Corp** | Pre-configured company with Donbot as founding CEO |

---

## Quick Start

### 1. Clone & launch

```bash
git clone https://github.com/BitsofJeremy/multi_agent_company.git
cd multi_agent_company
bash launch.sh
```

Run as your **desktop user** (not root). The script calls `sudo` internally only where needed.

**After install:**

```bash
# 1. Configure your inference provider:
hermes model   # follow the prompts to choose your provider and model

# 2. Talk to Donbot (CEO)
hermes chat

# 3. Open Element → sign in to http://localhost:8008 as @admin:localhost / changeme
element-desktop
```

Matrix Synapse binds to `0.0.0.0` so it's reachable from your LAN.
Element can connect to `http://<VM-IP>:8008` from any machine on your network.

> **VPS / public hosting?** Add Nginx in front to terminate TLS — see the TODO comments
> inside `launch.sh` near the Synapse listener config for the exact nginx snippet.

Credentials are saved to: `~/Downloads/matrix_credentials.env`

---

### 2. Already have some pieces? Skip phases.

```bash
bash launch.sh --skip-synapse     # Synapse already installed
bash launch.sh --skip-hermes      # Hermes already installed
bash launch.sh --skip-memory      # Mnemosyne + vault already installed
bash launch.sh --skip-element     # Element already installed
bash launch.sh --with-paperclip   # also install the Paperclip dashboard (optional)
bash launch.sh --with-a2a         # also enable the A2A server on the CEO (optional)
bash launch.sh --ceo bender       # name the CEO agent (default: donbot)
```

**A2A** (`--with-a2a`): the CEO's gateway listens on `0.0.0.0:9900` with bearer-token
auth, so agents and resources on your LAN can call him directly (agent card at
`/.well-known/agent-card.json`, JSON-RPC 2.0 tasks at `POST /`). The token is saved
to `~/a2a_bearer_token.env` with a curl example. Hired bots never get a listener —
`hire.sh` strips A2A config from cloned profiles to avoid a port collision.

**Synapse-less / Element-less install** — Hermes + memory + A2A with a named CEO, no Matrix:

```bash
bash launch.sh --skip-synapse --skip-element --with-a2a --ceo hestia
```

Phase 4 detects the missing homeserver and skips all Matrix wiring (registration,
room joins, `.env` Matrix block) instead of failing; the CEO is reachable over A2A
on port 9900. Note `hire.sh` still requires a running Synapse — on a Synapse-less
box, peers connect inbound via A2A rather than being hired locally.

---

### 3. Hire a new agent

```bash
bash hire.sh [botname] [OPTIONS]
```

`botname` is **optional**. If omitted, a random Futurama robot name is chosen automatically
(e.g. `flexo`, `calculon`, `tinny_tim`). Explicit names always win.

**Options:**

| Flag | Description |
|------|-------------|
| `--title "CTO"` | Job title for the agent |
| `--model "minimax-m2.7:cloud"` | LLM model for the profile |
| `--soul "You are..."` | Custom SOUL.md personality |
| `--skill <name>` | Install a skill (repeatable) |
| `--no-memory` | Opt out of Mnemosyne — built-in MEMORY.md only |
| `--no-gateway` | Skip systemd gateway service |

**Available skills (`--skill`):**

| Name | What it adds |
|------|-------------|
| `gd-agentic` | Godot 4 mastery skill set (94 skills) |
| `story` | End-to-end story writing (characters, worlds, plots, chapters) |
| `pixel` | Pixel art creation + animation via Aseprite MCP |
| `blender-mcp` | Blender 3D integration skills |
| `find-skills` | Skill discovery and marketplace navigation |
| `hire-fire` | **Donbot built-in** — hire/fire agents via `hire.sh` / `fire.sh` (auto Futurama name) |

**Examples:**

```bash
# Hire a random Futurama-named Technical Writer with story-writing skills
bash hire.sh --title "Technical Writer" --skill story --skill find-skills

# Hire a named CTO with a custom personality and bigger budget
bash hire.sh flexo \
  --title "Chief Technology Officer" \
  --budget 8000 \
  --skill gd-agentic \
  --soul "You are Flexo — precise, systematic, relentlessly focused on quality."

# Hire a pixel art agent (auto-named by hire.sh, e.g. 'calculon')
bash hire.sh --title "Creative Director" --skill pixel --skill blender-mcp

# Register a research agent with no memory
bash hire.sh --title "Research Analyst" \
  --no-memory \
  --no-gateway
```

> **Donbot can hire agents autonomously** via his built-in `HIRE_FIRE` skill.
> When Donbot runs `hire.sh` he never passes a name — he lets the script
> auto-assign a Futurama robot name.

**What `hire.sh` does under the hood:**
1. Picks a Futurama robot name (if no name given)
2. Registers `@<botname>:localhost` in Matrix
3. Joins bot to all 5 coordination rooms (`#general`, `#tasks`, `#results`, `#status`, `#memory`)
4. Creates Hermes profile (`hermes profile create <name> --clone`)
5. Writes Matrix credentials into the profile `.env` (MATRIX_ALLOWED_USERS locked to admin + Donbot)
6. Writes `SOUL.md` personality file
7. Sets the model in `config.yaml` (if `--model` given)
8. Clones and installs selected skills into `~/.hermes/profiles/<name>/skills/`
9. Provisions a private Mnemosyne fact store at `~/.hermes/profiles/<name>/mnemosyne/` (unless `--no-memory`)
10. Installs + starts `hermes-gateway-<name>.service` (systemd user service)

---

## Matrix Accounts

| User | Matrix ID | Role |
|------|-----------|------|
| You | `@admin:localhost` | Human operator (admin) |
| Donbot | `@donbot:localhost` | Default Hermes profile (CEO) — only agent who talks to you via Matrix. Rename at install with `launch.sh --ceo <name>`; `hire.sh`/`status.sh` pick the name up from `~/.hermes/.env` |
| Any hired agent | `@<botname>:localhost` | Added via `hire.sh`; talks only via Paperclip |

**Default password:** `@admin:localhost` / `changeme`
All bot passwords are auto-generated and stored in `~/Downloads/matrix_credentials.env`.

> **Routing model:** Donbot is the only agent in your `MATRIX_ALLOWED_USERS`. Hired bots join
> the coordination rooms but their gateways will not respond to your Matrix messages — only Donbot
> does. Donbot delegates tasks to peer agents through Matrix coordination rooms.
> Existing `@arcbot` installs from before this update continue to work — just note that fresh
> installs use `@donbot`. To migrate, run `launch.sh` on a clean VM or manually rename the profile.

---

## Coordination Rooms

Five rooms are created automatically. Every agent joins all of them.

| Alias | Purpose |
|-------|---------|
| `#general:localhost` | Main coordination — where the company thinks out loud |
| `#tasks:localhost` | Task assignment and delegation |
| `#results:localhost` | Agent output and deliverables |
| `#status:localhost` | Health checks and heartbeats |
| `#memory:localhost` | Shared knowledge and context |

---

## Day-to-Day Commands

```bash
# One-screen company heartbeat — services, agents, memory, rituals, vault
bash status.sh

# Check all services
systemctl is-active matrix-synapse
systemctl --user is-active hermes-gateway

# Watch Donbot's live feed
journalctl --user -u hermes-gateway -f

# Watch a specific agent
journalctl --user -u hermes-gateway-flexo -f

# Bounce a gateway after config changes
systemctl --user restart hermes-gateway
systemctl --user restart hermes-gateway-flexo

# See all Hermes profiles
hermes profile list

# Chat with Donbot (CEO — the only agent you talk to directly)
hermes chat

# Memory — what each agent remembers lives in its own fact store
hermes memory status                     # provider + health (Donbot profile)
hermes profile use flexo && hermes memory status   # a hired agent's store
```

---

## Files

| File | Purpose |
|------|---------|
| `launch.sh` | One-shot install — run once on a fresh VM |
| `hire.sh` | Add a new agent to the company |
| `fire.sh` | Remove an agent and clean up its profile, service, and credentials |
| `cleanup.sh` | Tear the whole stack back down |
| `status.sh` | One-screen company heartbeat — services, agents, memory counts, rituals, vault |
| `refinery.py` | Chronic-failure spotter — fingerprints recurring tool failures across sessions in `~/.hermes/state.db` and logs them to the vault (`System/Assistant/logs/refinery-log.md`). Read-only, stdlib-only, no LLM calls. Provenance: idea adapted from Bergschloss's Refine-Cycle plugin (deliberately *not* installed — it patches the Hermes host source and disables the write-approval gate); this is an independent, evidence-only implementation. Usage: `./refinery.py [--days 14] [--dry-run] [--json]`; finds land in the vault for the CEO to judge. |
| `setup_vm.sh` | Bootstrap a fresh Debian VM (local lab use — see security note inside). `--user <name>` / `--password <pass>` to override the default `debian`/`debian` local account |
| `memory/` | The agent memory system: `matins.sh`, `vespers.sh`, `scaffold_vault.sh`, `VAULT_RULES.md` |
| `names/futurama_robots.txt` | 310 unique Futurama robot names — the hire.sh name pool |
| `CLAUDE.md` | Guidance for AI coding assistants working in this repo |
| `ai_docs/plan.md` | Multi-machine federation design notes for future implementers |
| `ai_docs/connect-existing-hermes-to-matrix.md` | Wire two existing Hermes VMs into one shared Synapse |
| `hermes-matrix-setup-guide.md` | Deep-dive reference — every gotcha, every config detail |
| `matrix-client-setup.md` | Quick Element client setup |

> **Security:** everything here is designed for a local VM / LAN. All generated
> credentials land in `~/Downloads/matrix_credentials.env` (never committed —
> it's in `.gitignore`), and the default `admin`/`changeme` login is meant to be
> changed before you rely on any of it.

**Supported platforms:** Debian 12/13 on **amd64 and arm64** (aarch64). Headless
VMs: pass `--skip-element` to avoid pulling the full desktop stack. If your VM
has no IPv6 egress (common), the hermes-agent toolchain fetch can hang —
`sudo sysctl -w net.ipv6.conf.all.disable_ipv6=1` forces IPv4.

---

## Known Issues & Fixes

Everything below is already handled by the scripts — documented here so you know why.

| Issue | Root Cause | Fix |
|-------|-----------|-----|
| `hermes.nousresearch.com` returns 429 | CDN rate limit | Scripts clone Hermes directly from GitHub |
| `EBADENGINE` / "npm is refused here" in Phase 3 | hermes-agent@1.0.0 (main) requires node >=26 + pnpm; npm is rejected via its engines field | launch.sh installs Node 26 and installs JS deps via upstream's `scripts/run-in-hermes-env pnpm install --frozen-lockfile` (stages the lockfile-pinned toolchain itself) |
| `status.sh` shows the CEO as "not installed" over plain ssh | `svc_state` queried the system bus, but `hermes-gateway` is a systemd *user* unit | status.sh tries `systemctl --user` first, then falls back to system |
| Element / LAN clients can't reach the homeserver despite it listening on 0.0.0.0:8008 | `setup_vm.sh` enables ufw (default DROP) and opens 22/80/443/445 — but not 8008 | setup_vm.sh now allows 8008/tcp alongside the rest (run `sudo ufw allow 8008/tcp` on an already-built VM) |
| CEO goes mute on Matrix after `hermes import --keep-host` restores a backup onto the VM | the import replaces `~/.hermes/.env` with the backup's copy, wiping the `MATRIX_HOMESERVER/USER_ID/PASSWORD/ALLOWED_USERS` block the deploy wrote — gateway comes up with "No messaging platforms enabled" | re-append the four `MATRIX_*` lines (password saved in `~/Downloads/matrix_credentials.env` as `MATRIX_<CEO>`) and restart the gateway; long-term: an `--restore-company-matrix` rewire step in launch.sh would automate this |
| `_synapse/admin/v1/join` returns 403 | Admin registered without `-a` flag | Scripts use `-a` from day one |
| Passwords with `$` break `set -euo pipefail` | Bash expands `$` in sourced files | Scripts wrap credential sourcing with `set +eu` / `set -eu` |
| Bot gateway responds to other bots in Matrix | `MATRIX_ALLOWED_USERS` was too broad | hire.sh now locks each bot's allowed list to `@admin + @donbot` only |

---

## Directory Structure (after install)

```
~/.hermes/
├── .env                    # Donbot config — Matrix, memory, vault settings
├── config.yaml             # Memory provider (mnemosyne), terminal backend, etc.
├── SOUL.md                 # Donbot's personality (Futurama Robot Mafia don)
├── VAULT_RULES.md          # How the CEO keeps the vault (read on demand)
├── rituals/
│   ├── matins.sh           # Morning ritual — opens the day's page
│   └── vespers.sh          # Evening ritual — closes the day's page
├── hermes-agent/           # Cloned Hermes source + Python venv (shared, with mnemosyne-hermes)
└── profiles/
    └── <botname>/          # Each hired agent gets its own isolated profile
        ├── .env            # Matrix creds (MATRIX_ALLOWED_USERS=admin,donbot only)
        ├── SOUL.md
        ├── config.yaml     # provider: mnemosyne, per-agent data_dir
        ├── mnemosyne/      # This agent's private SQLite fact store
        │   └── data/
        └── skills/         # Installed SKILL.md files
            └── *.md

~/vault/                    # The company vault (Obsidian)
├── Daily/                  # One markdown page per day — the long record
├── Projects/               # What's being built
├── System/                 # Issues log + assistant handbook
└── Inbox/                  # Unsorted capture

/etc/matrix-synapse/        # Synapse config (homeserver.yaml, signing.key)
/var/lib/matrix-synapse/    # Synapse SQLite DB, media store
/opt/synapse/venv/          # Synapse Python venv
```

---

## Reboot Behaviour

Everything restarts automatically. Systemd linger is enabled so user services come up without a login session.

- `matrix-synapse` — system service (starts first)
- `hermes-gateway` (Donbot) — user service, starts on boot
- `hermes-gateway-<botname>` — one per hired agent

---

## Contributing

Issues and PRs welcome at [github.com/BitsofJeremy/multi_agent_company](https://github.com/BitsofJeremy/multi_agent_company).
