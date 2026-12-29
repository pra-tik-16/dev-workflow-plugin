# Multi-Agent Orchestration Rules

## Core Rule: Personas Never Invoke Personas
Reviewers (`lead-dev`, `qa-tester`, `security-pro`, `speed-pro`, `a11y-pro`) run one focused audit and return a verdict. They never spawn or chain other reviewers.

## Approved Patterns
1. **Sequential Gate:** `/code` → `/verify` (`qa-tester`) → `/audit` (`lead-dev`, `security-pro`) → `/release`.
2. **Parallel Independent Audits:** Run `speed-pro` and `a11y-pro` side by side on the same PR, then merge findings.

## Anti-Patterns
- Recursive reviewer loops or reviewers rewriting large features directly.
- Skipping `/verify` before calling `/audit` or `/release`.