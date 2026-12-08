<div align="center">

<img src="./assets/shinobu-banner.svg" alt="agent-blindfold | Heart-Under-Blade (刃下心)" width="100%" />

# 🕶️ agent-blindfold

### *"Keep your AI Agent's eyes on the code, not on your private stash."*

**Codename: `Heart-Under-Blade` (`刃下心`) · v1.2.0**

[![CI](https://github.com/zanex-dev/agent-blindfold/actions/workflows/ci.yml/badge.svg)](https://github.com/zanex-dev/agent-blindfold/actions/workflows/ci.yml)
[![License: PolyForm Noncommercial 1.0.0](https://img.shields.io/badge/License-PolyForm%20Noncommercial%201.0.0-gold.svg)](./LICENSE)
[![Antigravity](https://img.shields.io/badge/Google_Antigravity-Native_Plugin_%26_Hook-4285F4.svg)](#quick-start--one-click-install)
[![Claude Code](https://img.shields.io/badge/Claude_Code-SessionStart_%2B_PreToolUse-D97757.svg)](#quick-start--one-click-install)
[![Platform](https://img.shields.io/badge/Platform-Windows_%7C_macOS_%7C_Linux-success.svg)](#architecture--smart-4-tier-defense)

**English** | [简体中文](./README_zh.md) · [Changelog](./CHANGELOG.md)

</div>

**In plain English**: `agent-blindfold` is a **local privacy & anti-ban firewall** for AI coding assistants (**Google Antigravity**, **Claude Code**, etc.) — it physically blocks AI from accidentally reading personal photos, videos, audio, or anime artwork on your computer while letting normal frontend/UI coding run smoothly.

- **Stop irreversible privacy leaks**: Hard-locks `Pictures`, `Videos`, `Music`, `AppData`, and personal folders so runaway scans can never upload your private files to cloud models.
- **Avoid false-positive account bans**: Prevents AI from accidentally opening local anime illustrations, game CGs, or private art that can trigger automated cloud moderation bans.
- **No disruption to real coding**: Automatically exempts engineering sandboxes, workspace `.svg` icons, and grants timed/permanent passes for active project folders.

## ⚡ Why `agent-blindfold`? (Privacy & Anti-Ban Shield)

Modern AI Coding Agents (**Google Antigravity**, **Claude Code**, etc.) are natively multimodal—whenever an agent invokes `read_file`, `Read`, or an MCP inspection tool on a local image, video, or audio file, the raw binary bytes are immediately uploaded to cloud multimodal endpoints.

Relying solely on system prompts (`GEMINI.md` / `CLAUDE.md`) is a **gentleman's agreement**, not a security boundary:
1. **Irreversible Privacy Leakage**: During broad directory scans, parallel subagent exploration, or long-context attention decay, an agent can accidentally read personal photos, screen recordings, or cached chat media in `Pictures`, `Downloads`, `Desktop`, or `AppData`. Once transmitted to the cloud, it cannot be undone.
2. **False-Positive Account Bans (Anti-Ban Shield)**: Cloud safety classifiers automatically audit uploaded visual media. If an agent accidentally reads local anime illustrations (e.g., *Monogatari* / Oshino Shinobu artwork), game CGs, or private artwork on your disk, automated cloud moderation can flag your account and trigger an immediate, irreversible **account suspension**.

**`agent-blindfold` (`Heart-Under-Blade / 刃下心`)** enforces **Dual-Layer Zero-Trust Protection** without blinding frontend/UI engineering:
- **Layer 1 — Soft Prompt Discipline (`rules/AGENTS.md`)**: Instructs the agent upfront to skip personal/external binary media while permitting legitimate UI/frontend verification assets.
- **Layer 2 — Host Tool-Call Guard (`SessionStart` + `PreToolUse` Hooks)**: Automatically grants **Timed (TTL)** or **Permanent** workspace passes at the start of engineering sessions, exempts UI sandboxes (`scratch`, `brain`, `.playwright-mcp`, `.svg`), and checks protected media paths and attempted policy changes before covered host tool calls.

## 🚀 Quick Start & One-Click Install

### 1. Clone the Repository
```bash
git clone https://github.com/zanex-dev/agent-blindfold.git
cd agent-blindfold
```

### 2. One-Click Global Install (Configurable Timed vs. Permanent Auto-Grant)

By default, the installer enables **Timed (`2h`)** automatic exemption at `SessionStart` (`~/.gemini/config/agent-blindfold.json`), installs the **Google Antigravity** native plugin (`~/.gemini/config/plugins/agent-blindfold`), and losslessly merges `SessionStart` + `PreToolUse` hooks into **Claude Code** (`~/.claude/settings.json` with `.bak` backup):

#### Windows (PowerShell)
```powershell
# Default: Timed 2h auto-exemption at session start
powershell -ExecutionPolicy Bypass -File .\install.ps1

# Optional: Permanent auto-exemption for engineering workspaces, or 'off' for manual-only
powershell -ExecutionPolicy Bypass -File .\install.ps1 -AutoGrant permanent
powershell -ExecutionPolicy Bypass -File .\install.ps1 -AutoGrant timed -DefaultTTL 4h
```

#### macOS / Linux (Bash)
```bash
chmod +x ./install.sh ./scripts/*.sh
./install.sh

# Optional: Permanent auto-exemption or custom TTL
./install.sh --auto-grant permanent
./install.sh --auto-grant timed --ttl 4h
```

### 3. One-Click Clean Uninstall
```powershell
# Windows
powershell -ExecutionPolicy Bypass -File .\install.ps1 -Uninstall
```
```bash
# macOS / Linux
./install.sh --uninstall
```

### 4. Live Toggle in Google Antigravity (Zero Restart)
Because `agent-blindfold` ships as a native Antigravity plugin bundle, you can temporarily pause or resume all hooks & rules live—without uninstalling or restarting the app—via **Customizations → Plugins → Agent Blindfold** (or via chat link `customization://agent-blindfold`) whenever debugging or updating the firewall itself.

> 💡 **Reading Tip**: Everything above the divider explains in plain English what this protects you from and how to install it. Below the divider are OS-level isolation details, architecture notes, and version changes. If any permission or OS term feels unfamiliar, just ask your AI assistant to explain it in plain English; AI coding agents and security reviewers can jump straight to the technical sections below.

---

## ✨ What's New in v1.2.0 (User-Scoped Grants & Fail-Closed Hardening)
Workspace grants now live in the current user's private store (`~/.gemini/config/agent-blindfold-grants/`) and use the canonical workspace path as identity. Issuing, renewing, or revoking a grant never modifies project files or Git metadata—cleanly supporting regular repositories, linked worktrees, and submodules without dirtying `git status`.

The Unix/Bash hooks require Python 3.9 or newer. They probe the active virtual environment, working executables on `PATH` (skipping empty WindowsApps alias stubs under Git Bash), and the Windows `py` launcher where available; a missing interpreter or malformed hook payload fails closed with a host-compatible blocking response.

**Upgrading existing workspaces from v1.1.x:** Legacy in-project `.allow_media` files are now ignored and left intact so untrusted repositories cannot ship pre-unlocked passes. Review each workspace path and use the local controller (`unlock.ps1` / `unlock.sh` / `blindfold-control.cmd`) to reissue any manual timed or permanent grants you want to keep. Default `timed` policy still renews at each eligible session start; set `off` to require manual approval for each new grant. Existing local grants can be revoked individually, and an invalid policy file pauses new automatic issuance rather than falling back to auto-grant. Status output displays the effective settings for the current process along with their sources.

---

## 🛡️ Architecture & Smart 4-Tier Defense

```mermaid
flowchart TD
    S["SessionStart Hook<br/>(session_start.ps1 / session_start.sh)"] --> S1{"Engineering Workspace?<br/>(Skips Vaults & Read-Only Chat)"}
    S1 -- "Yes" --> S2["Issues user-owned workspace grant<br/>(Timed Default 2h OR Permanent)<br/>in private user state"]

    A["Agent invokes Tool<br/>(read_file / Read / Write / MCP / run_command / Bash)"] --> T{"Anti-Tamper Guard:<br/>Touches .allow_media / policy / unlock.*?"}
    T -- "Yes (Mutation / Exec)" --> DENYT["🚫 HARD DENY<br/>(Blocks Agent Self-Unlock)"]
    T -- "No" --> C{"Touches Monitored Media?<br/>(.jpg/.png/.webp/.heic/.mp4/.mp3...)"}
    C -- "No (Code / Web https:// / Workspace .svg)" --> ALLOW["✅ ALLOW / Neutral Pass-Through"]
    C -- "Yes" --> D{"Tier 1: In Hard Personal Vault?<br/>(Pictures / Videos / Music / AppData<br/>or Root Desktop / Downloads / Documents)"}
    D -- "Yes" --> DENY1["🚫 HARD DENY<br/>(Permanently Locked)"]
    D -- "No" --> E0{"Tier 0: Engineering Sandbox?<br/>(scratch/&lt;app&gt; / active brain/&lt;id&gt; / .playwright-mcp)"}
    E0 -- "Yes (Symlink-Verified)" --> ALLOW
    E0 -- "No" --> E{"Tier 2: Inside a Dedicated<br/>Active Project Workspace?"}
    E -- "No (External Path / Sibling Leak)" --> DENY2["🚫 HARD DENY<br/>(External Directory Isolation)"]
    E -- "Yes" --> F{"Tier 3: Valid local workspace grant?<br/>(Permanent or Unexpired Timed TTL)"}
    F -- "No / Expired (Auto-Cleaned)" --> DENY3["🔒 DEFAULT DENY<br/>(Blocks Read & Shell Byte-Dump;<br/>Allows Safe Git Ops)"]
    F -- "Yes" --> ALLOW
```

### Monitored Media Extensions
- **Images**: `.jpg`, `.jpeg`, `.png`, `.gif`, `.webp`, `.bmp`, `.ico`, `.heic`, `.heif`, `.avif` *(Note: plain-text `.svg` vector icons inside project workspaces and engineering sandboxes are exempted so frontend UI development is never disrupted; `.svg` inside personal vaults remains blocked).*
- **Video**: `.mp4`, `.mkv`, `.avi`, `.mov`, `.webm`, `.flv`, `.wmv`
- **Audio**: `.mp3`, `.wav`, `.flac`, `.m4a`, `.ogg`, `.aac`

### Smart Four-Tier Policy
| Tier | Scope | Policy | Real-World Behavior |
| :--- | :--- | :--- | :--- |
| **Tier 1: Hard Personal Vaults** | `Pictures`, `Videos`, `Music`, `AppData`, plus root `Desktop`, `Downloads`, `Documents` | **Unconditional `deny`** | Permanently locked—even if `~/Downloads` itself is opened as a workspace or contains `.allow_media`. Evaluated **after** symlink/junction resolution. |
| **Tier 0: Engineering Sandboxes** | `~/.gemini/antigravity/scratch/<subproject>`, active `artifactDirectoryPath` (`brain/<current-id>`), `<workspace>/.playwright-mcp/` | **Auto-Exempt (`allow`)** | Keeps frontend/SVG/Playwright UI visual checks working seamlessly even when no Active Workspace is mounted, while blocking cross-session `.user_uploaded/` leaks. |
| **Tier 2: External Directories** | Any path outside your active dedicated project workspace (`workspacePaths` / `cwd`) | **Unconditional `deny`** | Blocks cross-drive snooping, `../` traversals, symlinks, and sibling files in parent folders. |
| **Tier 3: Dedicated Project Workspace** | Project assets inside a specific repo (including repos cloned under `~/Downloads/my-app` or `~/Desktop/my-app`) | **`SessionStart` Auto-Pass (`timed` / `permanent`) or Manual Pass** | Automatically receives a timed (`2h` default) or permanent local grant at session start (configurable to `off` for strict manual mode); expired passes auto-clean themselves. |

### Built-In Bypass & Anti-Tamper Hardening
- **Anti-Tamper Guard (Zero Self-Unlock)**: Intercepts `write_file`, `edit_file`, `Write`, `Edit`, `MultiEdit`, MCP write tools, and terminal commands (`run_command` / `Bash`) so AI Agents can **never** create, edit, forge, or delete local grants (`agent-blindfold-grants/`), legacy `.allow_media` markers, `agent-blindfold.json`, or run `unlock.ps1` / `unlock.sh`.
- **Shell / Terminal Guard (`run_command` & `Bash`)**: Blocks directory scans on `Pictures`/`Videos`/`Music`, blocks shell commands touching personal/external media, blocks command-chained `git` spoofing (`git status && base64 a.png`), and blocks content-encoding bypasses (`base64`, `certutil`, `xxd`, `PIL`, `cv2`, `ffmpeg`, `magick`, `tesseract`) on locked workspace media—without breaking `git status`, `git add`, or `git commit`.
- **MCP & URI Normalization**: Inspects nested `call_mcp_tool` arguments (`markitdown`, `filesystem`, `playwright`), decodes percent-encoded `file://` URIs (`%20`), strips NTFS `::$DATA` streams, resolves symlinks, and ignores public `https://` web URLs.
- **Zero Permission Hijacking on Claude Code**: Exits `0` with **empty `stdout`** when allowing a tool call or `SessionStart` event on Claude Code, deferring cleanly to Claude Code's native permission prompts.
- **Windows `cmd /c` Clean Stream**: Writes raw UTF-8 (no BOM) bytes directly to `stdout` and uses quote-free invocation so Windows `CreateProcess` never corrupts `protojson` with `\"` escaping.

---

## 🔓 Timed vs. Permanent Workspace Passes (`unlock` CLI & Controller)

You can switch global `SessionStart` policy or issue/revoke per-workspace passes at any time from your own terminal (or by double-clicking **`blindfold-control.cmd`** on Windows):

### Windows PowerShell (`scripts/unlock.ps1`)
```powershell
# Grant a 2-hour timed pass (expires automatically; stored in the user profile)
powershell -ExecutionPolicy Bypass -File .\scripts\unlock.ps1 -Mode timed -TTL 2h -Workspace C:\path\to\my-app

# Grant a permanent pass to a trusted frontend project
powershell -ExecutionPolicy Bypass -File .\scripts\unlock.ps1 -Mode permanent -Workspace C:\path\to\my-app

# Check current workspace pass & global SessionStart policy
powershell -ExecutionPolicy Bypass -File .\scripts\unlock.ps1 -Status -Workspace C:\path\to\my-app

# Revoke pass immediately (re-lock workspace)
powershell -ExecutionPolicy Bypass -File .\scripts\unlock.ps1 -Lock -Workspace C:\path\to\my-app

# Switch global SessionStart auto-grant policy (timed | permanent | off)
powershell -ExecutionPolicy Bypass -File .\scripts\unlock.ps1 -GlobalAutoGrant permanent
```

### macOS / Linux (`scripts/unlock.sh`)
```bash
./scripts/unlock.sh --timed 2h --workspace /path/to/my-app
./scripts/unlock.sh --permanent --workspace /path/to/my-app
./scripts/unlock.sh --status --workspace /path/to/my-app
./scripts/unlock.sh --lock --workspace /path/to/my-app
./scripts/unlock.sh --global-auto-grant permanent
```

### Rejection Message Language (`AGENT_BLINDFOLD_LANG`)
By default, block reasons are emitted in concise **English + Chinese** (`bilingual`). Customize via environment variable:
- `AGENT_BLINDFOLD_LANG=en` — English only
- `AGENT_BLINDFOLD_LANG=zh` — Simplified Chinese only
- `AGENT_BLINDFOLD_LANG=bilingual` — Default (`English | 中文`)

---

## 🧪 Running the Automated Test Suite

`agent-blindfold` ships with zero-dependency cross-platform end-to-end security, local grant store, and sandboxed installer test suites (`tests/run_tests.py` and `tests/test_local_grants.py`):

```bash
python tests/run_tests.py
python -m unittest discover -s tests -p test_local_grants.py -v
```

---

## 📂 Repository Structure

```text
agent-blindfold/
├── .github/workflows/
│   └── ci.yml                   # Multi-OS GitHub Actions CI (Windows, Ubuntu, macOS)
├── assets/
│   └── shinobu-banner.svg       # Project vector banner (Heart-Under-Blade)
├── docs/
│   └── v1.1-exemption-design.md # Historical v1.1 architecture & security specification
├── rules/
│   └── AGENTS.md                # Layer 1 soft prompt media-isolation rule (Antigravity Plugin)
├── scripts/
│   ├── grant_store.ps1          # Windows user-scoped grant store, canonical path & locking helpers
│   ├── grant_store.py           # Cross-platform Python user-scoped grant store & policy helpers
│   ├── guard.ps1                # Windows PowerShell PreToolUse firewall + Anti-Tamper Guard
│   ├── guard.py                 # Cross-platform Python PreToolUse firewall + Anti-Tamper Guard
│   ├── guard.sh                 # Unix Bash wrapper for guard.py with fail-closed fallback
│   ├── session_start.ps1        # Windows SessionStart auto-exemption hook (timed / permanent)
│   ├── session_start.py         # Cross-platform Python SessionStart auto-exemption hook
│   ├── session_start.sh         # Unix Bash wrapper for session_start.py
│   ├── unlock.ps1               # Windows pass issuer & global policy CLI / interactive wizard
│   ├── unlock.py                # Cross-platform Python pass issuer & global policy CLI
│   ├── unlock.sh                # Unix Bash wrapper for unlock.py
│   ├── claude_settings.py       # Surgical non-destructive Claude Code settings.json hook merger
│   └── python_runtime.sh        # Verified Python 3.9+ discovery helper (skips WindowsApps stubs)
├── tests/
│   ├── run_tests.py             # Cross-platform E2E security, SessionStart & installer test suite
│   └── test_local_grants.py     # User-scoped grant store, fail-closed & host integration tests
├── blindfold-control.cmd        # Windows one-click interactive exemption control launcher
├── .gitattributes               # Enforces LF on .sh/.py and CRLF on .ps1/.cmd across checkouts
├── hooks.json                   # Native Antigravity SessionStart + PreToolUse hook manifest
├── plugin.json                  # Native Antigravity plugin manifest
├── install.ps1                  # Windows idempotent installer & uninstaller
├── install.sh                   # macOS / Linux idempotent installer & uninstaller
├── SECURITY.md                  # Threat model & vulnerability reporting policy
├── CHANGELOG.md                 # Release history
├── CHANGELOG_zh.md              # Simplified Chinese release history
├── README.md                    # English documentation
├── README_zh.md                 # Simplified Chinese documentation
└── LICENSE                      # PolyForm Noncommercial License 1.0.0
```

---

## 📜 License

Except for third-party materials with their own notices, all other repository files (including runtime scripts, tests, and `assets/` artwork) use the [PolyForm Noncommercial License 1.0.0](./LICENSE) (`PolyForm-Noncommercial-1.0.0`, Noncommercial Source-Available). Noncommercial use is permitted under its terms; uses outside its Permitted Purpose require prior written authorization from zanex-dev.

`Required Notice: Copyright (c) 2026 zanex-dev (https://github.com/zanex-dev) | Source: https://github.com/zanex-dev/agent-blindfold. Licensed under PolyForm Noncommercial License 1.0.0. For PolyForm Noncommercial License 1.0.0 materials only, uses outside its Permitted Purpose require prior written authorization from zanex-dev.`

**Contributions**: Issues and discussions are welcome; without a prior written contributor license agreement granting `zanex-dev` commercial dual-licensing rights, external code pull requests are not merged and external copyrightable patches or contributions submitted via Issues, Discussions, or other channels are not incorporated (factual feedback may be independently re-implemented).
