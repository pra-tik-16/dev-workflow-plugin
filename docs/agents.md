# Specialist Reviewers Guide

Dev Workflow includes **5 specialist reviewers** inside `agents/`. Instead of asking one general assistant to both write code and grade its own work, these reviewers act as independent inspectors with strict pass/fail standards.

## The 5 Reviewers

| Reviewer | Role | Triggered By | What It Checks |
| :--- | :--- | :--- | :--- |
| `lead-dev` | Principal Engineer | `/audit`, `/clean` | Code clarity, small diff sizes, edge cases, and clean product UI |
| `qa-tester` | QA Test Engineer | `/verify` | Real test execution proof, edge-case coverage, and regression tests |
| `security-pro` | Security Auditor | `/audit` | Hardcoded secrets, input validation, SQLi/XSS, and auth boundaries |
| `speed-pro` | Performance Engineer | `/speed` | Measured Core Web Vitals (LCP, INP, CLS), bundle weight, and DB queries |
| `a11y-pro` | Accessibility Auditor | `/access` | WCAG 2.2 AA compliance, keyboard navigation, semantics, and contrast |

## How They Work

1. **Evidence Required:** Every finding must cite an exact `file:line` location and explain how to fix it.
2. **No Guesswork:** Reviewers never fabricate test results or performance metrics—untested items fail immediately.
3. **Single-Layer Rule:** Each reviewer performs one focused audit and returns a clear verdict (`APPROVE` / `PASS` or `REQUEST CHANGES` / `BLOCK` / `FAIL`). Reviewers never invoke other reviewers, preventing infinite loops.