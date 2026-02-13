# GitHub Profile Optimizer - Claude Code Plugin

<version>v1.0 | 2025-02</version>

## Overview

Claude Code plugin for optimizing GitHub profile READMEs. Analyzes GitHub activity, generates optimized profiles, and audits existing ones.

## Commands

| Command | Description |
|---------|-------------|
| `/profile:optimize` | Generate an optimized GitHub profile README |
| `/profile:analyze` | Deep analysis of GitHub profile without generation |
| `/profile:audit` | Audit existing README for issues and improvements |

## Agents

| Agent | Description |
|-------|-------------|
| `profile-reviewer` | Reviews profile READMEs for quality and branding |

## Data Sources

The plugin supports three data collection modes:

1. **GitHub Analysis** - Uses `gh` CLI to fetch user data, repos, and activity
2. **Documentation Upload** - User provides CV, LinkedIn export, or portfolio
3. **Interactive Questions** - Guided interview to collect profile information

## Templates

- `minimal.md` - Clean, focused, no animations
- `professional.md` - Balanced visuals and content
- `creative.md` - Animations, badges, personality-forward (TODO)
- `technical.md` - OSS-focused, code-centric (TODO)

## Knowledge Base

- `knowledge/profile-patterns.md` - Best practices and patterns

## Multilingual Support

Commands detect or ask for language preference and adapt:
- English: Professional, action-oriented
- French: Professional but warm
- Other: Cultural adaptation

## External Services

### Recommended ✅
- skillicons.dev (tech stack icons)
- shields.io (custom badges)
- komarev.com (visitor counter)
- streak-stats.demolab.com (streak stats)
- github-profile-summary-cards (self-hosted stats)

### Avoid ❌
- profile-counter.glitch.me (unreliable)
- github-readme-stats.vercel.app (rate limited)
- github-readme-streak-stats.herokuapp.com (deprecated)

## Generated Workflows

When generating profiles with stats/animations, the plugin creates:
- `.github/workflows/generate-snake.yml` - Contribution snake
- `.github/workflows/profile-summary-cards.yml` - Stats cards

All workflows include `permissions: contents: write`.

## Usage Examples

```bash
# Optimize your own profile
/profile:optimize

# Analyze any GitHub user
/profile:analyze octocat

# Audit a local README
/profile:audit ./README.md
```

## Installation

```bash
# Clone to Claude Code plugins directory
git clone https://github.com/BULDEE/github-profile-optimizer ~/.claude/plugins/github-profile-optimizer

# Or symlink for development
ln -s ~/Dev/github-profile-optimizer ~/.claude/plugins/github-profile-optimizer
```
