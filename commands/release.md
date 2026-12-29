---
description: Prepare documentation, monitoring, and safe deployment to production
---

# /release — Release to Users

**Rule:** Small, frequent releases are safer.

1. Verify clean commits and CI checks with `git-habits` and `auto-deploy`.
2. If retiring old code or migrating data, follow `safe-upgrade`; update architecture notes and guides with `clear-docs`.
3. Verify logs, metrics, and alerts using `live-logs` and `references/log-checks.md`, then execute `go-live` (staged rollout and rollback plan).