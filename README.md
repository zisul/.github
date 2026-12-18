# zisul/.github

Organization-wide community health files, engineering conventions, starter workflow templates, and reusable GitHub Actions workflows for **Zisul**.

## Contents

| Path | Purpose |
| :--- | :--- |
| [`profile/README.md`](./profile/README.md) | Public organization profile rendered at `https://github.com/zisul` |
| [`CONTRIBUTING.md`](./CONTRIBUTING.md) | Repository naming, branching, commit, and PR quality standards |
| [`SECURITY.md`](./SECURITY.md) | Private vulnerability reporting and credential hygiene policy |
| [`PULL_REQUEST_TEMPLATE.md`](./PULL_REQUEST_TEMPLATE.md) | Default pull request checklist inherited across organization repositories |
| [`ISSUE_TEMPLATE/`](./ISSUE_TEMPLATE) | Default Bug Report and Feature / Architecture Proposal forms |
| [`.github/workflows/`](./.github/workflows) | Reusable Rust and Node.js CI workflows (`workflow_call`) |
| [`workflow-templates/`](./workflow-templates) | Starter GitHub Actions templates shown in the repository **Actions** tab |

## Reusable Workflows

### Rust CI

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
  cancel-in-progress: true

jobs:
  validate:
    uses: zisul/.github/.github/workflows/rust-ci.yml@main
    with:
      working-directory: '.'
      check-fmt: true
      run-clippy: true
      run-tests: true
```

### Node.js / TypeScript CI

Create `.github/workflows/ci.yml` in a Node.js repository:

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
  cancel-in-progress: true

jobs:
  validate:
    uses: zisul/.github/.github/workflows/node-ci.yml@main
    with:
      node-version: '22'
      package-manager: 'npm'
      lint-command: 'npm run lint'
      test-command: 'npm test'
      build-command: 'npm run build'
```
