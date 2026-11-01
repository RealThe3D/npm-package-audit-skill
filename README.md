# NPM Package Audit Skill

A portable [Agent Skills](https://agentskills.io) skill that checks whether a JavaScript or TypeScript package follows selected [JSR scoring standards](https://jsr.io/docs/scoring), including documentation, types, runtime compatibility, and publishing provenance.

## Install

This repository contains one skill at `.claude/skills/npm-package-audit/SKILL.md`. The commands below assume you have cloned the repository and are running commands from its root. Replace `/path/to/project` with your target project's path. Use PowerShell on Windows, or Bash on macOS/Linux. The destination must contain `npm-package-audit/SKILL.md`.

Clone the repository and enter its root:

macOS / Linux (Bash):

```bash
git clone https://github.com/RealThe3D/npm-package-audit-skill.git
cd npm-package-audit-skill
```

Windows (PowerShell):

```powershell
git clone https://github.com/RealThe3D/npm-package-audit-skill.git
Set-Location npm-package-audit-skill
```

### Claude Code

Project-level — available to Claude Code in the target project:

macOS / Linux (Bash):

```bash
mkdir -p /path/to/project/.claude/skills
cp -R .claude/skills/npm-package-audit /path/to/project/.claude/skills/
```

Windows (PowerShell):

```powershell
$destination = Join-Path '/path/to/project' '.claude/skills'
New-Item -ItemType Directory -Force -Path $destination | Out-Null
Copy-Item -Recurse .claude/skills/npm-package-audit $destination
```

User-level — available across your projects:

macOS / Linux (Bash):

```bash
mkdir -p ~/.claude/skills
cp -R .claude/skills/npm-package-audit ~/.claude/skills/
```

Windows (PowerShell):

```powershell
$destination = Join-Path $HOME '.claude/skills'
New-Item -ItemType Directory -Force -Path $destination | Out-Null
Copy-Item -Recurse .claude/skills/npm-package-audit $destination
```

### Codex

Project-level — available to Codex in the target project:

macOS / Linux (Bash):

```bash
mkdir -p /path/to/project/.agents/skills
cp -R .claude/skills/npm-package-audit /path/to/project/.agents/skills/
```

Windows (PowerShell):

```powershell
$destination = Join-Path '/path/to/project' '.agents/skills'
New-Item -ItemType Directory -Force -Path $destination | Out-Null
Copy-Item -Recurse .claude/skills/npm-package-audit $destination
```

User-level — available across your projects:

macOS / Linux (Bash):

```bash
mkdir -p ~/.agents/skills
cp -R .claude/skills/npm-package-audit ~/.agents/skills/
```

Windows (PowerShell):

```powershell
$destination = Join-Path $HOME '.agents/skills'
New-Item -ItemType Directory -Force -Path $destination | Out-Null
Copy-Item -Recurse .claude/skills/npm-package-audit $destination
```

### Hermes Agent

Project-level — keep the skill in the target project at `.hermes/skills/npm-package-audit/SKILL.md`:

macOS / Linux (Bash):

```bash
mkdir -p /path/to/project/.hermes/skills
cp -R .claude/skills/npm-package-audit /path/to/project/.hermes/skills/
```

Windows (PowerShell):

```powershell
$destination = Join-Path '/path/to/project' '.hermes/skills'
New-Item -ItemType Directory -Force -Path $destination | Out-Null
Copy-Item -Recurse .claude/skills/npm-package-audit $destination
```

User-level — available in your default Hermes profile:

macOS / Linux (Bash):

```bash
mkdir -p ~/.hermes/skills
cp -R .claude/skills/npm-package-audit ~/.hermes/skills/
```

Windows (PowerShell):

```powershell
$destination = Join-Path $env:LOCALAPPDATA 'hermes/skills'
New-Item -ItemType Directory -Force -Path $destination | Out-Null
Copy-Item -Recurse .claude/skills/npm-package-audit $destination
```

For a named profile, install into that profile's own `skills` directory instead. Start a new Hermes session after installing so it discovers the skill. Invoke it with `/npm-package-audit` or ask Hermes to use it.

### OpenCode

Project-level — available to OpenCode in the target project:

macOS / Linux (Bash):

```bash
mkdir -p /path/to/project/.opencode/skills
cp -R .claude/skills/npm-package-audit /path/to/project/.opencode/skills/
```

Windows (PowerShell):

```powershell
$destination = Join-Path '/path/to/project' '.opencode/skills'
New-Item -ItemType Directory -Force -Path $destination | Out-Null
Copy-Item -Recurse .claude/skills/npm-package-audit $destination
```

User-level — available across your projects:

macOS / Linux (Bash):

```bash
mkdir -p ~/.config/opencode/skills
cp -R .claude/skills/npm-package-audit ~/.config/opencode/skills/
```

Windows (PowerShell):

```powershell
$destination = Join-Path $env:USERPROFILE '.config/opencode/skills'
New-Item -ItemType Directory -Force -Path $destination | Out-Null
Copy-Item -Recurse .claude/skills/npm-package-audit $destination
```

OpenCode also discovers Claude-compatible `.claude/skills/` and shared `.agents/skills/` directories. To share one installed copy with OpenCode, install it using the corresponding Claude Code or Codex instructions instead. Avoid duplicate copies of this skill in directories OpenCode scans.

## Use

Ask the agent to check whether the current JavaScript or TypeScript package is compliant with the skill's JSR-based checklist. The skill checks for a usage example in the README, source symbol documentation, explicit types on exports, package description, supported runtimes, and a CI/CD publishing workflow with provenance. It returns a Markdown table of results and, where relevant, suggested fixes.

## Requirements and scope

Run the skill from a JavaScript or TypeScript project. Its checklist uses selected JSR scoring criteria as guidance; it is not an official JSR certification or a guarantee that a package will receive a particular score. The skill is an instruction file and does not install dependencies or change the audited package by itself.

## License

This project is licensed under the GNU General Public License, version 3 or (at your option) any later version. See [LICENSE](LICENSE).
