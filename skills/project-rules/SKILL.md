---
name: project-rules
description: Establishes project-wide coding standards, test bars, and quality constraints in CONSTRAINTS.md.
---

# Project Rules

Decide quality standards once and enforce them everywhere.

## Steps
1. Define tech stack, formatter, linter, test framework, and build commands.
2. Set hard rules: max diff size (~100–150 lines), zero skipped tests, no hardcoded secrets, and clean UI standards.
3. Save these standards to `CONSTRAINTS.md` and align them with `references/done-rules.md`.
4. Never disable lint rules or weaken assertions to force a green build.