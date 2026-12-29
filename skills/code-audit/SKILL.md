---
name: code-audit
description: Performs a pre-merge code review against project standards, diff discipline, and done rules.
---

# Code Audit

Leave the codebase cleaner than you found it. Check against `references/done-rules.md`.

## Steps
1. **Check Scope:** Confirm the diff is focused (~100–150 lines) with no unrelated changes or leftover debug logs.
2. **Review Logic & Clarity:** Verify edge cases, error handling, clear naming, and flat control flow.
3. **Check UI Craft (Frontend):** Confirm zero generic AI tropes and proper empty/loading/error states.
4. **Enforce Evidence:** Cite exact `file:line` references and label findings `[BLOCKER]`, `[MAJOR]`, or `[NIT]`.