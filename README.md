<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/brand/zisul-header-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/brand/zisul-header-light.svg" />
    <img alt="Zisul" src="./assets/brand/zisul-header-light.svg" height="48" />
  </picture>
</p>

# zisul/.github

Organization-wide community health files, engineering conventions, starter workflow templates, and reusable GitHub Actions workflows for **Zisul**.

## Contents

| Path | Purpose |
| :--- | :--- |
| [`profile/README.md`](./profile/README.md) | Public organization profile rendered at `https://github.com/zisul` |
| [`assets/brand/`](./assets/brand) | Official Zisul v2 vector logos, icons, favicon, and 512×512 organization avatar |
| [`CONTRIBUTING.md`](./CONTRIBUTING.md) | Repository naming, full-stack monorepo layout, commit, and PR quality standards |
| [`SECURITY.md`](./SECURITY.md) | Private vulnerability reporting and credential hygiene policy |
| [`PULL_REQUEST_TEMPLATE.md`](./PULL_REQUEST_TEMPLATE.md) | Default pull request checklist inherited across organization repositories |
| [`ISSUE_TEMPLATE/`](./ISSUE_TEMPLATE) | Default Bug Report and Feature / Architecture Proposal forms |
| [`.github/workflows/rust-ci.yml`](./.github/workflows/rust-ci.yml) | Reusable Rust CI workflow (`workflow_call`) |
| [`.github/workflows/node-ci.yml`](./.github/workflows/node-ci.yml) | Reusable Node.js / `pnpm` / Turborepo CI workflow (`workflow_call`) |
| [`.github/workflows/validate.yml`](./.github/workflows/validate.yml) | Self-CI checking `.github/workflows/` and `workflow-templates/` with pinned `actionlint` + `yq`/`jq` |
| [`.github/dependabot.yml`](./.github/dependabot.yml) | Weekly Dependabot updates for GitHub Actions dependencies |
| [`workflow-templates/`](./workflow-templates) | Starter templates (`fullstack-ci`, `rust-pr-check`, `node-pr-check`) shown in the **Actions** tab |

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
    uses: zisul/.github/.github/workflows/rust-ci.yml@main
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
    uses: zisul/.github/.github/workflows/node-ci.yml@main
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
    uses: zisul/.github/.github/workflows/rust-ci.yml@main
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
    uses: zisul/.github/.github/workflows/node-ci.yml@main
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

## Versioning Note

Templates currently reference `@main` while initial organization repositories are being bootstrapped. Once multiple production repositories depend on these reusable workflows, tag a major release (`v1` / `v1.0.0`) in `zisul/.github` and switch caller `uses:` references to `@v1` so breaking workflow changes can be rolled out intentionally.
