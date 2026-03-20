# open-source-launch

Everything you need to take a repository public: foundation files, CI/CD pipelines, community infrastructure, a documentation site scaffold, and a launch checklist covering registries, social platforms, and awesome-lists.

![License](https://img.shields.io/badge/license-MIT-blue) ![Agent Compatible](https://img.shields.io/badge/agents-Claude%20Code%20%7C%20Cursor%20%7C%20Codex%20%7C%20Gemini%20CLI%20%7C%20Copilot-green)

## What It Does

Launching an open-source project correctly requires far more than pushing code to GitHub — missing a LICENSE means the code is legally unusable, a weak README means visitors leave in 10 seconds, and no CI means contributors can't trust the codebase. This skill walks an agent through every layer of a production-grade open-source setup: foundation files (README, LICENSE, CONTRIBUTING, CODE_OF_CONDUCT, SECURITY, CHANGELOG), structured issue and PR templates, GitHub Actions workflows for lint/test/build/release/CodeQL, dependency management with Renovate, and community infrastructure including Discussions, All Contributors, and Good First Issues. It also covers documentation site selection using the Diataxis framework and provides a three-phase launch checklist (pre-launch, launch day, post-launch) with platform-specific post templates ready to adapt.

## When to Use This

- You are preparing a private or internal repository for its first public release.
- You need to add standard community health files (CONTRIBUTING, CODE_OF_CONDUCT, SECURITY) to an existing repo.
- You want to set up release automation (semantic-release or Changesets) driven by conventional commits.
- You are setting up CI/CD from scratch and need lint, test, build, and CodeQL workflows with least-privilege permissions.
- You are planning a launch and need a sequenced checklist covering Hacker News, Reddit, Twitter/X, dev.to, and awesome-lists.
- You want to establish contributor infrastructure (Good First Issues, All Contributors, Discussions categories, stale-issue automation) before the first external PR arrives.

## Key Features

- Full templates for all six foundation files with reasoning behind every structural decision
- YAML-structured GitHub issue templates (bug report, feature request) and a PR template with a conventional-commit checklist
- GitHub Actions workflows for CI (parallel lint/test/build), auto-labeling, CodeQL scanning, and release automation
- Two release automation strategies: semantic-release (zero-touch) and Changesets (human-approved), plus PyPI and crates.io publishing
- Renovate configuration for grouped, weekly dependency updates with vulnerability alerts
- Docs site framework comparison (Docusaurus, VitePress, Nextra, mdBook) with Diataxis content structure
- Ready-to-adapt launch post templates for Hacker News, Reddit, Twitter/X threads, and dev.to articles
- Anti-patterns section covering the most common launch failures across repository setup, CI/CD, community, and launch timing

## Quick Start

### Install (copy to your agent's skills directory)

```bash
# Claude Code
cp -r ~/Claude\ Code\ Skills/open-source-launch ~/.claude/skills/

# Or symlink for auto-updates
ln -s ~/Claude\ Code\ Skills/open-source-launch ~/.claude/skills/open-source-launch
```

### For other agents

```bash
# Cursor
cp -r ~/Claude\ Code\ Skills/open-source-launch .cursor/skills/

# Codex CLI
cp -r ~/Claude\ Code\ Skills/open-source-launch .codex/skills/

# Gemini CLI
cp -r ~/Claude\ Code\ Skills/open-source-launch .gemini/skills/
```

## Usage Examples

```
Set up this repo for open-source launch. Add all foundation files, GitHub issue templates, a CI workflow with lint, test, and build jobs, CodeQL scanning, and a FUNDING.yml.
```

```
Add a SECURITY.md with a 90-day coordinated disclosure policy and a supported-versions table, then set up GitHub's private vulnerability reporting link in the issue template config.
```

```
Configure semantic-release for this Node.js project. Set up the GitHub Actions workflow, .releaserc.json, and explain what conventional commit types trigger each version bump.
```

```
Generate a complete launch checklist for next Tuesday's release. Include pre-launch tasks, the Hacker News Show HN post draft, and the post-launch awesome-list submission steps.
```

```
Create Good First Issues for this project. Each issue needs context, the specific file paths to change, the approach to take, and a clear definition of done including tests and docs.
```

## Skill Structure

```
open-source-launch/
├── SKILL.md                      (307 lines — core instructions across 7 sections)
└── references/
    ├── contributing-template.md  (124 lines — complete CONTRIBUTING.md with branch naming, commit conventions, review process)
    ├── issue-templates.md        (165 lines — YAML for bug report, feature request, config.yml, PR template, FUNDING.yml)
    ├── release-automation.md     (211 lines — GitHub Actions for semantic-release, Changesets, PyPI, and crates.io)
    ├── security-template.md      (54 lines — SECURITY.md with response timelines and coordinated disclosure policy)
    └── launch-post-templates.md  (226 lines — Hacker News, Reddit, Twitter/X, and dev.to templates with platform-specific guidance)
```

Total: 1,087 lines across 6 files.

## Part of Forge Skills

This skill is part of the [Forge Skills](../README.md) collection — 23 production-grade agent skills for modern development.

## License

MIT
