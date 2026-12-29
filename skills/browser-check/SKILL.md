---
name: browser-check
description: Verifies live frontend behavior, console health, network requests, and responsive layouts in a real browser.
---

# Browser Check

Unit tests do not prove a UI actually works for a real user.

## Checklist
1. **Happy & Failure Flows:** Click through core user journeys and trigger invalid/empty states.
2. **Console & Network:** Confirm zero uncaught console errors, zero React/framework warnings, and zero unexpected `4xx`/`5xx` network requests.
3. **Responsive Check:** Verify both desktop and mobile viewports with zero horizontal overflow or overlapping elements.
4. **Visual Craft:** Confirm spacing, alignment, and loading/empty states match `ui-build` standards.