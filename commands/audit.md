---
description: Review code quality and security before merging
---

# /audit — Check Before Merging

**Rule:** Leave code cleaner than you found it.

1. Run a structured quality review using `code-audit` and the `lead-dev` reviewer.
2. Check input validation, auth, secrets, and dependencies using `lock-down`, `security-pro`, and `references/security-checks.md`.
3. Confirm all items in `references/done-rules.md` pass before merging.