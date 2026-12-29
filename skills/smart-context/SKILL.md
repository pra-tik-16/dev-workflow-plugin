---
name: smart-context
description: Loads only the exact files, schemas, and docs needed for the current task.
---

# Smart Context

Keep context lean so decisions stay accurate.

## Rules
1. Read only the files directly tied to the current slice (spec, target module, and its tests).
2. Check existing project patterns and naming conventions before writing new code.
3. Do not pull in unrelated modules or dump entire folders into context.