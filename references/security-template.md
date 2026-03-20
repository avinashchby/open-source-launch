# SECURITY.md Template

```markdown
# Security Policy

## Supported Versions

| Version | Supported          |
|---------|--------------------|
| 1.x     | :white_check_mark: |
| < 1.0   | :x:                |

## Reporting a Vulnerability

**Do not open a public issue for security vulnerabilities.**

Please report security vulnerabilities through one of these channels:

1. **GitHub Security Advisory** (preferred):
   [Create a private advisory](https://github.com/OWNER/REPO/security/advisories/new)

2. **Email**: security@your-domain.com

### What to include

- Description of the vulnerability
- Steps to reproduce or proof of concept
- Impact assessment (what can an attacker do?)
- Affected versions

### Response timeline

- **Acknowledgment**: within 48 hours
- **Initial assessment**: within 7 days
- **Fix timeline**: depends on severity
  - Critical: patch within 7 days
  - High: patch within 14 days
  - Medium/Low: next scheduled release

### Coordinated disclosure

We follow a 90-day coordinated disclosure timeline. After reporting:

1. We acknowledge receipt and begin investigation
2. We develop and test a fix
3. We release the fix and publish a security advisory
4. You may publish your findings after the fix is released, or after 90 days,
   whichever comes first

### Recognition

We credit security reporters in the advisory and CHANGELOG (unless you prefer
to remain anonymous). We do not currently offer a bug bounty program.
```
