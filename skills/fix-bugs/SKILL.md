---
name: fix-bugs
description: Debugs issues systematically by finding the root cause and locking in a regression test.
---

# Fix Bugs

Never patch symptoms blindly. Fix the root cause once.

## Steps
1. **Reproduce:** Confirm the exact steps, inputs, and error output that trigger the bug.
2. **Write a Failing Test:** Capture the bug in an automated test first.
3. **Trace Root Cause:** Inspect logs, stack traces, and state transitions until you know *why* it failed.
4. **Fix & Verify:** Apply the smallest clean fix, confirm the new test passes, and run the full test suite to ensure no regressions.