---
name: clean-code
description: Simplifies messy, duplicated, or deeply nested code without changing external behavior.
---

# Clean Code

Simple, readable code beats clever code every time.

## Rules
1. **Tests First:** Confirm existing tests pass before refactoring anything.
2. **Flatten & Name Clearly:** Use early returns to remove deep nesting, split oversized functions, and replace vague names.
3. **Delete Dead Weight:** Remove unused imports, commented-out code, and redundant abstractions.
4. **Zero Behavior Drift:** Refactor structure only—never mix new features into a `/clean` pass. Re-run all tests afterward.