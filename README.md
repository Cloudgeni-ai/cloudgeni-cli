# Cloudgeni CLI

Command-line interface for [Cloudgeni](https://cloudgeni.ai).

## Installation

```bash
curl -fsSL https://github.com/Cloudgeni-ai/cloudgeni-cli/releases/latest/download/install.sh | bash
```

Or with Homebrew:

```bash
brew install Cloudgeni-ai/tap/cloudgeni
```

## Usage

```bash
cloudgeni --help
cloudgeni auth login
```

## Commands

- `cloudgeni auth` - Authentication commands
- `cloudgeni context` - Set default org/workspace for subsequent commands
- `cloudgeni config` - Manage CLI configuration
- `cloudgeni org` - Organization commands
- `cloudgeni integration` - Manage cloud and git integrations
- `cloudgeni repo` - Repository commands
- `cloudgeni cloud` - Cloud resources and scans
- `cloudgeni drift` - Manage infrastructure drift scanning
- `cloudgeni agent` - Run and manage Cloudgeni background agents
- `cloudgeni policy` - Manage policies
- `cloudgeni upgrade` - Upgrade to latest version

Run `cloudgeni <command> --help` for the full list of subcommands and flags.

## Agent skills (Claude Code, Codex)

This repository ships an [agent skill](https://code.claude.com/docs/en/skills) that teaches coding agents how to drive the Cloudgeni CLI — see [`skills/cloudgeni-cli/`](skills/cloudgeni-cli/).

### Claude Code

Install via the plugin marketplace:

```
/plugin marketplace add Cloudgeni-ai/cloudgeni-cli
/plugin install cloudgeni-cli@cloudgeni
```

Or copy the skill directly into a project (`.claude/skills/`) or your user scope (`~/.claude/skills/`):

```bash
git clone --depth 1 https://github.com/Cloudgeni-ai/cloudgeni-cli /tmp/cloudgeni-cli-skill
mkdir -p ~/.claude/skills
cp -r /tmp/cloudgeni-cli-skill/skills/cloudgeni-cli ~/.claude/skills/
```

### Codex

Copy the skill into `~/.codex/skills/` (user scope) or `.codex/skills/` (project scope):

```bash
git clone --depth 1 https://github.com/Cloudgeni-ai/cloudgeni-cli /tmp/cloudgeni-cli-skill
mkdir -p ~/.codex/skills
cp -r /tmp/cloudgeni-cli-skill/skills/cloudgeni-cli ~/.codex/skills/
```

Codex picks the skill up automatically when a task matches its description, or invoke it explicitly with `$cloudgeni-cli`.
