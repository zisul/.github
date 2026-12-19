# Semantic Versioning & Release Policy / 语义化版本与发布规范

All **Zisul** repositories, libraries, services, and reusable GitHub Actions workflows follow [Semantic Versioning 2.0.0](https://semver.org/) (`vMAJOR.MINOR.PATCH`).

**Zisul** 组织下的所有仓库、基础库、服务与可复用 GitHub Actions 工作流统一遵循 [语义化版本 2.0.0](https://semver.org/)（`vMAJOR.MINOR.PATCH`）。

## 1. Version Format / 版本号格式

- **Stable release / 正式版**：`vMAJOR.MINOR.PATCH` (e.g., `v1.0.0`, `v1.2.3`)
- **Pre-release / 预发布版**：`vMAJOR.MINOR.PATCH-<channel>.<n>` (e.g., `v1.1.0-alpha.1`, `v1.1.0-rc.1`)
- **Floating major tag / 浮动主版本标签**（for reusable workflows & GitHub Actions）：`v<MAJOR>` (e.g., `v1`), automatically moved to the latest stable `v1.x.y` release. Pre-releases never move `v<MAJOR>`.
- Exact version tags (`vMAJOR.MINOR.PATCH`) are **immutable** once published. Never delete or force-move a published patch/minor/major release tag.

## 2. Conventional Commits → Version Bump / 提交类型与版本递增

| Commit / PR Type | Example | SemVer Bump |
| :--- | :--- | :--- |
| `!` or `BREAKING CHANGE:` | `feat(ci)!: drop Node 20 input` | **MAJOR** (`v1.2.3` → `v2.0.0`) |
| `feat` | `feat(brand): add dark stacked SVG` | **MINOR** (`v1.2.3` → `v1.3.0`) |
| `fix`, `perf`, `revert` | `fix(brand): eliminate 45° fringe` | **PATCH** (`v1.2.3` → `v1.2.4`) |
| `docs`, `refactor`, `test`, `chore`, `ci`, `build` | `docs: clarify release SLA` | No automatic bump (bundle into next release) |

## 3. Floating Major Tag Strategy (`@v1` vs `@v1.0.0`) / 浮动标签策略

- **Recommended default / 推荐默认**：Reference Zisul reusable workflows at `@v1` so downstream repositories automatically receive backwards-compatible bug fixes and improvements (`v1.0.1`, `v1.1.0`) without manual PR churn.
- **Strict pin / 严格锁定**：High-sensitivity production pipelines may pin an exact immutable tag (`@v1.0.0`) or commit SHA and upgrade intentionally via Renovate / Dependabot.
- Breaking changes always increment the major version (`v2.0.0` / `v2`) so existing `@v1` callers remain unbroken.

## 4. Multi-Stack Version Manifests / 多语言栈版本号同步清单

When cutting a release, keep the Git tag aligned with the repository's version manifest(s):

| Stack / 技术栈 | Manifest / 清单文件 | Notes / 说明 |
| :--- | :--- | :--- |
| **Rust (Cargo Workspace)** | `Cargo.toml` (`[workspace.package].version`) | Match `vX.Y.Z` without leading `v`; keep `Cargo.lock` committed |
| **Node.js / TypeScript (`pnpm`)** | `package.json` (`"version"`) | Use Turborepo/changesets or atomic bump PR for multi-package monorepos |
| **Python / MCP Services** | `pyproject.toml` (`[project].version`) | Keep package metadata and lockfile aligned |
| **Shared Workflows (`zisul/.github`)** | Git tag `vX.Y.Z` + floating `vX` + `CHANGELOG.md` | Published automatically via `.github/workflows/release.yml` |

## 5. Automated Release Workflow / 自动化发布流程

1. Ensure all changes are merged into `main` with green CI.
2. Update `CHANGELOG.md` (and any language manifest version) via PR and merge into `main`.
3. Create and push an annotated SemVer tag from `main`:
   ```bash
   git checkout main && git pull --ff-only
   git tag -a v1.0.0 -m "Release v1.0.0"
   git push origin v1.0.0
   ```
4. The reusable [`semver-release.yml`](./.github/workflows/semver-release.yml) workflow validates SemVer format, checks that the tag commit is reachable from `origin/main`, prevents overwriting existing releases, publishes the GitHub Release with categorized notes (`.github/release.yml`), and optionally advances `v<MAJOR>` on stable releases.

## 6. Recommended Tag Protection Ruleset / 推荐标签保护基线

Configure a Ruleset targeting **tags** matching `v*.*.*` in organization or repository settings:

- Restrict deletions (prevent accidental removal of immutable releases)
- Block force pushes (prevent rewriting published release tags)
- Note: Leave floating major tags (`v*` without dots, e.g. `v1`) outside the immutable `v*.*.*` pattern so `semver-release.yml` can advance them on stable releases.
