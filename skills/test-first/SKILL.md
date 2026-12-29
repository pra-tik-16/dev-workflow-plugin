---
name: test-first
description: Enforces Test-Driven Development (Red-Green-Refactor) and real test proof before marking work done.
---

# Test First

Write the test before or alongside every slice, following `references/test-guide.md`.

## Workflow
1. **Red:** Write a failing test that proves the requirement or reproduces the bug.
2. **Green:** Write the smallest amount of clean code needed to make the test pass.
3. **Refactor:** Simplify the code while keeping all tests green.
4. **Prove It:** Run the exact test command and show real passing output—never skip, delete, or weaken assertions.