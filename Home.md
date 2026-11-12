# Wirefront

**Production-ready UI screens, ready to wire.** Wirefront ships fully built, backend-agnostic SaaS screens. A builder installs a screen with the shadcn CLI, passes it data and callbacks from their own stack (REST, tRPC, server actions, Supabase, anything), and spends their time on the backend, not the UI.

By [Mantavyam Studios](https://mantavyam.com) · Licensed [AGPL-3.0](https://github.com/mantavyamstudios/wirefront/blob/main/LICENSE)

## Where we are

| | |
|---|---|
| Screens in the showcase | 200 across 23 categories |
| Screens that are **ready to wire** | 0 / 200 |
| Current phase | [Phase 3: Contract infrastructure](Roadmap#phase-3-contract-infrastructure) (Phases 0–2 and the testing foundation done) |
| UI kit | shadcn/ui (base-nova) on Base UI, plus 5 Wirefront components ([D-004](Decisions#d-004-replace-coss-ui-with-shadcnui-base-ui)) |
| Quality gates | Every push: typecheck (incl. builder-strict), licence headers, lint gate, unit tests. Every phase and CI: install into fresh apps, browser (errors, hydration, a11y), responsive audit, visual regression ([details](Roadmap#quality-gates)) |
| Registry | All 200 items pass the install-integrity test; Next.js `"use client"` and the cross-framework install job are still open ([Phase 2](Roadmap#phase-2-a-registry-that-installs)) |

## Pages

- **[Roadmap](Roadmap)**: every phase and task, each linked to its GitHub issue.
- **[Project board](https://github.com/orgs/mantavyamstudios/projects/1)**: the same 85 tasks as a board, with Status, Phase and Priority.
- **[Screen Status](Screen-Status)**: per-category progress towards "ready to wire".
- **[Screen Contract](Screen-Contract)**: the spec every screen must meet to count as ready to wire.
- **[Decisions](Decisions)**: the decision log (licence, kit, CLA, registry).
- **[Baseline Audit](Baseline-Audit)**: the 2026-11-12 audit this roadmap is built from.
- **[Distribution](Distribution)**: hosting, the `@wirefront` registry namespace and the shadcn registry directory.
- **[Contributing](Contributing)**: how to contribute, and the CLA.

## What "ready to wire" means

A screen is ready to wire when a builder can install it and connect it to a real backend **without editing the screen's UI code**. In short: typed props for all data, Promise-returning callbacks for every action, every state (loading, empty, error, forbidden) built in, zod schemas they can reuse on the server, and no framework lock-in. The full checklist is in [Screen Contract](Screen-Contract#definition-of-done).
