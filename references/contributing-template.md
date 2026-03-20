# CONTRIBUTING.md Template

Use this as the starting point for your project's CONTRIBUTING.md. Replace all
bracketed values with real project-specific information.

---

```markdown
# Contributing to [Project Name]

Thank you for investing your time in contributing. Every contribution matters --
code, docs, bug reports, and ideas.

## Code of Conduct

This project follows the [Contributor Covenant](CODE_OF_CONDUCT.md). By
participating, you agree to uphold it. Report unacceptable behavior to
[conduct@yourproject.org].

## Getting Started

### Prerequisites

- [Runtime] >= [version]
- [Build tool] >= [version]
- Git

### Development Setup

```bash
git clone https://github.com/[org]/[repo].git
cd [repo]
[install command]        # e.g., npm install, cargo build, pip install -e ".[dev]"
[test command]           # e.g., npm test, cargo test, pytest
```

Verify the test suite passes before making changes. If it doesn't, open an issue.

## Making Changes

### 1. Find or Create an Issue

- Check existing issues to avoid duplicate work.
- For bugs: open an issue with reproduction steps before submitting a fix.
- For features: open an issue to discuss the approach before writing code.

### 2. Create a Branch

```bash
git checkout -b feat/short-description   # new feature
git checkout -b fix/short-description    # bug fix
git checkout -b docs/short-description   # documentation
git checkout -b chore/short-description  # maintenance
```

### 3. Write Code

- Follow the existing code style. Run the linter before committing:
  ```bash
  [lint command]  # e.g., npm run lint, cargo clippy, ruff check .
  ```
- Keep changes focused. One PR per concern.
- Add tests for new functionality. Aim for the same or higher coverage.
- Update documentation if behavior changes.

### 4. Write Commit Messages

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add retry logic to HTTP client
fix: prevent null pointer when config is empty
docs: clarify installation steps for Windows
test: add integration tests for auth module
refactor: extract validation into separate function
chore: update CI to Node 20
```

The release tooling parses these to generate changelogs and determine version
bumps:
- `fix:` -> patch release (1.0.0 -> 1.0.1)
- `feat:` -> minor release (1.0.0 -> 1.1.0)
- `feat!:` or `BREAKING CHANGE:` footer -> major release (1.0.0 -> 2.0.0)

### 5. Submit a Pull Request

- Push your branch and open a PR against `main`.
- Fill in the PR template completely.
- Link the related issue using `Closes #123`.
- Ensure CI passes. Fix failures before requesting review.

### 6. Review Process

- A maintainer will review within 3 business days.
- Address feedback by pushing new commits (do not force-push during review).
- Once approved, a maintainer will merge using squash-and-merge.

## Reporting Bugs

Use the [bug report template](https://github.com/[org]/[repo]/issues/new?template=bug_report.yml).
Include:
- What you expected to happen.
- What actually happened.
- Steps to reproduce.
- Environment details (OS, runtime version, project version).

## Requesting Features

Use the [feature request template](https://github.com/[org]/[repo]/issues/new?template=feature_request.yml).
Include:
- The problem you're trying to solve (not the solution you want).
- Alternatives you've considered.

## Security Issues

Do NOT open a public issue for security vulnerabilities. Follow the process in
[SECURITY.md](SECURITY.md).

## Recognition

This project uses [All Contributors](https://allcontributors.org/). Every
contribution is recognized, not just code. After your PR is merged, a maintainer
will add you to the contributors table.
```
