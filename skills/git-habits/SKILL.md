---
name: git-habits
description: Enforces clean Git branching, small atomic commits, and clear pull request descriptions.
---

# Git Habits

Keep Git history clean, readable, and easy to revert.

## Rules
1. **Short-Lived Branches:** Branch off `main` with clear names (`feat/login-api`, `fix/empty-cart`).
2. **Atomic Commits:** One logical change per commit; use Conventional Commits (`feat:`, `fix:`, `refactor:`, `docs:`, `test:`).
3. **Clean PRs:** Include a short summary, exact test commands run, and screenshots for UI changes.
4. **Never Force-Push `main`:** Always merge through reviewed PRs with passing CI.