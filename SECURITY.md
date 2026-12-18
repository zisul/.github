# Security Policy / 安全策略

## Scope / 适用范围

This policy applies to all public and private repositories under the **Zisul** GitHub organization.

本策略适用于 **Zisul** GitHub 组织下的所有公开与私有仓库。

## Reporting a Vulnerability / 漏洞报告方式

Do **not** open a public GitHub Issue or Pull Request for an unpatched security vulnerability.

请**勿**针对尚未修复的安全漏洞创建公开的 GitHub Issue 或 Pull Request。

Instead, report vulnerabilities privately through GitHub Private Vulnerability Reporting on the affected repository:

请通过受影响仓库的 GitHub 私有漏洞报告（Private Vulnerability Reporting）通道提交报告：

1. Open the affected repository on GitHub. / 在 GitHub 上打开受影响的仓库。
2. Go to **Security** → **Advisories** → **Report a vulnerability**. / 进入 **Security** → **Advisories** → **Report a vulnerability**。
3. Include the affected repository, steps to reproduce, impact assessment, and any suggested remediation. / 附上受影响仓库、复现步骤、影响评估及修复建议（如适用）。

## Credential & Secret Hygiene / 凭证与密钥卫生

- Never commit API keys, signing keys, OAuth client secrets, `.env` files with live credentials, or private certificates into any repository.
  严禁向任何仓库提交 API 密钥、签名密钥、OAuth 客户端密钥、包含真实凭证的 `.env` 文件或私钥证书。
- Rotate any accidentally exposed secret immediately and purge it before continuing work.
  一旦发生密钥意外泄露，必须立即轮换凭证并在继续开发前彻底清理。
- All GitHub Actions workflows must declare minimal explicit `permissions` (defaulting to `contents: read`).
  所有 GitHub Actions 工作流必须声明最小化的显式 `permissions`（默认为 `contents: read`）。
- Enable GitHub organization-level **Secret Scanning**, **Push Protection**, and **Private Vulnerability Reporting** in **Settings → Code security** to enforce secret hygiene automatically.
  建议在 GitHub 组织 **Settings → Code security** 中开启 **Secret Scanning**、**Push Protection** 与 **Private Vulnerability Reporting**，将密钥防线落到平台强制拦截。
