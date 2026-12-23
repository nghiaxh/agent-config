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
│   ├── git-commit/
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

### Agent Setup Prompt

Paste this prompt into an agent to set up the current machine automatically:

```text
Set up my coding agent config from https://github.com/nghiaxh/agent-config.git following README.md:

1. Inspect the machine first. Never read secret or auth files (such as `.env`, `auth.json`, `mcp_config.json`, or existing `~/.codex/config.toml` contents).
2. If the repo is already cloned in the workspace, copy from it. Otherwise clone `--depth 1` into a temp folder and delete that temp folder when done.
3. Copy files directly (no symlinks):
   - `AGENTS.md` -> `~/.gemini/config/AGENTS.md`, `~/.codex/AGENTS.md`, `~/.config/opencode/AGENTS.md`
   - `antigravity/skills.json` -> `~/.gemini/config/skills.json`
   - `opencode/opencode.jsonc` -> `~/.config/opencode/opencode.jsonc`
   - `opencode/cli.json` -> `~/.config/opencode/cli.json`
   - `skills/*` -> `~/.agents/skills/`
4. Do not overwrite an existing `~/.codex/config.toml` (only copy `codex/config.toml` if missing). Preserve existing skills in `~/.agents/skills/` and existing files in `~/.config/opencode/` (such as `tui.json` and `plugins/`).
5. Install shared third-party skills globally into `~/.agents/skills`:
   - `npx -y skills add nextlevelbuilder/ui-ux-pro-max-skill -s ui-ux-pro-max -g -y`
   - `npx -y skills add anthropics/skills -s frontend-design -g -y`
   - `npx -y skills add vercel-labs/agent-skills -s web-design-guidelines -g -y`
   - `npx -y skills add addyosmani/agent-skills -g -y`
   - `npx -y skills add microsoft/playwright-cli -g -y`
6. Verify SHA256 hashes of all copied files match the repo, confirm no symlinks were created, validate the JSON config files, and list `~/.agents/skills/`. Report what was copied, preserved, skipped, and remind me to reload the agents.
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
`~/.gemini/config/skills.json`, Codex and OpenCode natively). Copying adds or
updates the repo skills without deleting other skills already in that folder.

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

### 5. Install shared third-party skills

Install these vetted skills globally into `~/.agents/skills` so all three
agents share one copy.

PowerShell:

```powershell
npx -y skills add nextlevelbuilder/ui-ux-pro-max-skill -s ui-ux-pro-max -g -y
npx -y skills add anthropics/skills -s frontend-design -g -y
npx -y skills add vercel-labs/agent-skills -s web-design-guidelines -g -y
npx -y skills add addyosmani/agent-skills -g -y
npx -y skills add microsoft/playwright-cli -g -y
```

Bash:

```bash
npx -y skills add nextlevelbuilder/ui-ux-pro-max-skill -s ui-ux-pro-max -g -y
npx -y skills add anthropics/skills -s frontend-design -g -y
npx -y skills add vercel-labs/agent-skills -s web-design-guidelines -g -y
npx -y skills add addyosmani/agent-skills -g -y
npx -y skills add microsoft/playwright-cli -g -y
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

## Custom Skills

| Skill | Purpose |
| --- | --- |
| `spec-clarify` | Translate plain ideas into technical requirements, restate scope, and clarify gaps before coding. |
| `agent-team-orchestration` | Assign specialized agent roles, match reasoning depth to complexity, parallelize independent tasks, and run multi-agent trade-off research. |
| `calm-debug` | Pause reactive edits, trace root causes, recover from repeated failed fixes, and verify minimal changes. |
| `dev-feedback-widget` | Build a dev-only feedback button that captures screenshots, state, console logs, and actions with secret redaction. |
| `dogfood-verify` | Exercise critical user journeys via browser or computer-use tools, fix issues, and re-verify the same flows. |
| `git-commit` | Write concise Conventional Commit messages, group changes by type, and check staged diffs before committing. |
| `session-retro` | Run an honest session retrospective to improve requirements, delegation, and feedback. |
| `handoff` | Generate a structured handoff document so a new session can resume without losing context. |

## Shared Third-Party Skills

Not tracked in this repo. Installed globally into `~/.agents/skills` in
[Step 5](#5-install-shared-third-party-skills) above:

| Skill | Source | Purpose |
| --- | --- | --- |
| `ui-ux-pro-max` | `nextlevelbuilder/ui-ux-pro-max-skill` | Full-stack UI/UX patterns, styles, palettes, and component guidance. |
| `frontend-design` | `anthropics/skills` | Deliberate visual direction, typography, layout, and motion guidelines. |
| `web-design-guidelines` | `vercel-labs/agent-skills` | UI audit rules for accessibility, semantics, spacing, and contrast. |
| `agent-skills` | `addyosmani/agent-skills` | Engineering workflows for planning, building, review, and security hardening. |
| `playwright-cli` | `microsoft/playwright-cli` | Browser automation and E2E testing. Do not commit saved session state files. |

## Update

To refresh configs on a machine, re-run the Setup steps above from a fresh temp
clone.

To edit this repository, clone it into a working folder, copy the changed
files to their target paths, then commit (following the Git format in
`AGENTS.md`) and push:

```powershell
git push
```
