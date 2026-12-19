<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/brand/zisul-header-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/brand/zisul-header-light.svg" />
    <img alt="Zisul" src="./assets/brand/zisul-header-light.svg" height="48" />
  </picture>
</p>

# zisul/.github

Organization-wide community health files, engineering conventions, brand assets, starter workflow templates, and reusable GitHub Actions workflows for **Zisul**.

## Contents

| Path | Purpose |
| :--- | :--- |
| [`profile/README.md`](./profile/README.md) | Public organization profile rendered at `https://github.com/zisul` |
| [`assets/brand/`](./assets/brand) | Official flat anti-aliased Zisul vector logos, icons, favicons, 2× PNGs, and brand guide |
| [`CONTRIBUTING.md`](./CONTRIBUTING.md) | Repository naming, full-stack/Python conventions, multi-tenant review baseline, and PR gates |
| [`VERSIONING.md`](./VERSIONING.md) | Organization-wide Semantic Versioning 2.0.0, floating `@v1` tags, and multi-stack release policy |
| [`CHANGELOG.md`](./CHANGELOG.md) | Versioned release history for `zisul/.github` |
| [`SECURITY.md`](./SECURITY.md) | Private vulnerability reporting, response SLA, secret hygiene, and CI hardening standards |
| [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md) | Organization-wide engineering collaboration standards |
| [`SUPPORT.md`](./SUPPORT.md) | Issue triage and support routing guide |
| [`PULL_REQUEST_TEMPLATE.md`](./PULL_REQUEST_TEMPLATE.md) | Default pull request checklist inherited across organization repositories |
| [`ISSUE_TEMPLATE/`](./ISSUE_TEMPLATE) | Default Bug Report, Feature / Architecture Proposal forms, and contact links |
| [`.github/workflows/rust-ci.yml`](./.github/workflows/rust-ci.yml) | Reusable Rust CI workflow (`workflow_call`) |
| [`.github/workflows/node-ci.yml`](./.github/workflows/node-ci.yml) | Reusable Node.js / `pnpm` / Turborepo CI workflow (`workflow_call`) |
| [`.github/workflows/python-ci.yml`](./.github/workflows/python-ci.yml) | Reusable Python CI workflow (`workflow_call`) |
| [`.github/workflows/pr-hygiene.yml`](./.github/workflows/pr-hygiene.yml) | Reusable Conventional Commits PR title check (`workflow_call`) |
| [`.github/workflows/semver-release.yml`](./.github/workflows/semver-release.yml) | Reusable SemVer 2.0.0 tag validation, GitHub Release, and floating major tag workflow (`workflow_call`) |
| [`.github/workflows/release.yml`](./.github/workflows/release.yml) | Self-release pipeline triggered on `v*.*.*` tags (advances floating `v<MAJOR>`) |
| [`.github/workflows/validate.yml`](./.github/workflows/validate.yml) | Self-CI running pinned `actionlint`, `jq`/`yq`, and flat anti-aliased SVG validation |
| [`.github/release.yml`](./.github/release.yml) | Categorized auto-generated GitHub Release notes configuration |
| [`.github/dependabot.yml`](./.github/dependabot.yml) | Weekly Dependabot updates for GitHub Actions dependencies |
| [`workflow-templates/`](./workflow-templates) | Branded starter templates (`fullstack-ci`, `rust-pr-check`, `node-pr-check`, `python-pr-check`, `semver-release`) shown in the **Actions** tab |

## Reusable Workflows

### Full-Stack Monorepo CI (Recommended)

For repositories combining a Rust Cargo Workspace at the root (`crates/`, `services/`, `backend/`) and a `pnpm` + Turborepo workspace under `web/`, create `.github/workflows/ci.yml` using path filtering and a single unified **`CI Gate`** required status check:

```yaml
name: Full-Stack CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: fullstack-ci-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  changes:
    if: github.event_name == 'pull_request'
    runs-on: ubuntu-latest
    timeout-minutes: 5
    permissions:
      contents: read
      pull-requests: read
    outputs:
      rust: ${{ steps.filter.outputs.rust }}
      web: ${{ steps.filter.outputs.web }}
    steps:
      - id: filter
        uses: dorny/paths-filter@v4
        with:
          filters: |
            rust:
              - 'Cargo.toml'
              - 'Cargo.lock'
              - 'rust-toolchain.toml'
              - 'crates/**'
              - 'services/**'
              - 'backend/**'
              - '.github/workflows/**'
            web:
              - 'web/**'
              - '.github/workflows/**'

  rust:
    needs: [changes]
    if: ${{ !cancelled() && (github.event_name == 'push' || (needs.changes.result == 'success' && needs.changes.outputs.rust == 'true')) }}
    permissions:
      contents: read
    uses: zisul/.github/.github/workflows/rust-ci.yml@v1
    with:
      working-directory: '.'
      check-fmt: true
      run-clippy: true
      run-tests: true
      run-doctests: true
      locked: true

  web:
    needs: [changes]
    if: ${{ !cancelled() && (github.event_name == 'push' || (needs.changes.result == 'success' && needs.changes.outputs.web == 'true')) }}
    permissions:
      contents: read
    uses: zisul/.github/.github/workflows/node-ci.yml@v1
    with:
      node-version: '22'
      package-manager: 'pnpm'
      working-directory: 'web'
      turbo-cache: true
      format-command: 'pnpm turbo run format:check'
      lint-command: 'pnpm turbo run lint'
      typecheck-command: 'pnpm turbo run typecheck'
      test-command: 'pnpm turbo run test'
      build-command: 'pnpm turbo run build'

  ci-gate:
    name: CI Gate
    needs: [changes, rust, web]
    if: always()
    runs-on: ubuntu-latest
    timeout-minutes: 5
    permissions:
      contents: read
    steps:
      - name: Verify stack job results
        shell: bash
        env:
          EVENT_NAME: ${{ github.event_name }}
          CHANGES_RESULT: ${{ needs.changes.result }}
          RUST_RESULT: ${{ needs.rust.result }}
          WEB_RESULT: ${{ needs.web.result }}
        run: |
          if [ "$EVENT_NAME" = "pull_request" ]; then
            [ "$CHANGES_RESULT" = "success" ] || exit 1
            for res in "$RUST_RESULT" "$WEB_RESULT"; do
              [ "$res" = "success" ] || [ "$res" = "skipped" ] || exit 1
            done
          else
            [ "$RUST_RESULT" = "success" ] && [ "$WEB_RESULT" = "success" ] || exit 1
          fi
```

### Rust CI (Standalone)

Create `.github/workflows/ci.yml` in a Rust repository:

```yaml
name: Rust CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: rust-ci-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  validate:
    uses: zisul/.github/.github/workflows/rust-ci.yml@v1
    with:
      working-directory: '.'
      check-fmt: true
      run-clippy: true
      run-tests: true
      run-doctests: true
      locked: true
      sqlx-offline: false
```

### Node.js / TypeScript CI (`pnpm` Default)

Create `.github/workflows/ci.yml` in a Node.js / TypeScript repository:

```yaml
name: Node CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: node-ci-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  validate:
    uses: zisul/.github/.github/workflows/node-ci.yml@v1
    with:
      node-version: '22'
      package-manager: 'pnpm'
      working-directory: '.'
      turbo-cache: false
      format-command: 'pnpm run format:check'
      lint-command: 'pnpm run lint'
      typecheck-command: 'pnpm run typecheck'
      test-command: 'pnpm test'
      build-command: 'pnpm run build'
```

### Python / MCP Service CI

Create `.github/workflows/ci.yml` in a Python repository:

```yaml
name: Python CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: python-ci-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  validate:
    uses: zisul/.github/.github/workflows/python-ci.yml@v1
    with:
      python-version: '3.12'
      working-directory: '.'
      install-command: ''
      format-command: ''
      lint-command: ''
      typecheck-command: ''
      test-command: 'python -m unittest discover -v'
```

### PR Hygiene (Conventional Commits Title Check)

```yaml
name: PR Hygiene

on:
  pull_request:
    types: [opened, edited, synchronize, reopened]

permissions:
  pull-requests: read

jobs:
  title:
    uses: zisul/.github/.github/workflows/pr-hygiene.yml@v1
```

### SemVer Release Automation

```yaml
name: SemVer Release

on:
  push:
    tags:
      - 'v*.*.*'

permissions:
  contents: write

jobs:
  publish:
    uses: zisul/.github/.github/workflows/semver-release.yml@v1
    with:
      default-branch: 'main'
      update-major-tag: false
      generate-notes: true
```

## Versioning Note

Templates and caller examples reference **`@v1`**, the floating major version tag that automatically tracks the latest stable `v1.x.y` release. High-sensitivity pipelines may pin an exact immutable release tag (e.g., `@v1.0.0`) or commit SHA. See [`VERSIONING.md`](./VERSIONING.md) for the full organization-wide SemVer 2.0.0 policy.
