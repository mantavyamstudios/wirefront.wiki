# Baseline Audit (2026-11-12)

The state of Wirefront before the ready-to-wire work began, at commit `0725394`. The [Roadmap](Roadmap) is built from these findings; re-run the numbers at each phase to track progress.

**Headline:** 0 of 200 screens are ready to wire, and some registry items do not install.

## Registry

| Finding | Effect |
|---|---|
| 0 files have `"use client"`; 130 screens use `useState` | Installing into a Next.js App Router project fails at render |
| 7 chart items import `@/components/chart`, which isn't shipped, and don't list `recharts` | Broken installs |
| 5 items (`auth/login`, `auth/onboarding`, `auth/check-email`, `auth/waitlist`, `empty-states/inbox-zero`) import `@/assets/figures/*.png`, which aren't shipped | Broken installs |
| 3 items import `@wirefront/ui/hooks/use-media-query`; 2 items use `prism-react-renderer` without declaring it (found later by the registry test) | Broken installs |
| 42 ported items ship `_devl-frame.tsx`, which edits the consumer's `<html>` | Showcase code leaks into apps |
| No root `registry.json` index, no namespace | `npx shadcn add @wirefront/…` isn't possible |
| Packages named `scratchpad`, `@orbit/*` | Leftover naming |

## Screens

| Finding | Count |
|---|---|
| Screens with top-level hard-coded data arrays | 163 / 200 |
| Screens with typed props | 42 (devl.dev ports only), and these take initial data only, with no action callbacks |
| Screens faking latency with `setTimeout` / `wait()` | 62 |
| Use zod | 0 |
| Error boundaries | 0 |
| Skeleton loading states | 3 |
| `Math.random` / `new Date()` during render (hydration risk) | 15 files |
| Largest files | 1,500 to 2,184 lines, with their own shell and nav built in |

## Tokens, i18n, accessibility

| Finding | Count |
|---|---|
| Raw colour classes (`bg-blue-500`, …) | 2,209 in 138 files |
| Files with hex colours | 16 |
| Hard-coded English text nodes (approximate) | 633+ |
| Files with physical direction classes (RTL breaks) | 129 |
| Icon buttons without `aria-label` on the same line (approximate) | 58 |
| `href="#"` links | 19 files |
| Files using `autoComplete` | 21 |
| Files with reduced-motion handling | 52 |

## Tooling

No CI, no linter, no tests. Gates today: `npm run typecheck` and `npm run audit:responsive` (passes at 375 / 768 / 1024 / 1440px with zero console errors).

## devl.dev vs Wirefront overlap

21 newly ported devl.dev screens overlap an existing Wirefront screen. The devl.dev version is stronger in almost every pair: 5–15× more ARIA labelling, reduced motion, keyboard shortcuts, real flows (validation, loading, undo) and typed props. Wirefront's split, glass and inset auth layouts have no devl.dev equivalent. Winners are picked in [Phase 5](Roadmap#phase-5-core-saas-set-32-screens).
