# Contributing & Repository Governance / 协作与仓库治理规范

This document defines the baseline conventions shared across all repositories in the **Zisul** organization.

本文件定义了 **Zisul** 组织下所有仓库共享的工程基线与协作规范。

## 1. Repository Naming & Structure / 仓库命名与结构

- Use lowercase `kebab-case`: `<domain>` or `<domain>-<component>`.
- Prefer concise domain names: e.g., `commerce`, `wms`, `auth`, `console`, `docs`, `infra`.
- Keep organization-wide governance, brand assets, templates, and reusable workflows in `zisul/.github`.
- **Full-Stack Monorepo Convention / 全栈大单仓约定**：
  - Keep the Rust backend in a Cargo Workspace (`crates/`, `services/`, or `backend/`) and the Web/TypeScript frontend in a `pnpm` workspace + Turborepo (e.g., `web/` containing `apps/*` and `packages/*`) within the same repository.
  - Use `pnpm` as the default Node.js/TypeScript package manager and pin `"packageManager": "pnpm@<version>"` in `package.json` (`npm` remains supported for standalone scripts when needed).
- **Python & MCP Services / Python 与 MCP 服务约定**：
  - Pin runtime versions and dependencies explicitly (e.g., `pyproject.toml` + lockfile, or pinned `requirements.txt`).
  - Prefer `ruff` for formatting/linting and `pytest` (or stdlib `unittest` for zero-dependency scripts) for automated tests.

## 2. Branch Strategy / 分支策略

- `main` is the default, releasable branch and must remain green at all times.
- Work in short-lived topic branches off `main`:
  - `feat/<topic>` — new features or capabilities
  - `fix/<topic>` — bug fixes
  - `refactor/<topic>` — internal restructuring without behavior change
  - `docs/<topic>` — documentation or brand guidance updates
  - `chore/<topic>` or `ci/<topic>` — maintenance, dependencies, and CI changes

## 3. Commit & PR Title Conventions / 提交与 PR 标题规范

Follow [Conventional Commits](https://www.conventionalcommits.org/) for both commits and PR titles (since squash merges become the commit history on `main`):

- `feat:` / `feat(scope):`
- `fix:` / `fix(scope):`
- `refactor:` / `perf:` / `docs:` / `test:` / `chore:` / `ci:` / `build:` / `revert:`

Keep commits focused and atomic; do not mix unrelated formatting sweeps with functional changes. Repositories may enforce PR title syntax using [`pr-hygiene.yml`](https://github.com/zisul/.github/blob/main/.github/workflows/pr-hygiene.yml).

## 4. Architecture & Multi-Tenant Review Baseline / 架构与多租户审查基线

Every change touching business data, contracts, or auth boundaries must verify:

- **Explicit Tenant Boundary / 显式租户边界**：Queries, mutations, caches, jobs, and API credentials are scoped by `tenant_id`.
- **Minor-Unit Money / 最小货币单位整数运算**：Never use floating-point types for monetary values, prices, taxes, or balances.
- **Idempotency & State Machines / 幂等与显式状态机**：Side-effecting mutations remain safe to retry and enforce legal lifecycle transitions.
- **OIDC / BFF Auth Separation / 认证与本地授权分离**：Human sessions delegate to OIDC via BFF (`HttpOnly` cookies + PKCE S256); applications enforce local RBAC.

## 5. Pull Request & Quality Gates / PR 与质量门禁

- Keep pull requests small, single-purpose, and easy to review.
- Every PR targeting `main` must pass the repository's CI checks before merging:
  - **Rust**: `cargo fmt --all -- --check`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace --all-targets`, `cargo test --workspace --doc`
  - **Node.js / TypeScript (`pnpm` / Turborepo)**: format check, lint, typecheck, tests, and production build (e.g., `pnpm turbo run format:check lint typecheck test build`)
  - **Python / MCP**: format check, lint (e.g., `ruff format --check` / `ruff check`), optional typecheck (`mypy`/`pyright`), and tests (`pytest` or `python -m unittest`)
- Prefer **Squash and merge** so `main` retains a clean linear history.
- Never force-push `main`, and never commit secrets, private keys, `.env` credentials, or local database dumps.

## 6. Versioning & Releases / 版本与发布策略

- All repositories follow [Semantic Versioning 2.0.0](./VERSIONING.md) (`vMAJOR.MINOR.PATCH`).
- Shared workflows in `zisul/.github` are consumed via the floating major tag **`@v1`** (or an exact immutable tag such as `@v1.0.0` for strict pinning); breaking changes always increment the major version (`v2`).
- Use the reusable [`semver-release.yml`](./.github/workflows/semver-release.yml) workflow and `.github/release.yml` to automate tag validation and categorized GitHub Releases.

## 7. Brand Assets / 品牌视觉规范

Use the official flat, anti-aliased logos, icons, favicons, and color palette documented in [`assets/brand/README.md`](./assets/brand/README.md). Do not introduce gradients, drop shadows, or unapproved recolors into official SVG marks.

## 8. Recommended Ruleset Baseline / 推荐分支保护基线

Configure an organization-level or repository-level Ruleset targeting `main`:

- Restrict deletions
- Block force pushes
- Require a pull request before merging
- Require status checks to pass before merging (require branches to be up to date)
  - For full-stack monorepos using path-filtered CI, require the single unified **`CI Gate`** status check so skipped stack jobs never block merges.
