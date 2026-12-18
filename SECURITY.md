# Security Policy

## Scope

This policy applies to all public and private repositories under the **Zisul** GitHub organization.

## Reporting a Vulnerability

Do **not** open a public GitHub Issue or Pull Request for an unpatched security vulnerability.

Instead, report vulnerabilities privately through GitHub Private Vulnerability Reporting on the affected repository:

1. Open the affected repository on GitHub.
2. Go to **Security** → **Advisories** → **Report a vulnerability**.
3. Include the affected repository, steps to reproduce, impact assessment, and any suggested remediation.

## Credential & Secret Hygiene

- Never commit API keys, signing keys, OAuth client secrets, `.env` files with live credentials, or private certificates into any repository.
- Rotate any accidentally exposed secret immediately and purge it before continuing work.
- All GitHub Actions workflows must declare minimal explicit `permissions` (defaulting to `contents: read`).
