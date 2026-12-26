# Agent Config

Centralized configuration, global instructions, and plugin setup for coding
agents: **Antigravity**, **Codex**, and **OpenCode**.

Uses [`obra/superpowers`](https://github.com/obra/superpowers) for agent
workflows/skills and [`mksglu/context-mode`](https://github.com/mksglu/context-mode)
for context-window optimization (MCP + hooks).

Clone this repository into the system temp folder, copy the needed files to
each agent's global config directory, install plugins, then remove the temp
folder. Never commit secrets, tokens, or machine-local state.

## Prerequisites

- **Node.js `>= 24.15.0`** (required by `context-mode` for built-in `node:sqlite`)
- **Git for Windows** (required on Windows by `context-mode` for Git Bash execution)

## Structure

```text
agent-config/
├── AGENTS.md                   # Single source of truth for global instructions
├── antigravity/
│   └── skills.json             # Registers ~/.agents/skills for Antigravity
├── codex/
│   └── config.toml             # Clean template for Codex CLI
├── opencode/
│   ├── opencode.jsonc          # OpenCode config (includes obra/superpowers plugin)
│   └── cli.json                # OpenCode terminal client preferences
└── rules/                      # Optional custom rules and workflows
```

## Target Paths

| Source in repo | Destination on machine | Agent |
| --- | --- | --- |
| `AGENTS.md` | `~/.gemini/config/AGENTS.md` | Antigravity |
| `antigravity/skills.json` | `~/.gemini/config/skills.json` | Antigravity |
| `AGENTS.md` | `~/.codex/AGENTS.md` | Codex (+ superpowers bootstrap block) |
| `codex/config.toml` | `~/.codex/config.toml` | Codex |
| `AGENTS.md` | `~/.config/opencode/AGENTS.md` | OpenCode |
| `opencode/opencode.jsonc` | `~/.config/opencode/opencode.jsonc` | OpenCode |
| `opencode/cli.json` | `~/.config/opencode/cli.json` | OpenCode |

## Setup

### Agent Setup Prompt

Paste this prompt into an agent to set up the current machine automatically:

```text
Set up my coding agent config from https://github.com/nghiaxh/agent-config.git following README.md:

1. Inspect the machine first (verify Node.js >= 24.15.0 and Git for Windows on Windows). Never read secret or auth files (such as `.env`, `auth.json`, `mcp_config.json`, or existing `~/.codex/config.toml` contents).
2. If the repo is already cloned in the workspace, copy from it. Otherwise clone `--depth 1` into a temp folder and delete that temp folder when done.
3. Copy files directly (no symlinks):
   - `AGENTS.md` -> `~/.gemini/config/AGENTS.md`, `~/.codex/AGENTS.md`, `~/.config/opencode/AGENTS.md`
   - `antigravity/skills.json` -> `~/.gemini/config/skills.json`
   - `opencode/opencode.jsonc` -> `~/.config/opencode/opencode.jsonc`
   - `opencode/cli.json` -> `~/.config/opencode/cli.json`
   - Do not overwrite an existing `~/.codex/config.toml` (only copy `codex/config.toml` if missing). Preserve existing files in `~/.config/opencode/` (such as `tui.json` and `plugins/`).
4. Install `obra/superpowers` for all 3 agents:
   - Antigravity: `agy plugin install https://github.com/obra/superpowers`
   - Codex: clone `https://github.com/obra/superpowers.git` into `~/.codex/superpowers`, create `~/.codex/skills`, and append the Superpowers bootstrap block from README.md to `~/.codex/AGENTS.md`.
   - OpenCode: already configured via `opencode/opencode.jsonc`.
5. Install `mksglu/context-mode` for all 3 agents:
   - `npm i -g context-mode`
   - Antigravity: `context-mode setup --agents antigravity`
   - Codex: `codex plugin marketplace add mksglu/context-mode`, `codex plugin add context-mode@context-mode`, `context-mode setup --agents codex`
   - OpenCode: `opencode plugin add context-mode` (or `context-mode setup --agents opencode`)
6. Verify copied files match the repo (except `~/.codex/AGENTS.md` which has the appended bootstrap block), confirm no symlinks were created, validate JSON configs, and run `context-mode doctor`. Report what was copied, installed, preserved, or skipped, and remind me to reload the agents and test `"Do you have superpowers?"`.
```

### 1. Clone the repository into temp

Skip this step if the repository is already cloned locally (just `cd` into it).
Keep all setup steps in the same shell session so `$tmp` stays set.

PowerShell:

```powershell
$tmp = Join-Path ([System.IO.Path]::GetTempPath()) "agent-config-$([guid]::NewGuid().ToString('N'))"
git clone --depth 1 https://github.com/nghiaxh/agent-config.git $tmp
Set-Location $tmp
```

Bash:

```bash
tmp="$(mktemp -d)"
git clone --depth 1 https://github.com/nghiaxh/agent-config.git "$tmp"
cd "$tmp"
```

### 2. Copy global instructions (`AGENTS.md`)

Back up any existing instruction files first. Re-run after editing `AGENTS.md`.

PowerShell:

```powershell
New-Item -ItemType Directory -Force $HOME\.gemini\config, $HOME\.codex, $HOME\.config\opencode | Out-Null
Copy-Item .\AGENTS.md $HOME\.gemini\config\AGENTS.md -Force
Copy-Item .\AGENTS.md $HOME\.codex\AGENTS.md -Force
Copy-Item .\AGENTS.md $HOME\.config\opencode\AGENTS.md -Force
```

Bash:

```bash
mkdir -p ~/.gemini/config ~/.codex ~/.config/opencode
cp ./AGENTS.md ~/.gemini/config/AGENTS.md
cp ./AGENTS.md ~/.codex/AGENTS.md
cp ./AGENTS.md ~/.config/opencode/AGENTS.md
```

### 3. Copy tool-specific configs

Back up your existing `~/.codex/config.toml` before copying if you already have
local settings or project trust entries.

PowerShell:

```powershell
# Antigravity (registers ~/.agents/skills)
Copy-Item .\antigravity\skills.json $HOME\.gemini\config\skills.json -Force

# Codex (clean template; only copy if missing or merge manually)
if (-not (Test-Path $HOME\.codex\config.toml)) {
  Copy-Item .\codex\config.toml $HOME\.codex\config.toml
}

# OpenCode
Copy-Item .\opencode\opencode.jsonc $HOME\.config\opencode\opencode.jsonc -Force
Copy-Item .\opencode\cli.json $HOME\.config\opencode\cli.json -Force
```

Bash:

```bash
# Antigravity (registers ~/.agents/skills)
cp ./antigravity/skills.json ~/.gemini/config/skills.json

# Codex (clean template; only copy if missing or merge manually)
[ -f ~/.codex/config.toml ] || cp ./codex/config.toml ~/.codex/config.toml

# OpenCode
cp ./opencode/opencode.jsonc ~/.config/opencode/opencode.jsonc
cp ./opencode/cli.json ~/.config/opencode/cli.json
```

### 4. Install `obra/superpowers`

OpenCode loads `superpowers` automatically from `opencode/opencode.jsonc`.
Install for Antigravity and Codex:

PowerShell:

```powershell
# Antigravity
agy plugin install https://github.com/obra/superpowers

# Codex
if (-not (Test-Path $HOME\.codex\superpowers)) {
  git clone https://github.com/obra/superpowers.git $HOME\.codex\superpowers
}
New-Item -ItemType Directory -Force $HOME\.codex\skills | Out-Null
Add-Content -Path $HOME\.codex\AGENTS.md -Value @"

## Superpowers System
<EXTREMELY_IMPORTANT>
You have superpowers. Superpowers teach you new skills and capabilities.
RIGHT NOW run: `~/.codex/superpowers/.codex/superpowers-codex bootstrap` and follow the instructions it returns.
</EXTREMELY_IMPORTANT>
"@
```

Bash:

```bash
# Antigravity
agy plugin install https://github.com/obra/superpowers

# Codex
[ -d ~/.codex/superpowers ] || git clone https://github.com/obra/superpowers.git ~/.codex/superpowers
mkdir -p ~/.codex/skills
cat <<'EOF' >> ~/.codex/AGENTS.md

## Superpowers System
<EXTREMELY_IMPORTANT>
You have superpowers. Superpowers teach you new skills and capabilities.
RIGHT NOW run: `~/.codex/superpowers/.codex/superpowers-codex bootstrap` and follow the instructions it returns.
</EXTREMELY_IMPORTANT>
EOF
```

### 5. Install `mksglu/context-mode`

Run `context-mode setup --print <agent>` first if you want to inspect the exact
files it will modify.

PowerShell:

```powershell
npm i -g context-mode

# Antigravity
context-mode setup --agents antigravity

# Codex
codex plugin marketplace add mksglu/context-mode
codex plugin add context-mode@context-mode
context-mode setup --agents codex

# OpenCode
opencode plugin add context-mode
```

Bash:

```bash
npm i -g context-mode

# Antigravity
context-mode setup --agents antigravity

# Codex
codex plugin marketplace add mksglu/context-mode
codex plugin add context-mode@context-mode
context-mode setup --agents codex

# OpenCode
opencode plugin add context-mode
```

Verify installation:

```powershell
context-mode doctor
```

### 6. Clean up the temp folder

Leave `$tmp` before deleting it so the shell does not lock or sit inside a
removed directory.

PowerShell:

```powershell
Set-Location $HOME
Remove-Item -LiteralPath $tmp -Recurse -Force
```

Bash:

```bash
cd ~
rm -rf -- "$tmp"
```

## Plugins & MCP

Not tracked in this repo. Installed in Steps 4 and 5 above:

| Tool | Source | Purpose |
| --- | --- | --- |
| `superpowers` | `obra/superpowers` | Structured agentic workflows: brainstorming, spec-writing, TDD, planning, and subagent execution. |
| `context-mode` | `mksglu/context-mode` | Local MCP server + hooks + SQLite FTS5 index (`~/.context-mode`) to keep heavy tool output out of context windows. |

## Update

To refresh configs on a machine, re-run the Setup steps above from a fresh temp
clone.

To edit this repository, clone it into a working folder, copy the changed
files to their target paths, then commit (following the Git format in
`AGENTS.md`) and push:

```powershell
git push
```
