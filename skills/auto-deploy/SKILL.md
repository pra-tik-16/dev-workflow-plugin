---
name: auto-deploy
description: Sets up reliable CI/CD pipelines with automated lint, test, build, and deployment gates.
---

# Auto Deploy

Automate every check so broken code cannot reach production.

## Pipeline Gates
1. **Lint & Typecheck:** Fail fast on formatting, lint, or type errors.
2. **Test Suite:** Run unit and integration tests on every PR.
3. **Security & Build:** Run dependency audit and verify a clean production build.
4. **Zero-Secret Config:** Inject secrets via environment variables or CI secret stores—never commit `.env` files.