# Dev Workflow

**Production-grade engineering workflow & skills for AI coding agents.**

Skills encode the workflows, quality gates, and best practices that senior engineers use when building software. Packaged as a cross-tool plugin so **Gemini CLI**, **Claude Code**, and **ChatGPT / Cursor** follow them consistently across every phase of development.

<p align="center">
  <img src="https://img.shields.io/badge/1_Define-3b82f6?style=for-the-badge" alt="Define" />
  <img src="https://img.shields.io/badge/2_Rules-6366f1?style=for-the-badge" alt="Rules" />
  <img src="https://img.shields.io/badge/3_Tasks-ef4444?style=for-the-badge" alt="Tasks" />
  <img src="https://img.shields.io/badge/4_Code-eab308?style=for-the-badge" alt="Code" />
  <img src="https://img.shields.io/badge/5_Verify-22c55e?style=for-the-badge" alt="Verify" />
  <img src="https://img.shields.io/badge/6_Audit-3b82f6?style=for-the-badge" alt="Audit" />
  <img src="https://img.shields.io/badge/7_Clean-f97316?style=for-the-badge" alt="Clean" />
  <img src="https://img.shields.io/badge/8_Release-10b981?style=for-the-badge" alt="Release" />
</p>

---

## New to Plugins? Start Here

By default, AI coding assistants jump straight into writing code, guess missing requirements, dump hundreds of lines at once, and skip tests.

**Think of this plugin like a permanent engineering rulebook you plug into your AI.** Once installed, you get **10 simple `/slash` commands** that guide your AI step by step—from clarifying your idea to building clean interfaces, running real tests, and shipping safely.

---

## Installation

### Gemini CLI
```bash
gemini extensions install [https://github.com/pra-tik-16/dev-workflow-plugin](https://github.com/pra-tik-16/dev-workflow-plugin) --auto-update
```

### Claude Code
```bash
/plugin marketplace add pra-tik-16/dev-workflow-plugin
/plugin install dev-workflow-plugin
```

### ChatGPT Codex, Cursor, or Windsurf
Copy `AGENTS.md`, `skills/`, `agents/`, and `references/` into the root of your project repository. These tools read `AGENTS.md` automatically at the start of every session.

---

## Quick Start (How to Use It)

Run the commands in order whenever you start a new feature or project:

1. **Clarify & write the spec:** `/define Build a personal expense tracker with login and CSV export`
2. **Lock in your stack & standards:** `/rules Use Python Django, SQLite, and minimal UI`
3. **Break into small tasks:** `/tasks`
4. **Build one tested slice at a time:** `/code Start with Task 1` *(repeat `/code Next task` until complete)*
5. **Test, review & ship:** `/verify` → `/audit` → `/release`

---

## Commands

10 slash commands that map to the development lifecycle. Each one activates the right playbooks and reviewers automatically.

| What you're doing | Command | Key principle |
| :--- | :--- | :--- |
| Define what to build | `/define` | Spec before code |
| Set project standards | `/rules` | Decide it once, enforce it everywhere |
| Break work into tasks | `/tasks` | Small, atomic tasks |
| Build incrementally | `/code` | One working slice at a time |
| Prove it works | `/verify` | Tests are proof |
| Review before merge | `/audit` | Leave code cleaner and safer than you found it |
| Audit web performance | `/speed` | Measure first, optimize second |
| Audit accessibility | `/access` | Automation is a smoke test; manual checks complete the audit |
| Simplify messy code | `/clean` | Clarity over cleverness |
| Ship to production | `/release` | Small, frequent releases are safer |

> **Tip:** In Claude Code, if a built-in command shares a name, call the namespaced version (for example, `/dev-workflow:audit`).

---

## All 26 Skills

The commands above are entry points. The pack includes **26 skills total** — 25 lifecycle playbooks plus the `task-router` meta-skill. Each skill is a structured workflow with clear steps and verification gates. You can also reference any skill directly.

### Meta — Discover which skill applies

| Skill | What It Does | Use When |
| :--- | :--- | :--- |
| [task-router](./skills/task-router/SKILL.md) | Maps incoming work to the right playbook and defines shared operating rules | Starting a session or deciding which workflow applies |

### Define — Clarify what to build & set standards

| Skill | What It Does | Use When |
| :--- | :--- | :--- |
| [ask-first](./skills/ask-first/SKILL.md) | One-question-at-a-time interview that clarifies what you actually want until ~95% clear | The request is vague or missing key requirements |
| [shape-idea](./skills/shape-idea/SKILL.md) | Turns rough concepts into structured approaches with clear trade-offs | You have an early idea that needs options explored |
| [write-spec](./skills/write-spec/SKILL.md) | Writes a complete `SPEC.md` covering goals, flows, file layout, contracts, and edge cases | Starting a new project, feature, or major change |
| [project-rules](./skills/project-rules/SKILL.md) | Establishes tech stack, quality bar, and diff limits in `CONSTRAINTS.md` | No project standards are written down yet |

### Plan — Break work into small steps

| Skill | What It Does | Use When |
| :--- | :--- | :--- |
| [task-list](./skills/task-list/SKILL.md) | Splits an approved spec into ordered, independently testable ~100-line tasks | Ready to turn a spec into an actionable build plan |
| [api-design](./skills/api-design/SKILL.md) | Designs clean, predictable, versioned REST APIs with strict validation contracts | Creating or updating backend endpoints |

### Build — Write clean code & product-grade UI

| Skill | What It Does | Use When |
| :--- | :--- | :--- |
| [build-slices](./skills/build-slices/SKILL.md) | Implements features in small, working vertical slices (~100–150 lines) | Writing code for any task |
| [smart-context](./skills/smart-context/SKILL.md) | Loads only the exact files and schemas needed for the current task | Keeping AI focus sharp and avoiding context bloat |
| [check-docs](./skills/check-docs/SKILL.md) | Verifies library versions and API syntax against official docs before coding | Working with frameworks, packages, or external SDKs |
| [double-check](./skills/double-check/SKILL.md) | Stress-tests failure paths, concurrency, and data safety before committing | Touching auth, payments, state changes, or risky logic |
| [ui-build](./skills/ui-build/SKILL.md) | Enforces clean Apple/Stripe/Linear-style spacing, typography, and real states (no AI clutter) | Building any frontend screen or component |

### Test & Fix — Prove everything works

| Skill | What It Does | Use When |
| :--- | :--- | :--- |
| [test-first](./skills/test-first/SKILL.md) | Enforces Red-Green-Refactor TDD and requires real passing test output | Building features or verifying behavior |
| [browser-check](./skills/browser-check/SKILL.md) | Verifies live UI flows, console health, network requests, and mobile responsiveness | Checking frontend changes in a real browser |
| [fix-bugs](./skills/fix-bugs/SKILL.md) | Reproduces bugs with a failing test first, traces root cause, and locks in a regression guard | Debugging broken behavior or test failures |

### Review & Audit — Check quality, security, speed & accessibility

| Skill | What It Does | Use When |
| :--- | :--- | :--- |
| [code-audit](./skills/code-audit/SKILL.md) | Audits diff size, logic clarity, UI craft, and `done-rules.md` with `file:line` evidence | Reviewing changes before merging |
| [lock-down](./skills/lock-down/SKILL.md) | Audits secrets, input validation, SQLi/XSS, and AuthN/AuthZ against `security-checks.md` | Reviewing auth, APIs, or pre-release code |
| [speed-up](./skills/speed-up/SKILL.md) | Measures real Core Web Vitals (LCP, INP, CLS) and query latency before optimizing | Investigating slow pages or API endpoints |
| [a11y-fix](./skills/a11y-fix/SKILL.md) | Audits WCAG 2.2 AA compliance across keyboard flow, semantics, contrast, and 200% zoom | Auditing or fixing frontend accessibility |

### Simplify — Keep code readable

| Skill | What It Does | Use When |
| :--- | :--- | :--- |
| [clean-code](./skills/clean-code/SKILL.md) | Flattens nesting, improves naming, and removes dead code without changing behavior | Refactoring complex or messy modules |

### Ship — Release & monitor safely

| Skill | What It Does | Use When |
| :--- | :--- | :--- |
| [git-habits](./skills/git-habits/SKILL.md) | Enforces short-lived branches, atomic Conventional Commits, and clean PRs | Committing code or opening pull requests |
| [auto-deploy](./skills/auto-deploy/SKILL.md) | Sets up CI/CD gates for lint, tests, security audits, and zero-secret builds | Configuring automated build and deploy pipelines |
| [safe-upgrade](./skills/safe-upgrade/SKILL.md) | Executes expand-contract DB migrations and dependency upgrades with rollback plans | Updating schemas, APIs, or major packages |
| [clear-docs](./skills/clear-docs/SKILL.md) | Keeps READMEs, setup instructions, and changelogs synced with code changes | Shipping new features or config changes |
| [live-logs](./skills/live-logs/SKILL.md) | Configures structured JSON logs, RED metrics, `/health` checks, and alerts | Preparing services for production observability |
| [go-live](./skills/go-live/SKILL.md) | Runs final pre-flight checks, version tagging, post-deploy smoke tests, and monitoring | Releasing software to live users |

---

## Specialist Reviewers

5 independent reviewer agents inside `agents/` enforce pass/fail quality gates using checklists from `references/`:

| Reviewer | Role | Triggered By | Focus |
| :--- | :--- | :--- | :--- |
| [lead-dev](./agents/lead-dev.md) | Principal Engineer | `/audit`, `/clean` | Code clarity, ~150-line diff discipline, edge cases, and UI craft |
| [qa-tester](./agents/qa-tester.md) | QA Test Engineer | `/verify` | Executed test proof, edge-case coverage, and anti-cheat checks |
| [security-pro](./agents/security-pro.md) | Security Auditor | `/audit` | Zero secrets, input validation, OWASP Top 10, and access control |
| [speed-pro](./agents/speed-pro.md) | Performance Engineer | `/speed` | Measured Core Web Vitals, bundle budgets, and N+1 query elimination |
| [a11y-pro](./agents/a11y-pro.md) | Accessibility Auditor | `/access` | WCAG 2.2 AA conformance across keyboard, screen reader, and contrast |

---

## Why This Exists

AI coding agents default to the shortest path—which often means skipping specs, writing giant unreviewed diffs, generating generic UI templates, and declaring tasks done without running tests.

**Dev Workflow** embeds proven engineering discipline directly into every step:
- **Spec before code:** Clarify requirements and edge cases before creating files.
- **Small vertical slices:** Build and test ~100–150 lines at a time so bugs are caught immediately.
- **Shift-left verification:** Test at every stage instead of debugging everything at the end.
- **Product-grade UI craft:** Clean spacing, typography, and real loading/empty/error states instead of decorative AI clutter.

---

## Contributing

Skills should be **specific** (clear step-by-step actions, not vague advice), **verifiable** (concrete pass/fail exit criteria), and **minimal** (only what the agent needs to execute cleanly).

1. Fork this repository and create a feature branch (`feat/new-skill`).
2. Add or update the playbook inside `skills/<skill-name>/SKILL.md` with valid YAML frontmatter (`name` and `description`).
3. Update the skill table in `README.md` and `GEMINI.md` / `AGENTS.md` if adding a new workflow.
4. Open a pull request with a brief summary of what the skill improves.

---

## Team

`dev-workflow-plugin` is built and maintained by:

| | Name | GitHub | Role |
| :---: | :--- | :--- | :--- |
| <img src="https://github.com/pra-tik-16.png" width="55" alt="Pratik Suresh Nalawade" /> | **Pratik Suresh Nalawade** | [@pra-tik-16](https://github.com/pra-tik-16) | Creator |
---

## License

[MIT](./LICENSE) — free to use, share, and customize in your projects, teams, and tools.
