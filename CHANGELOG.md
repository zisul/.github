# Changelog

All notable changes to **`zisul/.github`** are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this repository adheres to [Semantic Versioning 2.0.0](./VERSIONING.md).

## [1.0.0] - 2026-12-20

First stable organization-wide baseline release establishing governance, brand assets, reusable CI/CD workflows, branded starter templates, and automated SemVer release management.

### Added
- **Governance & Community Health**: Organization profile (`profile/README.md`), `CONTRIBUTING.md`, `SECURITY.md` (with response SLA & CI hardening standards), `CODE_OF_CONDUCT.md`, `SUPPORT.md`, `LICENSE` (MIT), `PULL_REQUEST_TEMPLATE.md`, and `ISSUE_TEMPLATE/` forms.
- **Semantic Versioning & Release Management**: `VERSIONING.md`, `.github/release.yml` categorized release notes config, reusable `.github/workflows/semver-release.yml`, self-release `.github/workflows/release.yml`, and `workflow-templates/semver-release.*`.
- **Reusable CI Workflows**: `rust-ci.yml`, `node-ci.yml` (`pnpm`/Turborepo), `python-ci.yml`, and `pr-hygiene.yml` (Conventional Commits PR title gate), plus `validate.yml` self-CI (`actionlint` SHA256-pinned, `jq`/`yq`, flat SVG XML gate).
- **Branded Workflow Templates**: `fullstack-ci`, `rust-pr-check`, `node-pr-check`, `python-pr-check`, and `semver-release`, all branded with `workflow-templates/zisul.svg` and pinned to `@v1`.
- **Official Flat Anti-Aliased Brand Kit (`assets/brand/`)**: 10 flat zero-gradient/zero-transform SVGs (`shape-rendering="geometricPrecision"` with tucked `#38BDF8` accent bevels), 4× supersampled linear-light PNGs (`1024`/`512`/`256` avatars, `192`/`180` mobile icons, `64`/`32`/`16` favicons, halo-free 2× transparent lockups), multi-frame `favicon.ico`, `brandkit-3x3.jpg`, and `assets/brand/README.md`.

### Changed
- Switched all starter workflow templates and documentation caller examples from `@main` to the stable floating major tag `@v1`.

[1.0.0]: https://github.com/zisul/.github/releases/tag/v1.0.0
