# Issue & PR Templates

## .github/ISSUE_TEMPLATE/bug_report.yml

```yaml
name: Bug Report
description: Report something that is not working as expected
labels: ["bug", "triage"]
body:
  - type: markdown
    attributes:
      value: |
        Thanks for reporting. Please fill out the sections below so we can
        reproduce and fix the issue quickly.

  - type: textarea
    id: description
    attributes:
      label: Bug description
      description: What happened? What did you expect instead?
      placeholder: |
        When I run `tool init`, it exits with code 1 instead of creating the config file.
    validations:
      required: true

  - type: textarea
    id: reproduction
    attributes:
      label: Steps to reproduce
      description: Minimal steps to trigger the bug
      value: |
        1.
        2.
        3.
    validations:
      required: true

  - type: input
    id: version
    attributes:
      label: Version
      description: Output of `tool --version` or the package version
      placeholder: "1.2.3"
    validations:
      required: true

  - type: dropdown
    id: os
    attributes:
      label: Operating system
      options:
        - macOS
        - Linux (Ubuntu/Debian)
        - Linux (Fedora/RHEL)
        - Linux (Arch)
        - Windows 10
        - Windows 11
        - Other (specify in description)
    validations:
      required: true

  - type: textarea
    id: logs
    attributes:
      label: Relevant logs or error output
      description: Paste terminal output, error messages, or screenshots
      render: shell

  - type: checkboxes
    id: searched
    attributes:
      label: Due diligence
      options:
        - label: I searched existing issues and this is not a duplicate
          required: true
```

## .github/ISSUE_TEMPLATE/feature_request.yml

```yaml
name: Feature Request
description: Suggest a new feature or improvement
labels: ["enhancement"]
body:
  - type: textarea
    id: problem
    attributes:
      label: Problem
      description: What problem does this feature solve? Who has this problem?
      placeholder: |
        When working with large datasets, there is no way to stream results.
        This forces loading everything into memory.
    validations:
      required: true

  - type: textarea
    id: solution
    attributes:
      label: Proposed solution
      description: How should this work? Include API examples if possible.
    validations:
      required: true

  - type: textarea
    id: alternatives
    attributes:
      label: Alternatives considered
      description: What other approaches did you consider? Why were they insufficient?

  - type: checkboxes
    id: contribution
    attributes:
      label: Contribution
      options:
        - label: I am willing to submit a PR for this feature
```

## .github/ISSUE_TEMPLATE/config.yml

```yaml
blank_issues_enabled: false
contact_links:
  - name: Questions & Help
    url: https://github.com/OWNER/REPO/discussions/categories/q-a
    about: Ask questions in GitHub Discussions, not Issues
  - name: Security Vulnerability
    url: https://github.com/OWNER/REPO/security/advisories/new
    about: Report security vulnerabilities privately
```

## .github/PULL_REQUEST_TEMPLATE.md

```markdown
## What

<!-- Brief description of the change -->

## Why

<!-- Link to issue: Fixes #123 -->
<!-- Or explain the motivation -->

## How

<!-- Technical approach. What trade-offs did you make? -->

## Checklist

- [ ] Tests pass (`npm test` / `cargo test` / equivalent)
- [ ] Linter passes (`npm run lint` / equivalent)
- [ ] New tests added for new functionality
- [ ] Documentation updated (if user-facing change)
- [ ] Changelog entry added (if user-facing change)
- [ ] Commit messages follow conventional commits
```

## .github/FUNDING.yml

```yaml
# Uncomment and fill in the platforms you use
github: [your-github-username]
# open_collective: your-project
# ko_fi: your-username
# custom: ["https://your-site.com/sponsor"]
```
