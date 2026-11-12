# Roadmap

Phases run in order: each one unblocks the next. Tasks are checked off here as they land on `main`, with the commit linked.

Legend: ✅ done · 🚧 in progress · ⏳ not started · 🔒 blocked on a decision

| Phase | Goal | Status |
|---|---|---|
| [0. Foundation](#phase-0-foundation) | Licence, CLA, naming, CI, contract spec | 🚧 |
| [1. Kit swap](#phase-1-kit-swap-coss-ui--shadcnui-base-ui) | Replace coss ui with shadcn/ui (Base UI) | ⏳ |
| [2. Registry that installs](#phase-2-a-registry-that-installs) | Every item installs into Next.js, TanStack Start and Vite | ⏳ |
| [3. Contract infrastructure](#phase-3-contract-infrastructure) | Provider, shared types, form, list and mutation patterns | ⏳ |
| [4. Pilot](#phase-4-pilot-3-screens) | 3 screens that lock the pattern | ⏳ |
| [5. Core SaaS set](#phase-5-core-saas-set-32-screens) | 32 screens a SaaS needs on day one | ⏳ |
| [6. Hardening](#phase-6-hardening-all-screens) | Tokens, a11y, i18n, RTL, tests, across all screens | ⏳ |
| [7. Remaining screens](#phase-7-remaining-screens) | Everything else, category by category | ⏳ |
| [8. Launch](#phase-8-launch) | Hosted site, docs, shadcn registry directory | ⏳ |

---

## Phase 0: Foundation

- [x] Confirm devl.dev provenance: Sean Brydon confirmed all earlier devl.dev work is MIT ([Decisions](Decisions#d-002-devldev-provenance-is-mit))
- [x] Keep Wirefront AGPL-3.0 ([Decisions](Decisions#d-001-wirefront-stays-agpl-30))
- [x] Contributor License Agreement + CLA check on pull requests ([Decisions](Decisions#d-003-cla-for-contributors))
- [x] Publish this roadmap to the GitHub Wiki
- [ ] SPDX licence header in every source file, and in every file the registry installs
- [ ] Rename packages: `scratchpad` → `wirefront`, `@orbit/www` → `@wirefront/www`, `@orbit/ui` → `@wirefront/ui`
- [ ] Linter (Biome or ESLint + jsx-a11y) with a `lint` script
- [ ] GitHub Actions CI: typecheck, lint, build, responsive audit
- [ ] `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, issue and PR templates
- [ ] Write the [Screen Contract](Screen-Contract) into the repo as the source of truth
- 🔒 Decide the form library: Base UI `Form` (no extra dependency) or React Hook Form ([Decisions](Decisions#open-decisions))

## Phase 1: Kit swap (coss ui → shadcn/ui Base UI)

Done before the screen refactor, so the 200 screen files are only rewritten once.

- [ ] Set up shadcn/ui with the Base UI base (`base-nova` style) in `packages/ui`
- [ ] Map every coss component to its shadcn equivalent (table in [Decisions](Decisions#d-004-replace-coss-ui-with-shadcnui-base-ui))
- [ ] Rebuild the components shadcn doesn't have as Wirefront registry items: `segmented-control`, `frame`, `group`, `meter`, `toolbar`, `fieldset`, `checkbox-group`, `number-field`, `auth-split-layout`
- [ ] Port the theme tokens (palettes, brand, chart, sidebar, code) to the shadcn token names
- [ ] Migrate all 200 screens to the new imports; responsive audit and typecheck stay green
- [ ] Remove coss ui, and its entry from `NOTICE.md`

## Phase 2: A registry that installs

- [ ] `"use client"` on every interactive item (0 of 130 stateful screens have it today, so Next.js App Router installs fail)
- [ ] Ship `chart.tsx` with the 7 chart items and list `recharts` as a dependency
- [ ] Ship or replace the PNG figures used by 5 empty-state screens
- [ ] Stop shipping `_devl-frame.tsx` (showcase-only, it changes the consumer's `<html>`)
- [ ] Root `registry.json` index, validated with `shadcn registry validate`
- [ ] `registryDependencies` point at shadcn names, Wirefront-only primitives point at `@wirefront/*`
- [ ] Theme tokens shipped through `cssVars` so screens look right in a fresh project
- [ ] CI job: install every item into fresh Next.js, TanStack Start and Vite apps, then typecheck and build each

## Phase 3: Contract infrastructure

- [ ] `WirefrontProvider`: `Link` adapter, toast, Intl formatters (locale, time zone, currency), messages, `can()` permissions
- [ ] Shared types: `AsyncStatus`, `ListQuery` (page, sort, filters, search), `ServerErrors`, `ActionResult`
- [ ] Form pattern: zod validation, `serverErrors` mapped to fields, pending and disabled states
- [ ] List pattern: controlled server-side query, row selection, bulk actions, virtualisation for long lists
- [ ] Mutation pattern: Promise callbacks, optimistic update with rollback, pending state per row
- [ ] State switcher in the interaction panel: ready / loading / empty / error / forbidden
- [ ] Generate MSW handlers from fixtures, and an OpenAPI spec from the zod schemas
- [ ] Contract checker script: fails a screen whose `view.tsx` contains hard-coded data, `setTimeout` or framework imports

## Phase 4: Pilot (3 screens)

Each covers one pattern. The contract is locked after review of these three.

- [ ] `auth/sign-in`: form and auth adapter (password, OAuth list, magic link, passkey)
- [ ] `tables/members`: list, server query, invite, role change, remove
- [ ] `dashboards/metrics-overview`: read-only data, charts, date range
- [ ] Wiring recipes for each: TanStack Query, a Next.js server action, plain `fetch`
- [ ] Review and lock the [Screen Contract](Screen-Contract)

## Phase 5: Core SaaS set (32 screens)

The screens a SaaS needs on day one. Progress per category is on [Screen Status](Screen-Status).

- [ ] **App shell:** split the shell out as its own item; screens render content only (`layouts/app-shell`, `layouts/inset-shell`, `layouts/split-shell`)
- [ ] **Auth (8):** `sign-in`, `sign-up`, `forgot-password`, `reset-password`, `verify-email`, `otp-verify`, `two-factor`, `magic-link-sent`
- [ ] **Onboarding (2):** `auth/first-run`, `forms/invite-teammates`
- [ ] **Settings (6):** `profile-settings`, `security-settings`, `notification-settings`, `team-roles`, `settings-and-plans`, `developer-settings`
- [ ] **Billing & pricing (2):** `settings/billing`, `pricing/three-tier`
- [ ] **Tables (5):** `members` (pilot), `admin-users`, `invoices`, `api-keys`, `audit-log`
- [ ] **Dashboards (2):** `metrics-overview` (pilot), `usage`
- [ ] **Modals (3):** `confirm-delete`, `command-palette`, `create-workspace`
- [ ] **Empty states (1):** `no-results` as the shared empty-state pattern
- [ ] Pick a winner for each of the 21 overlapping devl.dev/Wirefront pairs; retire or relabel the other

## Phase 6: Hardening (all screens)

- [ ] Replace raw colour classes with semantic tokens (2,209 in 138 files), enforced by a lint rule
- [ ] Logical properties for RTL (129 files use `ml-`/`pr-`/`left-`)
- [ ] All user-facing strings through the messages object (633+ hard-coded text nodes)
- [ ] Accessibility: axe in CI, `aria-label` on every icon button, tap targets ≥ 24px (44px on touch), no `href="#"`, correct `autoComplete` / `inputMode`
- [ ] Deterministic render: no `Math.random` / `new Date()` during render (15 files)
- [ ] Error boundary per screen
- [ ] `prefers-reduced-motion` respected everywhere
- [ ] Tests: contract unit tests, visual regression, per-screen bundle budget

## Phase 7: Remaining screens

Category by category, one PR each. A screen shows a **Ready to wire** badge in the showcase once it passes the [definition of done](Screen-Contract#definition-of-done); unconverted screens show **Preview**.

## Phase 8: Launch

- [ ] Host the showcase and registry on a public domain; set `VITE_SITE_URL`
- [ ] Docs page per screen: props table, schema, OpenAPI excerpt, wiring recipes
- [ ] Versioning with changesets, a changelog and migration notes
- [ ] Submit `@wirefront` to the [shadcn registry directory](Distribution#shadcn-registry-directory)
- [ ] Optional: `create-wirefront-app` starter wired to one reference backend
