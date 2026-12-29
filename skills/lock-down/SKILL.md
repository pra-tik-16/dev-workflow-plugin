---
name: lock-down
description: Hardens code against OWASP Top 10 risks, secret leaks, and broken access controls.
---

# Lock Down

Audit every trust boundary using `references/security-checks.md`.

## Rules
1. **Zero Secrets:** Scan for hardcoded API keys, tokens, passwords, or secrets in code and logs.
2. **Validate Inputs:** Confirm every external input (params, body, headers, uploads) is validated with strict schemas.
3. **Verify AuthN & AuthZ:** Ensure protected endpoints check both identity and resource ownership.
4. **Harden Config & Deps:** Check parameterized queries, output escaping, strict CORS, security headers, and dependency audits.