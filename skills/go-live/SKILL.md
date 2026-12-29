---
name: go-live
description: Runs the final pre-release checklist, staged rollout, and post-deploy smoke verification.
---

# Go Live

Small, frequent releases are safer than giant launches.

## Checklist
1. **Pre-Flight:** Confirm `/verify` and `/audit` passed, CI is green, and `references/done-rules.md` is met.
2. **Release Notes:** Tag the version (SemVer) and document user-facing changes and migrations.
3. **Smoke Test Live:** After deploy, verify `/health`, check live logs for errors, and test the core user flow in production.
4. **Monitor & Ready to Rollback:** Watch error rates and latency for 15–30 minutes; roll back immediately if regressions appear.