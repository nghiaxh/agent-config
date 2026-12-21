# Agent Config

Centralized configuration, global instructions, and custom skills for coding
agents: **Antigravity**, **Codex**, and **OpenCode**.

Clone this repository into the system temp folder, copy the needed files to
each agent's global config directory, then remove the temp folder. Never commit
secrets, tokens, or machine-local state.

## Structure

```text
agent-config/
├── AGENTS.md                   # Single source of truth for global instructions
├── antigravity/
│   └── skills.json             # Registers ~/.agents/skills for Antigravity
├── codex/
│   └── config.toml             # Clean template for Codex CLI
├── opencode/
│   ├── opencode.jsonc          # OpenCode server and project config
│   └── cli.json                # OpenCode terminal client preferences
├── skills/                     # Custom skills (copied into ~/.agents/skills)
│   ├── agent-team-orchestration/
│   ├── calm-debug/
│   ├── dev-feedback-widget/
│   ├── dogfood-verify/
│   ├── handoff/
│   ├── session-retro/
│   └── spec-clarify/
└── rules/                      # Optional custom rules and workflows
```

## Target Paths

| Source in repo | Destination on machine | Agent |
| --- | --- | --- |
| `AGENTS.md` | `~/.gemini/config/AGENTS.md` | Antigravity |
| `antigravity/skills.json` | `~/.gemini/config/skills.json` | Antigravity |
| `AGENTS.md` | `~/.codex/AGENTS.md` | Codex |
| `codex/config.toml` | `~/.codex/config.toml` | Codex |
| `AGENTS.md` | `~/.config/opencode/AGENTS.md` | OpenCode |
| `opencode/opencode.jsonc` | `~/.config/opencode/opencode.jsonc` | OpenCode |
| `opencode/cli.json` | `~/.config/opencode/cli.json` | OpenCode |
| `skills/<name>/` | `~/.agents/skills/<name>/` | Shared (all 3 agents) |

## Setup

### 1. Clone the repository into temp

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

# Codex (clean template; merge manually if you already have local settings)
Copy-Item .\codex\config.toml $HOME\.codex\config.toml -Force

# OpenCode
Copy-Item .\opencode\opencode.jsonc $HOME\.config\opencode\opencode.jsonc -Force
Copy-Item .\opencode\cli.json $HOME\.config\opencode\cli.json -Force
```

Bash:

```bash
# Antigravity (registers ~/.agents/skills)
cp ./antigravity/skills.json ~/.gemini/config/skills.json

# Codex (clean template; merge manually if you already have local settings)
cp ./codex/config.toml ~/.codex/config.toml

# OpenCode
cp ./opencode/opencode.jsonc ~/.config/opencode/opencode.jsonc
cp ./opencode/cli.json ~/.config/opencode/cli.json
```

### 4. Copy custom skills to `~/.agents/skills`

All three agents read `~/.agents/skills` (Antigravity via
`~/.gemini/config/skills.json`, Codex and OpenCode natively).

PowerShell:

```powershell
New-Item -ItemType Directory -Force $HOME\.agents\skills | Out-Null
Copy-Item .\skills\* $HOME\.agents\skills\ -Recurse -Force
```

Bash:

```bash
mkdir -p ~/.agents/skills
cp -R ./skills/* ~/.agents/skills/
```

### 5. Clean up the temp folder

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

## Custom Skills

| Skill | Purpose |
| --- | --- |
| `spec-clarify` | Translate plain ideas into technical requirements, restate scope, and clarify gaps before coding. |
| `agent-team-orchestration` | Assign specialized agent roles, match reasoning depth to complexity, parallelize independent tasks, and run multi-agent trade-off research. |
| `calm-debug` | Pause reactive edits, trace root causes, recover from repeated failed fixes, and verify minimal changes. |
| `dev-feedback-widget` | Build a dev-only feedback button that captures screenshots, state, console logs, and actions with secret redaction. |
| `dogfood-verify` | Exercise critical user journeys via browser or computer-use tools, fix issues, and re-verify the same flows. |
| `session-retro` | Run an honest session retrospective to improve requirements, delegation, and feedback. |
| `handoff` | Generate a structured handoff document so a new session can resume without losing context. |

## Third-Party Shared Skills

Not tracked in this repo. Install globally into `~/.agents/skills`:

```powershell
npx skills add mattpocock/skills -s code-review -g -y
npx skills add mattpocock/skills -s codebase-design -g -y
npx skills add mattpocock/skills -s tdd -g -y
npx skills add emilkowalski/skills -s emil-design-eng -g -y
```

### Impeccable

Design skill suite for coding agents
([pbakaus/impeccable](https://github.com/pbakaus/impeccable)). Install once
into `~/.agents/skills` using the `codex` provider so all agents share one copy:

```powershell
npx impeccable install --providers=codex --scope=global --no-hooks -y
npx impeccable telemetry off
```

```bash
npx impeccable install --providers=codex --scope=global --no-hooks -y
npx impeccable telemetry off
```

Reload your agent, then run `init` from the skill in a project to write
`PRODUCT.md`. Run `npx impeccable update` to refresh the install.

## Update

To refresh configs on a machine, re-run the Setup steps above from a fresh temp
clone.

To edit this repository, clone it into a working folder, copy the changed
files to their target paths, then commit (following the Git format in
`AGENTS.md`) and push:

```powershell
git push
```
