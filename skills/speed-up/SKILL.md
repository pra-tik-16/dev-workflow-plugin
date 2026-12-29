---
name: speed-up
description: Measures and optimizes Core Web Vitals, bundle weight, and backend query performance.
---

# Speed Up

Measure first, optimize second. Follow `references/speed-checks.md`.

## Steps
1. **Baseline First:** Capture real metrics (LCP, INP, CLS, bundle size, or API latency) before changing anything. Never guess numbers.
2. **Fix Biggest Bottlenecks:** Compress/preload hero assets, remove render-blocking JS, eliminate layout shifts, and fix N+1 queries or missing DB indexes.
3. **Re-Measure:** Run the exact same measurement after your fix to prove actual improvement.