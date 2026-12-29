---
name: task-router
description: Picks the right playbook and rules for the current development task.
---

# Dev Workflow — Rules & Command Guide

Follow a clear 10-step workflow using **10 commands**, **25 playbooks**, **5 reviewers**, and **7 checklists**.

## Commands
| Goal | Command | Rule | Playbooks & Reviewers Used |
| :--- | :--- | :--- | :--- |
| Write down what to build | `/define` | Write the plan before coding | `ask-first`, `shape-idea`, `write-spec` |
| Set project standards | `/rules` | Set rules once, follow them everywhere | `project-rules`, `done-rules.md` |
| Break work into tasks | `/tasks` | Small, clear steps | `task-list`, `api-design` |
| Write the code | `/code` | Build one working piece at a time | `build-slices`, `test-first`, `smart-context`, `check-docs`, `double-check`, `ui-build` |
| Verify it works | `/verify` | Show proof with real tests | `test-first`, `browser-check`, `fix-bugs`, `qa-tester` |
| Check before merging | `/audit` | Leave code cleaner than you found it | `code-audit`, `lock-down`, `lead-dev`, `security-pro` |
| Check page speed | `/speed` | Measure first, optimize second | `speed-up`, `speed-pro`, `speed-checks.md` |
| Check accessibility | `/access` | Automated scans miss half the issues | `a11y-fix`, `a11y-pro`, `access-checks.md` |
| Clean up messy code | `/clean` | Simple code beats clever code | `clean-code`, `lead-dev` |
| Release to users | `/release` | Small, frequent releases are safer | `git-habits`, `auto-deploy`, `safe-upgrade`, `clear-docs`, `live-logs`, `go-live` |

## Basic Rules
1. **Define first:** Confirm what you are building and how to verify it before editing files.
2. **Keep changes small:** Aim for ~100 lines per change and test each step before moving on.
3. **Show proof:** Never mark a task done without running tests, linters, or live checks.
4. **One reviewer at a time:** Reviewers (`lead-dev`, `qa-tester`, `security-pro`, `speed-pro`, `a11y-pro`) do focused checks and do not call other reviewers.
5. **Read checklists when needed:** Open files from `references/` during testing, audits, and releases.