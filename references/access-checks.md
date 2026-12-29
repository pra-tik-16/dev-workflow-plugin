# Accessibility Checklist (WCAG 2.2 AA)

- [ ] **Automated Smoke Test:** Zero violations in `axe-core` or `pa11y`.
- [ ] **Keyboard Only:** Full `Tab` navigation, visible focus rings, zero keyboard traps, working `Enter`/`Space`/`Escape`.
- [ ] **Semantics:** One `<h1>` per page, logical heading order, native `<button>`/`<a>`/`<label>` elements, meaningful `alt` text.
- [ ] **Contrast & Zoom:** ≥ 4.5:1 normal text, ≥ 3:1 large text/UI controls; usable at 200% zoom with no horizontal scroll.
- [ ] **Targets & Dragging:** Minimum 24×24px pointer targets; any drag action has a single-click alternative.