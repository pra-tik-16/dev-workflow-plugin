---
description: Prove the code works with automated tests and runtime checks
---

# /verify — Verify It Works

**Rule:** Show proof with real tests.

1. Run unit, integration, and end-to-end checks using `test-first` and `references/test-guide.md`.
2. For web apps, inspect live DOM, console logs, and network requests with `browser-check`.
3. If anything fails, follow `fix-bugs` (reproduce, isolate, reduce, fix, add regression test) and validate coverage with the `qa-tester` reviewer.