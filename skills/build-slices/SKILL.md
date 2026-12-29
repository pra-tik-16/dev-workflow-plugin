---
name: build-slices
description: Builds features in small, working vertical slices (~100 lines) instead of giant dumps.
---

# Build Slices

Ship one working, tested piece at a time.

## Rules
1. Pick the smallest vertical slice from the task list that compiles and runs end-to-end.
2. Keep each change around ~100–150 lines.
3. Run tests and linters after every slice before starting the next one.
4. Never leave half-finished or commented-out code behind.