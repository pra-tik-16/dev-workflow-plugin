---
name: safe-upgrade
description: Executes database migrations, API changes, and dependency upgrades without downtime or data loss.
---

# Safe Upgrade

Never break live users during an upgrade.

## Rules
1. **Expand-Contract Migrations:** Add new columns/fields first, backfill data, switch reads/writes, then drop old fields in a later release.
2. **Backwards Compatibility:** Keep old API contracts working until clients have migrated.
3. **Rollback Plan:** Confirm every migration or release has a tested, reversible rollback path.
4. **Upgrade in Small Steps:** Update major dependencies one at a time and run the full test suite after each.