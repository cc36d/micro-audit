# Lateralus Landing Page Audit

Source: `https://lateralus.dev/`

Generated: 2026-12-07

## Summary

| View | Accessibility score | Load | Transfer | Horizontal overflow |
|---|---:|---:|---:|---|
| Desktop 1440px | 86 | 2490 ms | 158 KB | No |
| Mobile 375px | 81 | 2507 ms | 158 KB | No |

## Priority Findings

1. **Code block contrast**: the `.cm` token does not meet WCAG contrast requirements. This appears on both desktop and mobile.
2. **Keyboard access to scrollable code regions**: `.code-body` and `.window-body` are scrollable but not focusable on mobile, so keyboard users cannot reach their content.
3. **Link distinction**: links inside `.hero-sub` and `.gs-card-body` are not distinguishable from surrounding text without color alone.
4. **Heading order**: the first feature section jumps heading levels (`heading-order`).
5. **Landmark coverage**: decorative/floating regions and the skip link are not contained by landmarks.

## Suggested Fix Order

1. Fix code token contrast.
2. Add keyboard focusability and focus styling to scrollable code regions.
3. Add underline or another non-color cue to inline links.
4. Normalize heading levels.
5. Move floating/skip-link content into appropriate landmark regions.

## Boundaries

- Automated axe-core checks only.
- No manual screen-reader or keyboard testing.
- No authenticated pages, forms, or user data were accessed.
- Scores are heuristic summaries, not Lighthouse scores.

## Artifacts

- `report.html` — client-facing report
- `audit.json` — machine-readable evidence
- `desktop.png`, `mobile.png` — screenshots
