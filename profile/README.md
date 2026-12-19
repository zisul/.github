<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/zisul/.github/main/assets/brand/zisul-header-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/zisul/.github/main/assets/brand/zisul-header-light.svg" />
    <img alt="Zisul" src="https://raw.githubusercontent.com/zisul/.github/main/assets/brand/zisul-header-light.svg" height="44" />
  </picture>
</p>

Modular B2B commerce, warehousing, and multi-application operations platform built with Rust, PostgreSQL, and modern web tooling.

面向多应用协同的模块化 B2B 电商、仓储与运营平台底座，基于 Rust、PostgreSQL 与现代 Web 技术栈构建。

## Architecture Principles / 架构原则

- **Day-1 Multi-Tenant Isolation / 从第一天起的多租户隔离**：All core aggregates, inventory ledgers, orders, and API credentials are scoped by an explicit `tenant_id` boundary, supporting single-tenant self-operation first and seamless multi-tenant expansion later.
- **Standard OIDC SSO + Local Authorization / 标准 OIDC 单点登录 + 本地授权**：Human authentication delegates to a vendor-agnostic OIDC IdP via BFF (`HttpOnly` cookies + PKCE S256), while each application enforces local roles and permissions; machines and integrations use scoped API keys or OAuth2 client credentials.
- **Strongly Typed Transactional Kernels / 强类型事务内核**：Minor-unit integer money arithmetic, explicit lifecycle state machines, idempotent mutations, and transactional outboxes.
- **Single-Binary Services / 单二进制交付**：Predictable latency, low memory footprint, and clean container deployment across commerce, WMS, and operational tools.

## Governance & Standards / 治理与规范

- [Repository & Engineering Standards / 仓库与工程规范](https://github.com/zisul/.github/blob/main/CONTRIBUTING.md) — Naming, branching, Conventional Commits, PR gates, and ruleset baselines
- [Security Policy / 安全策略](https://github.com/zisul/.github/blob/main/SECURITY.md) — Private vulnerability disclosure and secret-hygiene rules
- [Shared CI & Templates / 共享 CI 与模板](https://github.com/zisul/.github) — Reusable Rust and Node.js GitHub Actions workflows and starter templates
- [Brand Assets / 品牌视觉资产](https://github.com/zisul/.github/tree/main/assets/brand) — Official Zisul v2 vector logos, icons, favicon, and organization avatar
