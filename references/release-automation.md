# Release Automation Workflows

## Option A: semantic-release (fully automated)

Best for single-package repos where you want zero-touch releases.

### .github/workflows/release.yml

```yaml
name: Release
on:
  push:
    branches: [main]

permissions:
  contents: write
  issues: write
  pull-requests: write
  id-token: write

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
          persist-credentials: false

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm

      - run: npm ci

      - name: Release
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
        run: npx semantic-release
```

### .releaserc.json

```json
{
  "branches": ["main"],
  "plugins": [
    "@semantic-release/commit-analyzer",
    "@semantic-release/release-notes-generator",
    "@semantic-release/changelog",
    "@semantic-release/npm",
    "@semantic-release/github",
    [
      "@semantic-release/git",
      {
        "assets": ["CHANGELOG.md", "package.json"],
        "message": "chore(release): ${nextRelease.version}\n\n${nextRelease.notes}"
      }
    ]
  ]
}
```

### Required setup

1. Install dev deps: `npm i -D semantic-release @semantic-release/changelog @semantic-release/git`
2. Set `NPM_TOKEN` repository secret (from `npm token create`)
3. Ensure all commits follow Conventional Commits format

### How it works

- `fix:` commits trigger a PATCH release (1.0.0 → 1.0.1)
- `feat:` commits trigger a MINOR release (1.0.0 → 1.1.0)
- `feat!:` or `BREAKING CHANGE:` triggers a MAJOR release (1.0.0 → 2.0.0)
- Generates CHANGELOG.md automatically from commit messages
- Creates a GitHub Release with release notes
- Publishes to npm

---

## Option B: Changesets (manual control)

Best for monorepos or when you want human-approved releases.

### .github/workflows/release.yml

```yaml
name: Release
on:
  push:
    branches: [main]

concurrency: ${{ github.workflow }}-${{ github.ref }}

permissions:
  contents: write
  pull-requests: write

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm

      - run: npm ci

      - name: Create Release PR or Publish
        id: changesets
        uses: changesets/action@v1
        with:
          publish: npm run release
          title: "chore: version packages"
          commit: "chore: version packages"
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
```

### Required setup

1. Install: `npm i -D @changesets/cli @changesets/changelog-github`
2. Initialize: `npx changeset init`
3. Configure `.changeset/config.json`:

```json
{
  "$schema": "https://unpkg.com/@changesets/config@3.0.0/schema.json",
  "changelog": [
    "@changesets/changelog-github",
    { "repo": "owner/repo" }
  ],
  "commit": false,
  "fixed": [],
  "linked": [],
  "access": "public",
  "baseBranch": "main",
  "updateInternalDependencies": "patch"
}
```

4. Add script to package.json: `"release": "changeset publish"`

### How it works

1. Contributors run `npx changeset` and describe their change
2. A `.changeset/*.md` file is committed with the PR
3. When PRs merge, the Action opens a "Version Packages" PR
4. Merging that PR bumps versions, updates CHANGELOGs, publishes to npm

---

## Python: Trusted Publishing to PyPI

```yaml
name: Release
on:
  push:
    tags: ["v*"]

permissions:
  id-token: write

jobs:
  publish:
    runs-on: ubuntu-latest
    environment: pypi
    steps:
      - uses: actions/checkout@v4

      - name: Install uv
        uses: astral-sh/setup-uv@v4

      - run: uv build

      - name: Publish to PyPI
        uses: pypa/gh-action-pypi-publish@release/v1
```

Setup: configure a "Trusted Publisher" in PyPI project settings with the GitHub
repo and workflow file name. No API token needed.

---

## Rust: crates.io Publishing

```yaml
name: Release
on:
  push:
    tags: ["v*"]

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: dtolnay/rust-toolchain@stable

      - name: Publish
        run: cargo publish
        env:
          CARGO_REGISTRY_TOKEN: ${{ secrets.CARGO_REGISTRY_TOKEN }}
```
