# Roadmap

Phases run in order: each one unblocks the next. Every task below is a GitHub issue, grouped into one milestone per phase and tracked on the [Wirefront Roadmap project](https://github.com/orgs/mantavyamstudios/projects/1). Closing an issue's pull request ticks it there; this page is ticked to match.

Legend: ✅ done · 🚧 in progress · ⏳ not started · 🔒 blocked on a decision

| Phase | Goal | Status |
|---|---|---|
| [0. Foundation](#phase-0-foundation) | Licence, CLA, naming, CI, contract spec | ✅ |
| [1. Kit swap](#phase-1-kit-swap-coss-ui--shadcnui-base-ui) | Replace coss ui with shadcn/ui (Base UI) | ✅ |
| [2. Registry that installs](#phase-2-a-registry-that-installs) | Every item installs into Next.js, TanStack Start and Vite | ✅ |
| [3. Contract infrastructure](#phase-3-contract-infrastructure) | Provider, shared types, form, list and mutation patterns | ✅ |
| [4. Pilot](#phase-4-pilot-3-screens) | 3 screens that lock the pattern | ✅ |
| [5. Core SaaS set](#phase-5-core-saas-set-32-screens) | 32 screens a SaaS needs on day one | ✅ |
| [6. Hardening](#phase-6-hardening-all-screens) | Tokens, a11y, i18n, RTL, tests, across all screens | ✅ |
| [7. Remaining screens](#phase-7-remaining-screens) | Everything else, category by category | 🚧 |
| [8. Launch](#phase-8-launch) | Hosted site, docs, shadcn registry directory | ⏳ |
| [9. Shell overhaul](#phase-9-shell-overhaul) | Wirefront in the Sora UI site shell, one persistent preview iframe | In progress |

---

## Phase 0: Foundation

- [x] Confirm devl.dev provenance: Sean Brydon confirmed all earlier devl.dev work is MIT ([Decisions](Decisions#d-002-devldev-provenance-is-mit)) · [#1](https://github.com/mantavyamstudios/wirefront/issues/1)
- [x] Keep Wirefront AGPL-3.0 ([Decisions](Decisions#d-001-wirefront-stays-agpl-30)) · [#2](https://github.com/mantavyamstudios/wirefront/issues/2)
- [x] Contributor License Agreement + CLA check on pull requests ([Decisions](Decisions#d-003-cla-for-contributors)) · [#3](https://github.com/mantavyamstudios/wirefront/issues/3)
- [x] Publish this roadmap to the GitHub Wiki · [#4](https://github.com/mantavyamstudios/wirefront/issues/4)
- [x] SPDX licence header in every source file, and in every file the registry installs · [#5](https://github.com/mantavyamstudios/wirefront/issues/5)
- [x] Rename packages: `scratchpad` → `wirefront`, `@orbit/www` → `@wirefront/www`, `@orbit/ui` → `@wirefront/ui` · [#6](https://github.com/mantavyamstudios/wirefront/issues/6)
- [x] Linter (Biome or ESLint + jsx-a11y) with a `lint` script · [#7](https://github.com/mantavyamstudios/wirefront/issues/7)
- [x] GitHub Actions CI: typecheck, lint, build, responsive audit · [#8](https://github.com/mantavyamstudios/wirefront/issues/8)
- [x] `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, issue and PR templates · [#9](https://github.com/mantavyamstudios/wirefront/issues/9)
- [x] Write the [Screen Contract](Screen-Contract) into the repo as the source of truth · [#10](https://github.com/mantavyamstudios/wirefront/issues/10)
- [x] Decide the form library: Base UI `Form` for everything ([Decisions](Decisions#d-006-base-ui-for-everything-including-forms)) · [#11](https://github.com/mantavyamstudios/wirefront/issues/11)

## Phase 1: Kit swap (coss ui → shadcn/ui Base UI)

Done before the screen refactor, so the 200 screen files are only rewritten once.

- [x] Set up shadcn/ui with the Base UI base (`base-nova` style) in `packages/ui` · [#12](https://github.com/mantavyamstudios/wirefront/issues/12)
- [x] Map every coss component to its shadcn equivalent (table in [Decisions](Decisions#d-004-replace-coss-ui-with-shadcnui-base-ui)) · [#13](https://github.com/mantavyamstudios/wirefront/issues/13)
- [x] Rebuild the components shadcn doesn't have as Wirefront registry items: `segmented-control`, `frame`, `group`, `meter`, `toolbar`, `fieldset`, `checkbox-group`, `number-field`, `auth-split-layout` · [#14](https://github.com/mantavyamstudios/wirefront/issues/14)
- [x] Port the theme tokens (palettes, brand, chart, sidebar, code) to the shadcn token names · [#15](https://github.com/mantavyamstudios/wirefront/issues/15)
- [x] Migrate all 200 screens to the new imports; responsive audit and typecheck stay green · [#16](https://github.com/mantavyamstudios/wirefront/issues/16)
- [x] Remove coss ui, and its entry from `NOTICE.md` · [#17](https://github.com/mantavyamstudios/wirefront/issues/17)

## Phase 2: A registry that installs

- [x] `"use client"` on every interactive item (0 of 130 stateful screens have it today, so Next.js App Router installs fail) · [#18](https://github.com/mantavyamstudios/wirefront/issues/18)
- [x] Ship `chart.tsx` with the 7 chart items and list `recharts` as a dependency · [#19](https://github.com/mantavyamstudios/wirefront/issues/19)
- [x] Ship or replace the PNG figures used by 5 screens (`auth/login`, `auth/onboarding`, `auth/check-email`, `auth/waitlist`, `empty-states/inbox-zero`) · [#20](https://github.com/mantavyamstudios/wirefront/issues/20)
- [x] Inline `@wirefront/ui/hooks/*` and declare `prism-react-renderer` (found by the registry test) · [#86](https://github.com/mantavyamstudios/wirefront/issues/86)
- [x] Stop shipping `_devl-frame.tsx` (showcase-only, it changes the consumer's `<html>`) · [#21](https://github.com/mantavyamstudios/wirefront/issues/21)
- [x] Root `registry.json` index, validated with `shadcn registry validate` · [#22](https://github.com/mantavyamstudios/wirefront/issues/22)
- [x] Theme tokens shipped through `cssVars` so screens look right in a fresh project · [#24](https://github.com/mantavyamstudios/wirefront/issues/24)
- [x] CI job: install every item into fresh Next.js, TanStack Start and Vite apps, then typecheck and build each · [#25](https://github.com/mantavyamstudios/wirefront/issues/25)

## Phase 3: Contract infrastructure

- [x] `WirefrontProvider`: `Link` adapter, toast, Intl formatters (locale, time zone, currency), messages, `can()` permissions · [#26](https://github.com/mantavyamstudios/wirefront/issues/26)
- [x] Shared types: `AsyncStatus`, `ListQuery` (page, sort, filters, search), `ServerErrors`, `ActionResult` · [#27](https://github.com/mantavyamstudios/wirefront/issues/27)
- [x] Form pattern: Base UI `Form`, zod validation in `onFormSubmit`, server field errors through `<Form errors>`, pending and disabled states · [#28](https://github.com/mantavyamstudios/wirefront/issues/28)
- [x] List pattern: controlled server-side query, row selection, bulk actions, virtualisation for long lists · [#29](https://github.com/mantavyamstudios/wirefront/issues/29)
- [x] Mutation pattern: Promise callbacks, optimistic update with rollback, pending state per row · [#30](https://github.com/mantavyamstudios/wirefront/issues/30)
- [x] Screens stop shipping their own theme provider (theme via `WirefrontProvider`) · [#87](https://github.com/mantavyamstudios/wirefront/issues/87)
- [x] State switcher in the interaction panel: ready / loading / empty / error / forbidden · [#31](https://github.com/mantavyamstudios/wirefront/issues/31)
- [x] Generate MSW handlers from fixtures, and an OpenAPI spec from the zod schemas · [#32](https://github.com/mantavyamstudios/wirefront/issues/32)
- [x] Contract checker script: fails a screen whose `view.tsx` contains hard-coded data, `setTimeout` or framework imports · [#33](https://github.com/mantavyamstudios/wirefront/issues/33)

## Phase 4: Pilot (3 screens)

Each covers one pattern. The contract is locked after review of these three.

- [x] `auth/sign-in`: form and auth adapter (password, OAuth list, magic link, passkey) · [#34](https://github.com/mantavyamstudios/wirefront/issues/34)
- [x] `tables/members`: list, server query, invite, role change, remove · [#35](https://github.com/mantavyamstudios/wirefront/issues/35)
- [x] `dashboards/metrics-overview`: read-only data, charts, date range · [#36](https://github.com/mantavyamstudios/wirefront/issues/36)
- [x] Wiring recipes for each: TanStack Query, a Next.js server action, plain `fetch` · [#37](https://github.com/mantavyamstudios/wirefront/issues/37)
- [x] Review and lock the [Screen Contract](Screen-Contract) · [#38](https://github.com/mantavyamstudios/wirefront/issues/38)

## Phase 5: Core SaaS set (32 screens)

The screens a SaaS needs on day one. Progress per category is on [Screen Status](Screen-Status).

- [x] **App shell:** split the shell out as its own item; screens render content only (`layouts/app-shell`, `layouts/inset-shell`, `layouts/split-shell`) · [#39](https://github.com/mantavyamstudios/wirefront/issues/39)
- [x] **Auth (8):** `sign-in`, `sign-up`, `forgot-password`, `reset-password`, `verify-email`, `otp-verify`, `two-factor`, `magic-link-sent` · [#40](https://github.com/mantavyamstudios/wirefront/issues/40)
- [x] **Onboarding (2):** `auth/first-run`, `forms/invite-teammates` · [#41](https://github.com/mantavyamstudios/wirefront/issues/41)
- [x] **Settings (6):** `profile-settings`, `security-settings`, `notification-settings`, `team-roles`, `settings-and-plans`, `developer-settings` · [#42](https://github.com/mantavyamstudios/wirefront/issues/42)
- [x] **Billing & pricing (2):** `settings/billing`, `pricing/three-tier` · [#43](https://github.com/mantavyamstudios/wirefront/issues/43)
- [x] **Tables (5):** `members` (pilot), `admin-users`, `invoices`, `api-keys`, `audit-log` · [#44](https://github.com/mantavyamstudios/wirefront/issues/44)
- [x] **Dashboards (2):** `metrics-overview` (pilot), `usage` · [#45](https://github.com/mantavyamstudios/wirefront/issues/45)
- [x] **Modals (3):** `confirm-delete`, `command-palette`, `create-workspace` · [#46](https://github.com/mantavyamstudios/wirefront/issues/46)
- [x] **Empty states (1):** `no-results` as the shared empty-state pattern · [#47](https://github.com/mantavyamstudios/wirefront/issues/47)
- [x] Rename screen exports from `*ShowcasePage` to the screen's component name · [#88](https://github.com/mantavyamstudios/wirefront/issues/88)
- [x] Keep both of each of the 21 overlapping devl.dev/Wirefront pairs under distinct titles ([D-016](Decisions#d-016-overlapping-devldev-and-wirefront-screens-are-both-kept)) · [#48](https://github.com/mantavyamstudios/wirefront/issues/48)

## Phase 6: Hardening (all screens)

- [x] Replace raw colour classes with semantic tokens (2,209 in 138 files), enforced by a lint rule · [#49](https://github.com/mantavyamstudios/wirefront/issues/49)
- [x] Logical properties for RTL (129 files use `ml-`/`pr-`/`left-`) · [#50](https://github.com/mantavyamstudios/wirefront/issues/50)
- [x] All user-facing strings through the messages object (633+ hard-coded text nodes) · [#51](https://github.com/mantavyamstudios/wirefront/issues/51)
- [x] Accessibility: axe in CI, `aria-label` on every icon button, tap targets ≥ 24px (44px on touch), no `href="#"`, correct `autoComplete` / `inputMode` · [#52](https://github.com/mantavyamstudios/wirefront/issues/52)
- [x] Deterministic render: no `Math.random` / `new Date()` during render (15 files) · [#53](https://github.com/mantavyamstudios/wirefront/issues/53)
- [x] Error boundary per screen · [#54](https://github.com/mantavyamstudios/wirefront/issues/54)
- [x] `prefers-reduced-motion` respected everywhere · [#55](https://github.com/mantavyamstudios/wirefront/issues/55)
- [x] Tests: contract unit tests, visual regression, per-screen bundle budget · [#56](https://github.com/mantavyamstudios/wirefront/issues/56)

## Phase 7: Remaining screens

Category by category, one PR each. A screen shows a **Ready to wire** badge in the showcase once it passes the [definition of done](Screen-Contract#definition-of-done); unconverted screens show **Preview**. Counts are the screens left in each category after the core set.

- [x] **Ready to wire / Preview** badge on every screen in the showcase and the index · [#57](https://github.com/mantavyamstudios/wirefront/issues/57)
- [x] **Layouts (12):** convert the remaining layout screens · [#58](https://github.com/mantavyamstudios/wirefront/issues/58)
- [x] **Forms (3):** convert the remaining form screens · [#59](https://github.com/mantavyamstudios/wirefront/issues/59)
- [x] **Auth & Onboarding (10):** convert the remaining auth screens, including the split, glass and inset variants · [#60](https://github.com/mantavyamstudios/wirefront/issues/60)
- [x] **Dashboards (10):** convert the remaining dashboard screens · [#61](https://github.com/mantavyamstudios/wirefront/issues/61)
- [x] **Tables (5):** convert the remaining table screens · [#62](https://github.com/mantavyamstudios/wirefront/issues/62)
- [x] **Filters (4):** convert the filter screens · [#63](https://github.com/mantavyamstudios/wirefront/issues/63)
- [x] **Empty states (9):** convert the remaining empty-state screens · [#64](https://github.com/mantavyamstudios/wirefront/issues/64)
- [x] **Settings (13):** convert the remaining settings screens · [#65](https://github.com/mantavyamstudios/wirefront/issues/65)
- [x] **Cards (10):** convert the card screens · [#66](https://github.com/mantavyamstudios/wirefront/issues/66)
- [x] **Modals (7):** convert the remaining modal screens · [#67](https://github.com/mantavyamstudios/wirefront/issues/67)
- [x] **Charts (9):** convert the chart screens · [#68](https://github.com/mantavyamstudios/wirefront/issues/68)
- [x] **Timelines (12):** convert the timeline screens · [#69](https://github.com/mantavyamstudios/wirefront/issues/69)
- [x] **Calendars (10):** convert the calendar screens · [#70](https://github.com/mantavyamstudios/wirefront/issues/70)
- [x] **Profile (11):** convert the profile screens · [#71](https://github.com/mantavyamstudios/wirefront/issues/71)
- [x] **Toasts & banners (6):** convert the toast and banner screens · [#72](https://github.com/mantavyamstudios/wirefront/issues/72)
- [x] **Pricing (5):** convert the remaining pricing screens · [#73](https://github.com/mantavyamstudios/wirefront/issues/73)
- [x] **Tours & coachmarks (6):** convert the tour screens · [#74](https://github.com/mantavyamstudios/wirefront/issues/74)
- [x] **Threads & comments (6):** convert the thread screens · [#75](https://github.com/mantavyamstudios/wirefront/issues/75)
- [x] **AI & Agents (5):** convert the AI screens · [#76](https://github.com/mantavyamstudios/wirefront/issues/76)
- [x] **Dev tools (3):** convert the dev-tools screens · [#77](https://github.com/mantavyamstudios/wirefront/issues/77)
- [x] **Apps (7):** convert the app screens · [#78](https://github.com/mantavyamstudios/wirefront/issues/78)
- [x] **Personal (3):** convert the personal screens · [#79](https://github.com/mantavyamstudios/wirefront/issues/79)
- [x] **Commerce (2):** convert the commerce screens · [#80](https://github.com/mantavyamstudios/wirefront/issues/80)

## Phase 8: Launch

- [ ] Host the showcase and registry on a public domain; set `VITE_SITE_URL` · [#81](https://github.com/mantavyamstudios/wirefront/issues/81)
- [ ] Docs page per screen: props table, schema, OpenAPI excerpt, wiring recipes · [#82](https://github.com/mantavyamstudios/wirefront/issues/82)
- [ ] Versioning with changesets, a changelog and migration notes · [#83](https://github.com/mantavyamstudios/wirefront/issues/83)
- [ ] Point screens at `@wirefront/*` for Wirefront's own components once the namespace resolves (shadcn names done in Phase 2; standalone items already published) · [#23](https://github.com/mantavyamstudios/wirefront/issues/23)
- [ ] Submit `@wirefront` to the [shadcn registry directory](Distribution#shadcn-registry-directory) · [#84](https://github.com/mantavyamstudios/wirefront/issues/84)
- [ ] Optional: `create-wirefront-app` starter wired to one reference backend · [#85](https://github.com/mantavyamstudios/wirefront/issues/85)


## Phase 9: Shell overhaul

Wirefront moves into the Sora UI site shell used by the Enterprise UI Playground: `apps/www` (Next.js static export + Fumadocs) shows every screen from the preview runtime (`apps/runtime`) in one persistent iframe, driven by `@wirefront/bridge` messages. Tracked on the [Wirefront Shell Overhaul project](https://github.com/orgs/mantavyamstudios/projects/3); one pull request, [#101](https://github.com/mantavyamstudios/wirefront/pull/101).

- [x] Preview-only runtime (`/preview/<kind>/<screen>`, `/demo`) and the message bridge · [#89](https://github.com/mantavyamstudios/wirefront/issues/89)
- [x] Licence audit (Wirefront is MIT; shell notices in NOTICE.md) · [#90](https://github.com/mantavyamstudios/wirefront/issues/90)
- [x] The playground's site imported as it is, then adapted · [#91](https://github.com/mantavyamstudios/wirefront/issues/91)
- [x] Sora UI's documentation toolkit, fed by Wirefront's registry · [#92](https://github.com/mantavyamstudios/wirefront/issues/92)
- [x] Screens manifest and one MDX page per screen · [#93](https://github.com/mantavyamstudios/wirefront/issues/93)
- [x] Gallery, sidebar and command palette list the screens · [#94](https://github.com/mantavyamstudios/wirefront/issues/94)
- [ ] Screen page: persistent iframe, devices and source are done; state, palette and RTL toolbar controls wait for approval · [#95](https://github.com/mantavyamstudios/wirefront/issues/95)
- [x] Every page personalised for Wirefront (pricing copy is a placeholder) · [#96](https://github.com/mantavyamstudios/wirefront/issues/96)
- [x] Addresses `/{group}/{kind}/{screen}`, no `/c/`, no redirects · [#97](https://github.com/mantavyamstudios/wirefront/issues/97)
- [ ] One static build and deploy (`apps/www/out`), CI for the site · [#98](https://github.com/mantavyamstudios/wirefront/issues/98)
- [ ] README, wiki and pull request · [#99](https://github.com/mantavyamstudios/wirefront/issues/99)
- [x] Six groups: Shells, Accounts, Data, Activity, Interaction, Products · [#100](https://github.com/mantavyamstudios/wirefront/issues/100)

---

## Quality gates

Designed from the ways Wirefront can fail ([TESTING.md](https://github.com/mantavyamstudios/wirefront/blob/main/TESTING.md) maps each failure mode to its check, [D-013](Decisions#d-013-testing-foundation)). A red check is fixed at the cause, never silenced.

| Check | Command | Tier |
|---|---|---|
| Types: app, tests, tooling, and shipped files under the strictest builder template settings | `npm run typecheck` | Every push |
| Licence headers | `npm run spdx:check` | Every push |
| Lint gate (per-file baseline, may only shrink) | `npm run lint:gate` | Every push |
| Unit tests: catalogue, navigation, server render of all 200 screens, registry shape and installability, licence headers, lint gate, alerts | `npm test` | Every push |
| Install into fresh shadcn Next.js, Vite and TanStack Start apps; typecheck and build | `npm run test:install` | Phase + CI |
| Browser: runtime errors, hydration, crashed routes, accessibility (axe, baseline may only shrink) | `npm run test:browser` | Phase + CI |
| Responsive audit at 375 / 768 / 1024 / 1440px, settled layouts only | `npm run audit:responsive -- --strict` | Phase + CI |
| Visual regression against committed previews | `npm run test:visual` | Phase (local; platform-specific) |
| All phase checks in sequence | `npm run test:phase` | End of every phase |

Every browser check starts and retires its own fresh server, measures only settled layouts, fails fast with the real error on a crash, and reports progress with `[alert]` lines for slow screens and stalls.
