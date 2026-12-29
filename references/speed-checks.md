# Web Performance Checklist

## Core Web Vitals Targets (75th Percentile)
- **LCP (Loading):** ≤ 2.5s
- **INP (Responsiveness):** ≤ 200ms
- **CLS (Visual Stability):** ≤ 0.1

## Checks
- [ ] Measure baseline before optimizing (Lighthouse, DevTools Performance, or CrUX).
- [ ] Compress images (WebP/AVIF), set explicit `width`/`height`, and preload the LCP hero asset.
- [ ] Eliminate render-blocking scripts, unused JS, and long main-thread tasks (> 50ms).
- [ ] Eliminate N+1 database queries, add missing indexes, and compress API responses.
- [ ] Re-measure after changes to confirm improvement.