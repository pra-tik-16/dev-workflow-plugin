---
name: task-list
description: Breaks an approved spec into small, ordered, independently testable tasks.
---

# Task List

Split big features into small vertical slices that can be built and verified one by one.

## Rules
1. Every task must be small enough to complete in ~100 lines of code.
2. Order tasks by dependency (foundation/data → core logic → UI → polish).
3. Include **exact acceptance criteria** and a **verification command** for each task.
4. Never bundle unrelated refactors into feature tasks.