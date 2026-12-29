---
name: a11y-fix
description: Audits and fixes WCAG 2.2 AA accessibility issues across keyboard, screen-reader, and visual contrast checks.
---

# Accessibility Fix

Automated scans miss half of real accessibility issues. Follow `references/access-checks.md`.

## Steps
1. **Automated Scan:** Run `axe-core` or `pa11y` as a baseline smoke test.
2. **Keyboard Check:** Verify `Tab` order, visible focus rings, `Enter`/`Space`/`Escape` handling, and zero keyboard traps.
3. **Semantics & Contrast:** Use native HTML (`<button>`, `<a>`, `<label>`), proper heading order, `alt` text, and WCAG AA contrast (4.5:1 normal, 3:1 large).
4. **Verify at 200% Zoom:** Confirm text scales cleanly with no horizontal scrolling or clipped controls.