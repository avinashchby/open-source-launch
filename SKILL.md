---
name: open-source-launch
description: |
  Set up a repository for open-source launch: README, LICENSE, CONTRIBUTING,
  CODE_OF_CONDUCT, SECURITY, CHANGELOG, issue/PR templates, funding config,
  GitHub Actions CI/CD (lint, test, build, release automation, CodeQL),
  dependency management, community infrastructure (Discussions, Discord,
  All Contributors, Good First Issues), documentation site scaffold, and
  a launch checklist covering registries, social media, and awesome-lists.
---

# Open-Source Launch

Prepare a repository for public release. Every section explains WHAT to create,
WHY it matters, and HOW to implement it. Reference files in `references/` contain
full templates and extended guidance.

---

## 1. Repository Foundation Files

### 1.1 README.md

The README is the landing page. A visitor decides in 10 seconds whether to stay.

Structure the README in this exact order:

1. **Project name + one-line description** -- what it does, not how.
2. **Badges** -- build status, version, license, downloads. Social proof reduces uncertainty.
3. **Why this exists** -- the problem, who has it, why existing solutions fall short.
4. **Quick start** -- install + first working example in under 60 seconds. Use a real command, not `your-thing-here`.
5. **Features** -- bulleted, each under 15 words.
6. **Documentation link** -- point to the docs site.
7. **Contributing** -- one sentence + link to CONTRIBUTING.md.
8. **License** -- name + link.

WHY this order: visitors scan top-down and bail at the first friction point. Put the value proposition before the install instructions because people who don't understand the value won't install anything.

### 1.2 LICENSE

Choose based on project goals, not popularity:

| License | Permits proprietary use | Requires source sharing | Patent grant | Best for |
|---|---|---|---|---|
| MIT | Yes | No | No | Maximum adoption, libraries |
| Apache 2.0 | Yes | No | Yes | Enterprise adoption, patent safety |
| GPL 3.0 | Yes (if source shared) | Yes (derivative works) | Yes | Ensuring all forks stay open |

WHY it matters: license choice is a one-way door. Changing later requires consent from every contributor. Pick Apache 2.0 when patent protection matters (cloud infrastructure, ML). Pick MIT for maximum adoption with minimum friction. Pick GPL to prevent proprietary forks.

Place the full license text in `/LICENSE`. Never use a custom license -- adopters skip anything their legal team hasn't pre-approved.

### 1.3 CONTRIBUTING.md

Cover these sections: development setup (exact commands), branch naming (`feat/`, `fix/`, `docs/`, `chore/`), conventional commit messages, PR process, code style (point to linter config), review expectations (set a response time target).

WHY be explicit: ambiguity creates friction. Contributors who don't know the process either guess wrong or don't contribute at all.

See `references/contributing-template.md` for the full template.

### 1.4 CODE_OF_CONDUCT.md

Use the Contributor Covenant v2.1 verbatim. Do not write a custom code of conduct.

WHY: the Contributor Covenant is recognized across the ecosystem. Custom codes signal inexperience. Set the enforcement contact to a dedicated email, not a personal address.

See `references/code-of-conduct.md` for the full Contributor Covenant 2.1 text.

### 1.5 SECURITY.md

Cover: supported versions table, reporting process (email, never a public issue), response timeline (acknowledge within 48 hours, fix timeline within 7 days), coordinated disclosure with a 90-day window, optional PGP key.

WHY a separate file: GitHub surfaces `SECURITY.md` in the Security tab. Without it, security reporters default to public issues, creating zero-day disclosures.

See `references/security-template.md` for the full template.

### 1.6 CHANGELOG.md

Follow Keep a Changelog format (https://keepachangelog.com). Group changes under Added, Changed, Deprecated, Removed, Fixed, Security. Never use commit logs as changelogs -- they are noise to end users.

If using semantic-release or Changesets, the CHANGELOG is auto-generated from conventional commits. Seed it with the initial release entry manually.

---

## 2. Issue and PR Templates

### 2.1 Bug Report Template

Create `.github/ISSUE_TEMPLATE/bug_report.yml` (YAML form, not Markdown). YAML forms enforce structure and reduce incomplete reports. Required fields: description (expected vs actual), steps to reproduce, environment (OS, runtime, project version as dropdowns), logs/screenshots textarea.

### 2.2 Feature Request Template

Create `.github/ISSUE_TEMPLATE/feature_request.yml`. Required fields: problem statement, proposed solution, alternatives considered.

WHY separate from bugs: different triage workflows. Feature requests go to roadmap discussion; bugs go to severity assessment.

### 2.3 Issue Template Config

Create `.github/ISSUE_TEMPLATE/config.yml` with `blank_issues_enabled: false` and contact links redirecting questions to Discussions and security issues to private vulnerability reporting.

WHY disable blank issues: every unstructured issue costs maintainer time. Templates eliminate back-and-forth.

### 2.4 Pull Request Template

Create `.github/PULL_REQUEST_TEMPLATE.md` with sections: What, Why, How, and a checklist (tests pass, linter passes, docs updated, conventional commit used).

### 2.5 Funding Configuration

Create `.github/FUNDING.yml` with `github`, `open_collective`, or `custom` fields.

WHY: the Sponsor button only appears if this file exists. Sustainability is the biggest threat to open-source projects -- make funding discoverable from day one.

See `references/issue-templates.md` for full YAML for all templates.

---

## 3. CI/CD with GitHub Actions

### 3.1 PR Validation Workflow

Create `.github/workflows/ci.yml` with three parallel jobs: lint, test, build. The build job depends on lint and test via `needs: [lint, test]`.

Set `permissions: contents: read` at the top level. Apply least-privilege to every workflow to prevent supply-chain attacks via compromised actions.

WHY three separate jobs: lint failures surface fast (< 30s). Running lint in parallel with tests gives faster feedback. The build job prevents wasted compute on broken code.

### 3.2 Auto-Labeling

Create `.github/workflows/labeler.yml` using `actions/labeler@v5` with `pull_request_target` trigger. Define path-to-label mappings in `.github/labeler.yml`.

WHY: labels power release notes grouping, review routing, changelog categorization. Manual labeling is inconsistent.

### 3.3 Release Automation

Pick one approach:

**Changesets** (monorepos, manual release control): contributors run `npx changeset`, a GitHub Action opens a "Version Packages" PR, merging triggers publishing.

**semantic-release** (fully automated): parses conventional commits, generates CHANGELOG, creates GitHub Release, publishes to registries. Zero manual steps.

WHY conventional commits matter: both tools parse commit messages for version bumps. Without structured commits, automation breaks.

See `references/release-automation.md` for complete workflow files for both approaches.

### 3.4 Dependency Management

Create `renovate.json` extending `config:recommended` with `group:allNonMajor`, weekly schedule, and vulnerability alerts enabled.

WHY Renovate over Dependabot: Renovate groups non-major updates into one PR, has richer config, supports more ecosystems. Dependabot is acceptable for GitHub-native simplicity.

### 3.5 CodeQL Scanning

Create `.github/workflows/codeql.yml` triggered on push to main, PRs, and weekly schedule. Use `github/codeql-action` v3.

WHY scheduled + PR scans: PR scans catch new vulnerabilities. Weekly scans catch vulnerabilities discovered after merge (new CVE databases).

---

## 4. Community Infrastructure

### 4.1 GitHub Discussions

Enable Discussions. Create categories: Announcements (announcement format), Q&A (question format with "answered" marking), Ideas (open), Show and Tell (open).

WHY Discussions over a separate forum: lower friction. Contributors are already on GitHub.

### 4.2 Good First Issues Strategy

Maintain at least 5 open issues labeled `good first issue`. Each must include: context (why it matters), approach (what to change and where), specific file paths, definition of done (code + test + docs).

WHY be this explicit: "good first issue" means approachable to someone who has never seen the codebase. If it requires archaeology, it is not a good first issue.

Create `.github/workflows/stale.yml` to ping stale good-first-issues after 14 days and unassign after 21.

### 4.3 All Contributors Bot

Add `.all-contributorsrc` to recognize non-code contributions (docs, design, ideas, bug reports).

WHY: people contribute more when they feel seen. Broadening recognition broadens the contributor base.

---

## 5. Documentation Site

### 5.1 Framework Selection

| Framework | Best for | Key trade-off |
|---|---|---|
| Docusaurus | React ecosystem, versioned docs | Heavy bundle, rich plugins |
| VitePress | Vue ecosystem, fast builds | Lighter, fewer plugins |
| Nextra | Next.js ecosystem, MDX | Tight Next.js coupling |
| mdBook | Rust projects | Simple, no JS features |

If unsure, pick VitePress -- best build performance and lowest configuration overhead.

### 5.2 Documentation Structure

Follow the Diataxis framework:

- `docs/getting-started/` -- tutorials (installation, quickstart, configuration)
- `docs/guides/` -- task-oriented how-to guides
- `docs/api/` -- auto-generated reference from doc comments
- `docs/contributing/` -- development setup, architecture for contributors
- `docs/changelog.md` -- symlink or copy from repo root

### 5.3 Search and Deploy

Use Algolia DocSearch (free for open-source) or Pagefind (self-hosted, zero-cost). Deploy via GitHub Pages with a workflow triggered on `docs/**` changes.

WHY search matters: documentation without search is a PDF. Users who can't find answers in 30 seconds open an issue or leave.

---

## 6. Launch Checklist

### Pre-Launch (1 week before)

- [ ] All foundation files committed (README, LICENSE, CONTRIBUTING, CODE_OF_CONDUCT, SECURITY, CHANGELOG).
- [ ] Issue and PR templates in `.github/`.
- [ ] CI passing on main (lint, test, build, CodeQL).
- [ ] Documentation site deployed and reachable.
- [ ] At least 5 `good first issue` items open.
- [ ] Repository description set (under 120 chars, what it does).
- [ ] Repository topics set (language, domain, key terms -- GitHub uses these for discovery).
- [ ] Social preview image uploaded (1280x640px). Use https://socialify.git.ci or create manually.
- [ ] `FUNDING.yml` configured.
- [ ] Discussions enabled with categories.

### Launch Day

- [ ] Tag `v1.0.0` (or `v0.1.0` if not yet stable). Push to trigger release automation.
- [ ] Verify package published to registry (npm, PyPI, crates.io, etc.).
- [ ] Verify GitHub Release created with changelog.
- [ ] Post to Hacker News: `Show HN: [name] -- [one-line description]`. Tuesday-Thursday, 8-10am ET.
- [ ] Post to Reddit: 1-2 relevant subreddits. Be genuine, explain the problem solved.
- [ ] Post to Twitter/X: thread (problem + solution, demo GIF, roadmap).
- [ ] Post to dev.to: 800-1200 word article with code examples.
- [ ] Post to relevant Discord/Slack communities (check self-promotion rules).

### Post-Launch (first week)

- [ ] Respond to every issue and discussion within 24 hours.
- [ ] Submit to awesome-lists (`awesome-[your-domain]` repos). Follow their format exactly.
- [ ] Submit to Product Hunt, AlternativeTo, LibHunt if applicable.
- [ ] Write a "lessons learned" blog post (drives second wave of traffic).
- [ ] Merge first external PRs quickly. Speed signals contributor-friendliness.
- [ ] Establish weekly triage cadence (1 hour minimum).

### Ongoing Maintenance

- **Release cadence**: ship at least monthly. Users track momentum by frequency.
- **Issue response time**: acknowledge within 48 hours. Close stale after 30 days via bot.
- **Dependency updates**: merge Renovate PRs weekly. Delay compounds upgrade pain.
- **Changelog discipline**: auto-generate from conventional commits, then edit for clarity.
- **Contributor retention**: praise specifics ("great edge case coverage"), not generic thanks.

See `references/launch-post-templates.md` for ready-to-adapt posts for each platform.

---

## 7. Anti-Patterns to Avoid

### Repository Setup

- **No license file.** Without a LICENSE, the code is "all rights reserved" by default. Nobody can legally use it. This is the single most common open-source launch failure.
- **README starts with installation.** Visitors who don't understand the value won't install. Lead with the problem you solve.
- **Custom code of conduct.** Signals unprofessionalism. Use Contributor Covenant verbatim.
- **CONTRIBUTING.md says "just open a PR."** This filters for experienced OSS contributors and repels everyone else.

### CI/CD

- **Over-permissioned workflows.** Never use `permissions: write-all`. Every workflow gets least-privilege. A compromised action with write-all access can push malicious code.
- **No pinned action versions.** Use `actions/checkout@v4`, not `actions/checkout@main`. Unpinned versions let upstream changes break or compromise your pipeline.
- **Tests only on one OS/version.** If you claim cross-platform support, test it. A matrix of OS + runtime version catches platform-specific bugs before users do.
- **Release automation without conventional commits.** Both semantic-release and Changesets need structured commits. Adopting automation without the commit discipline produces broken releases.

### Community

- **"Good first issue" that requires deep codebase knowledge.** If the issue needs more than 30 minutes of context-gathering, it is not a good first issue. Provide file paths, approach, and definition of done.
- **Ignoring first-time contributors.** The first external PR sets the tone. Respond within 24 hours, even if just to acknowledge. Slow response kills contributor interest permanently.
- **Using Issues for everything.** Bugs, features, questions, and announcements in one flat list becomes unmanageable. Separate into Issues (bugs, features) and Discussions (questions, ideas, show-and-tell).
- **No funding mechanism.** Maintainer burnout is the leading cause of abandoned projects. Add FUNDING.yml on day one, not after burnout sets in.

### Documentation

- **No docs site, only README.** README works for small projects. Anything with more than 5 configuration options needs a proper docs site with search.
- **Auto-generated API docs with no narrative.** Reference docs answer "what does this function do?" but not "how do I accomplish this task?" Include getting-started guides alongside API reference.
- **Broken links.** Check all links before launch. Broken links in the README destroy credibility instantly. Use `markdown-link-check` in CI.

### Launch

- **Launching on Friday.** Hacker News and Reddit traffic peaks Tuesday-Thursday. Friday launches get buried by weekend content.
- **Posting the same text everywhere.** Each platform has different norms. Reddit expects genuine discussion, Hacker News expects technical depth, Twitter expects brevity with visuals.
- **Skipping the awesome-list submission.** Awesome-lists have high domain authority and drive sustained organic traffic long after launch day buzz fades.
- **Not responding during launch week.** The first 72 hours determine community trajectory. Block calendar time for rapid response.

---

## Reference Files

Full template files in `references/`:
- `contributing-template.md` -- Complete CONTRIBUTING.md
- `code-of-conduct.md` -- Contributor Covenant 2.1
- `security-template.md` -- SECURITY.md template
- `issue-templates.md` -- Full YAML for all issue templates
- `release-automation.md` -- GitHub Actions for semantic-release and Changesets
- `launch-post-templates.md` -- Ready-to-adapt posts for each platform
