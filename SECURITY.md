# Security Policy / 安全策略

## Scope & Supported Versions / 适用范围与支持版本

This policy applies to all public and private repositories under the **Zisul** GitHub organization.

本策略适用于 **Zisul** GitHub 组织下的所有公开与私有仓库。

| Branch / Release | Supported / 安全支持 |
| :--- | :--- |
| `main` & latest tagged release | Yes / 支持 |
| Older unmaintained branches/tags | No / 不支持（请升级至最新版本） |

## Reporting a Vulnerability / 漏洞报告方式

Do **not** open a public GitHub Issue or Pull Request for an unpatched security vulnerability.

请**勿**针对尚未修复的安全漏洞创建公开的 GitHub Issue 或 Pull Request。

Instead, report vulnerabilities privately through GitHub Private Vulnerability Reporting on the affected repository:

1. Open the affected repository on GitHub. / 在 GitHub 上打开受影响的仓库。
2. Go to **Security** → **Advisories** → **Report a vulnerability**. / 进入 **Security** → **Advisories** → **Report a vulnerability**。
3. Include the affected repository, commit/version, steps to reproduce, impact assessment, and any suggested remediation. / 附上受影响仓库、版本、复现步骤、影响评估及修复建议（如适用）。

## Response SLA / 响应目标周期

| Stage / 阶段 | Target / 目标 |
| :--- | :--- |
| Initial acknowledgement / 初始确认 | Within 3 business days / 3 个工作日内 |
| Triage & severity assessment / 评估与分级 | Within 7 business days / 7 个工作日内 |
| Patch & coordinated disclosure / 修复与协调披露 | Critical/High: as soon as safely verifiable; Medium/Low: planned release cycle / 高危优先修复验证，中低危纳入计划版本 |

## Credential & Secret Hygiene / 凭证与密钥卫生

- Never commit API keys, signing keys, OAuth client secrets, `.env` files with live credentials, or private certificates into any repository.
- Rotate any accidentally exposed secret immediately and purge it before continuing work.
- Enable organization-level **Secret Scanning**, **Push Protection**, and **Private Vulnerability Reporting** in **Settings → Code security** to enforce secret hygiene automatically.

## CI & Supply-Chain Hardening / CI 与供应链加固标准

- Every GitHub Actions workflow must declare minimal explicit `permissions` (defaulting to `contents: read`).
- Never interpolate untrusted event fields (e.g., PR titles, branch names, issue bodies) directly into `run:` shell commands; always pass them via `env:` and double-quote shell expansions.
- Prefer short-lived **OIDC** federated credentials over long-lived static cloud/registry secrets.
- Pin third-party binaries downloaded in CI with SHA256 verification (see [`validate.yml`](./.github/workflows/validate.yml)) and keep action versions updated via Dependabot.
