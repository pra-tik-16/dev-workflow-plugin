---
name: double-check
description: Challenges risky logic, state changes, and edge cases before committing code.
---

# Double Check

Pause and stress-test high-stakes code before calling it done.

## What to Challenge
1. **Failure Paths:** What happens if the network drops, input is empty, or a database write fails?
2. **State & Concurrency:** Could double-clicks, retries, or race conditions corrupt data?
3. **Security & Data Loss:** Could this leak sensitive data or overwrite existing records?
4. **Simplicity:** Is there a simpler way to write this with fewer moving parts?