# Contributing & Repository Governance / 协作与仓库治理规范

This document defines the baseline conventions shared across all repositories in the **Zisul** organization.

## 1. Repository Naming & Structure / 仓库命名与结构

- Use lowercase `kebab-case`: `<domain>` or `<domain>-<component>`.
- Prefer concise domain names: e.g., `commerce`, `wms`, `auth`, `console`, `docs`, `infra`.
- Keep organization-wide governance, templates, and reusable workflows in `zisul/.github`.
- **Full-Stack Monorepo Convention / 全栈大单仓约定**：
  - Keep the Rust backend in a Cargo Workspace (`crates/`, `services/`, or `backend/`) and the Web/TypeScript frontend in a `pnpm` workspace + Turborepo (e.g., `web/` containing `apps/*` and `packages/*`) within the same repository.
  - Use `pnpm` as the default Node.js/TypeScript package manager and pin `"packageManager": "pnpm@<version>"` in `package.json` (`npm` remains supported for standalone scripts when needed).

## 2. Branch Strategy / 分支策略

- `main` is the default, releasable branch and must remain green at all times.
- Work in short-lived topic branches off `main`:
  - `feat/<topic>` — new features or capabilities
  - `fix/<topic>` — bug fixes
  - `refactor/<topic>` — internal restructuring without behavior change
  - `docs/<topic>` — documentation updates
  - `chore/<topic>` or `ci/<topic>` — maintenance, dependencies, and CI changes

## 3. Commit Messages / 提交规范

Follow [Conventional Commits](https://www.conventionalcommits.org/):

- `feat: ...` / `feat(scope): ...`
- `fix: ...` / `fix(scope): ...`
- `refactor: ...`
- `docs: ...`
- `test: ...`
- `chore: ...`
- `ci: ...`

Keep commits focused and atomic; do not mix unrelated formatting sweeps with functional changes.

## 4. Pull Request & Quality Gates / PR 与质量门禁

- Keep pull requests small, single-purpose, and easy to review.
- Every PR targeting `main` must pass the repository's CI checks before merging:
  - **Rust**: `cargo fmt --all -- --check`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace --all-targets`, `cargo test --workspace --doc`
  - **Node.js / TypeScript (`pnpm` / Turborepo)**: format check, lint, typecheck, tests, and production build (e.g., `pnpm turbo run format:check lint typecheck test build`)
- Prefer **Squash and merge** so `main` retains a clean linear history.
- Never force-push `main`, and never commit secrets, private keys, `.env` credentials, or local database dumps.

## 5. Recommended Ruleset Baseline / 推荐分支保护基线

Configure an organization-level or repository-level Ruleset targeting `main`:

- Restrict deletions
- Block force pushes
- Require a pull request before merging
- Require status checks to pass before merging (require branches to be up to date)
  - For full-stack monorepos using path-filtered CI, require the single unified **`CI Gate`** status check so skipped stack jobs (e.g., skipping Rust checks on a web-only PR) never block merges.
