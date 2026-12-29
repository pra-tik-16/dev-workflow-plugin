---
name: ui-build
description: Builds clean, responsive interfaces modeled after top-tier products (Apple, Stripe, Linear) with zero generic AI tropes.
---

# UI Build

Hold every screen to real product-design standards (Apple, Stripe, Linear).

## Anti-AI-Slop Rules
- **No decorative gimmicks:** Ban loud decorative gradients, glowing background blobs, and generic floating hype badges.
- **No emojis as UI icons:** Use a single, consistent SVG icon set (e.g., Lucide, Heroicons, SF Symbols).
- **No card-in-card clutter:** Use whitespace, alignment, and subtle 1px borders to group content instead of stacking boxes inside boxes.
- **No hype copy:** Write clear, direct, honest product copy.

## Design System Rules
1. **Spacing:** Use a strict 4px/8px spacing scale (`4, 8, 12, 16, 24, 32, 48px`) with generous whitespace.
2. **Typography:** Max 2 font families (one clean sans-serif for UI, optional monospace for code/numbers). Use 2–3 weights (`400` regular, `500` medium, `600` semibold) and clear visual hierarchy.
3. **Color:** Neutral surfaces (crisp light or true dark charcoal), muted secondary text, and **one** primary brand accent reserved for key actions.
4. **Real States:** Always build intentional **empty**, **loading**, and **error** states—never just the happy path.
5. **Responsive & Touch-Ready:** Test mobile and desktop layouts; keep interactive targets at least 44px high on touch screens.