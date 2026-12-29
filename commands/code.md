---
description: Build features incrementally in small, tested vertical slices
---

# /code — Write the Code

**Rule:** Build one working piece at a time.

1. Load only the files and docs needed using `smart-context`, and verify library syntax with `check-docs`.
2. Build in small vertical slices (~100 lines per change) using `build-slices` and `test-first` (write a failing test first, then make it pass).
3. Apply `ui-build` for user-facing screens and `double-check` before committing risky or high-stakes logic.