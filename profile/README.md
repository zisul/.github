<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/zisul/.github/main/assets/brand/zisul-header-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/zisul/.github/main/assets/brand/zisul-header-light.svg" />
    <img alt="Zisul" src="https://raw.githubusercontent.com/zisul/.github/main/assets/brand/zisul-header-light.svg" height="48" />
  </picture>
</p>

Modular B2B commerce, warehousing, and multi-application operations platform built with Rust, PostgreSQL, TypeScript, and Python/MCP tooling.

面向多应用协同的模块化 B2B 电商、仓储与运营平台底座，基于 Rust、PostgreSQL、TypeScript 与 Python/MCP 技术栈构建。

## Architecture Principles / 架构原则

- **Day-1 Multi-Tenant Isolation / 从第一天起的多租户隔离**：All core aggregates, inventory ledgers, orders, and API credentials are scoped by an explicit `tenant_id` boundary, supporting single-tenant self-operation first and seamless multi-tenant expansion later.
- **Standard OIDC SSO + Local Authorization / 标准 OIDC 单点登录 + 本地授权**：Human authentication delegates to a vendor-agnostic OIDC IdP via BFF (`HttpOnly` cookies + PKCE S256), while each application enforces local roles and permissions; machines and integrations use scoped API keys or OAuth2 client credentials.
- **Strongly Typed Transactional Kernels / 强类型事务内核**：Minor-unit integer money arithmetic, explicit lifecycle state machines, idempotent mutations, and transactional outboxes.
- **Single-Binary Services / 单二进制交付**：Predictable latency, low memory footprint, and clean container deployment across commerce, WMS, and operational tools.

## Technology Baseline / 技术栈基线

| Layer / 层级 | Stack / 选型 | CI Baseline / 质量基线 |
| :--- | :--- | :--- |
| Backend / 后端服务 | Rust (Cargo Workspace) · PostgreSQL | `rustfmt` · `clippy -D warnings` · unit & doc tests |
| Web / 前端应用 | TypeScript · `pnpm` · Turborepo | format check · lint · typecheck · tests · build |
| Automation & MCP / 自动化与 MCP | Python 3.12+ | `ruff` / lint · optional typecheck · `pytest` / `unittest` |
| Delivery / 交付与治理 | GitHub Actions · Conventional Commits | Minimal `permissions` · SHA256-pinned linters · Rulesets |

## Governance, CI & Assets / 治理、共享 CI 与品牌资产

| Area / 模块 | Link / 入口 | Description / 说明 |
| :--- | :--- | :--- |
| Standards / 工程规范 | [CONTRIBUTING.md](https://github.com/zisul/.github/blob/main/CONTRIBUTING.md) · [VERSIONING.md](https://github.com/zisul/.github/blob/main/VERSIONING.md) | Repository layout, multi-tenant review, SemVer 2.0.0, and PR gates |
| Security / 安全策略 | [SECURITY.md](https://github.com/zisul/.github/blob/main/SECURITY.md) | Private vulnerability reporting, response SLA, and CI hardening |
| Community / 社区准则 | [CODE_OF_CONDUCT.md](https://github.com/zisul/.github/blob/main/CODE_OF_CONDUCT.md) · [SUPPORT.md](https://github.com/zisul/.github/blob/main/SUPPORT.md) | Collaboration expectations and issue triage channels |
| Shared CI / 复用工作流 | [zisul/.github](https://github.com/zisul/.github) · [CHANGELOG.md](https://github.com/zisul/.github/blob/main/CHANGELOG.md) | Reusable Rust, Node.js, Python, PR-hygiene, and SemVer release workflows (`@v1`) |
| Brand Kit / 品牌资产 | [assets/brand](https://github.com/zisul/.github/tree/main/assets/brand) | Official flat anti-aliased SVGs, supersampled PNG/ICO kit, and color palette |
