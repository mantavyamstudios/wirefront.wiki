# Decisions

Each decision records what was decided, why, and what it changes. Newest at the bottom.

## Open decisions

| # | Question | Options | Needed by |
|---|---|---|---|
| O-2 | Hosting and domain for the showcase and registry | — | Phase 8 |

## D-001: Wirefront stays AGPL-3.0

*2026-11-12*

- **Decision:** Wirefront's own code stays under AGPL-3.0.
- **Why:** Wirefront is meant to benefit open-source projects. AGPL requires anyone who ships Wirefront code in a networked app to offer that app's full source under AGPL.
- **Effect:** usable by AGPL and GPLv3 projects; closed-source SaaS can't use it without open-sourcing; MIT/Apache projects would have to relicense. Every installed file carries an SPDX header so the licence travels with the copied code.

## D-002: devl.dev provenance is MIT

*2026-11-12*

- **Decision:** treat all code that came from devl.dev, including the original scratchpad the first 158 screens came from, as MIT.
- **Why:** Sean Brydon, devl.dev's author, confirmed on X that all earlier devl.dev work is MIT.
- **Effect:** the MIT notice (Copyright (c) 2026 Sean Brydon) stays in `NOTICE.md`; MIT code inside an AGPL project is compatible.

## D-003: CLA for contributors

*2026-11-12*

- **Decision:** contributors sign a Contributor License Agreement, checked automatically on every pull request.
- **Why:** a DCO only certifies the contributor has the right to submit; it does not let Mantavyam Studios relicense. The CLA keeps the option to relicense later (for example to MIT, or a dual licence) without asking every contributor.
- **Effect:** `CLA.md` in the repo; a GitHub Action blocks merging until the author signs by comment. Signatures are stored in the repo.

## D-004: Replace coss ui with shadcn/ui (Base UI)

*2026-11-12*

- **Decision:** remove coss ui completely and build on shadcn/ui with the Base UI base, which is shadcn's default since July 2026.
- **Why:** shadcn/ui and Base UI are MIT and are what shadcn users already have installed; screens then depend on primitives the builder already owns instead of a second kit, and only Wirefront's screens carry AGPL.
- **Effect:** done in Phase 1, before the screen refactor. 36 components are installed with the shadcn CLI (base-nova style, lucide icons) and keep their MIT header; 5 components with no Base UI equivalent in shadcn are Wirefront's own and are inlined into the registry items that use them. Registry items now depend on plain shadcn names (`button`, `dropdown-menu`, …) instead of `@coss/*`.

| coss ui | shadcn/ui (base-nova) or Wirefront |
|---|---|
| `menu` (`Menu*`, `MenuPopup`, `MenuGroupLabel`, `MenuLinkItem`) | `dropdown-menu` (`DropdownMenu*`, `DropdownMenuContent`, `DropdownMenuLabel`, `DropdownMenuItem render={<a />}`) |
| `*Popup` in dialog, sheet, select, popover, tooltip, alert-dialog | `*Content` |
| `DialogPanel`, `SheetPanel` | a plain scrolling `div` (shadcn has no panel part) |
| `AlertDialogClose` | `AlertDialogCancel` |
| `CardPanel` · `TabsTab`, `TabsPanel` · `Radio` · `CollapsiblePanel` | `CardContent` · `TabsTrigger`, `TabsContent` · `RadioGroupItem` · `CollapsibleContent` |
| `ToastPrimitive`, `PopoverPrimitive`, `RadioPrimitive`, `RadioGroupPrimitive` | Base UI imported directly (`@base-ui/react/*`) |
| Badge `success` / `warning` / `info`, Badge `size` | `secondary` badge + semantic token classes (see [D-009](#d-009-screens-use-stock-shadcnui-apis)) |
| Button `loading` | `disabled` + `aria-busy` + `<Spinner data-icon="inline-start" />` |
| Button `destructive-outline` | `destructive` (base-nova's destructive is already the soft style) |
| `nativeInput`, Textarea/Input/TabsList `size`, Popover `tooltipStyle`, Table `variant`/`render` | removed; equivalent classes or wrappers where the look depended on them |
| Slider `getAriaLabel` | `aria-labelledby` on the slider, pointing at a visually hidden label |
| `command`, `autocomplete`, `otp-field`, `checkbox-group`, `segmented-control` | **Wirefront's own components on Base UI** (shadcn's `command` uses cmdk and `input-otp` uses the input-otp package; Wirefront keeps Base UI only) |
| `accordion`, `combobox`, `context-menu`, `drawer`, `fieldset`, `form`, `frame`, `group`, `meter`, `number-field`, `preview-card`, `sidebar`, `toolbar` | removed (unused) |

## D-005: Backend-agnostic screen contract

*2026-11-12*

- **Decision:** screens never fetch, route or pick a backend. Data and actions arrive through props; framework concerns go through `WirefrontProvider`.
- **Why:** builders use every stack. Wirefront's value is that the UI is finished and wiring is a few lines in whatever stack they chose.
- **Effect:** see [Screen Contract](Screen-Contract).

## D-006: Base UI for everything, including forms

*2026-11-12* · [#11](https://github.com/mantavyamstudios/wirefront/issues/11)

- **Decision:** forms use Base UI's own `Form` and `Field`; no React Hook Form or other form library. Base UI is the only primitive layer across Wirefront.
- **Why:** Base UI is stable and is the default base for new shadcn projects, so builders already have it. Its `Form` covers the contract natively: `onFormSubmit` hands over the values as an object, and the `errors` prop takes server-side field errors (cleared as soon as the user edits that field). No extra dependency ships with any screen.
- **Effect:** the form pattern is: validate the values with the screen's zod schema in `onFormSubmit`, call the builder's Promise callback, and pass any returned field errors to `<Form errors>`. Field-level async checks (for example "username taken") use `Field.Root validate` with `validationMode` and `validationDebounceTime`.

## D-007: Lint ratchet instead of a red or silenced lint

*2026-11-12* · [#7](https://github.com/mantavyamstudios/wirefront/issues/7)

- **Decision:** Biome runs with its recommended rules and nothing disabled. `lint-baseline.json` records the existing errors and warnings per file and rule (606 in 163 files at the start); the pre-push hook and CI fail on any increase, and fixed problems are locked in with `npm run lint:baseline`.
- **Why:** fixing all 606 first would block every other task, and much of the code is rewritten in the Phase 1 kit swap anyway; leaving CI red or disabling rules would hide new problems. A per-file baseline was chosen over Biome's `--changed` mode because the licence-header commit touched every file.
- **Effect:** debt only goes down; the full report still runs on every CI build. Phase 6 drives it to zero.

## D-008: Screens take images as props

*2026-11-12* · [#20](https://github.com/mantavyamstudios/wirefront/issues/20)

- **Decision:** a screen never bundles an image. It takes the image as a prop (`illustration: string`); the showcase passes Wirefront's demo image from a sibling `<screen>.showcase.tsx` that the registry doesn't ship.
- **Why:** shadcn registry items can't carry binary files, and builders want their own artwork anyway.
- **Effect:** the 5 photo-based screens install cleanly. `<screen>.showcase.tsx` is the first step towards the contract's `demo.tsx`.

## D-009: Screens use stock shadcn/ui APIs

*2026-11-12* · Phase 1

- **Decision:** screens only use props and variants that stock shadcn/ui (base-nova) components have. Where coss had extras, screens express them with classes and Wirefront's semantic tokens: status badges are `variant="secondary"` plus `bg-success/8 text-success-foreground` (or warning, info, error); button loading is `disabled` + `aria-busy` + a leading `Spinner`.
- **Why:** a builder who already has shadcn's `badge` or `button` must be able to install a Wirefront screen without their component being overwritten or failing to typecheck. Only components shadcn doesn't have on Base UI are Wirefront's own.
- **Effect:** the success, warning and info tokens are part of Wirefront's theme and ship with the registry items that use them (Phase 2, `cssVars`).

## D-010: Vendored shadcn/ui code is not linted

*2026-11-12* · Phase 1

- **Decision:** Biome skips the 36 shadcn/ui components in `packages/ui/src/components/ui/`, listed by name in `biome.json`. Wirefront's own components in the same folder are linted as usual. A test fails if the exclusion list and the files carrying shadcn's MIT header ever differ.
- **Why:** they are upstream code installed with the shadcn CLI and kept byte-identical so `shadcn add --overwrite` updates them cleanly. Their 29 findings (mostly type-only `React` imports) belong upstream.
- **Effect:** the lint gate covers only code Wirefront owns.

## D-011: Browser tests measure only settled layouts

*2026-11-12*

- **Decision:** the responsive audit and the preview snapshots measure or capture a screen only when its layout has settled (`scripts/lib/settle.ts`): the design route has marked itself mounted (`<html data-design-ready>`), fonts and layout-affecting images have loaded, no entrance/exit animation is running, and every element's layout box and every SVG element's attributes have been unchanged for 300ms. Infinite animations and long timers (2s or more, such as undo countdowns) count as steady state.
- **Why:** a fixed delay measured screens mid-settle on slower machines (CI failed code-review on a transient first paint) and captured charts half-drawn. Time is never what decides when to measure.
- **Effect:** there's no "measure anyway" fallback. A screen still changing after 45s (`SETTLE_WATCHDOG_MS`, a hang detector) fails as "layout never settled".

## D-012: Wirefront files install under wirefront/ folders

*2026-11-12* · [#25](https://github.com/mantavyamstudios/wirefront/issues/25)

- **Decision:** every file a Wirefront registry item installs lands under `components/wirefront/`, `hooks/wirefront/` or `lib/wirefront/`, placed with shadcn `target`s (`@components/wirefront/…`) so the builder's own aliases are respected. shadcn/ui primitives still come from the builder's own `components/ui`.
- **Why:** the install test found real collisions (the shadcn Next.js template's own `components/theme-provider.tsx`), and names like `chart.tsx`, `command.tsx` or `use-media-query.ts` are common in builders' projects.
- **Effect:** installing Wirefront never overwrites a builder's file; the install test fails if it ever does.

## D-013: Testing foundation

*2026-11-12*

- **Decision:** checks are designed from an explicit list of failure modes (`TESTING.md`), each mapped to a check and a tier: fast on every push, heavy once per phase and in CI. Browser checks start their own fresh dev server on a free port, warm it up, and always retire it afterwards; they measure only settled layouts, fail at once with the real error when a screen crashes (`<html data-design-error>`), and report progress with live status files and `[alert]` lines for slow screens and stalls. Previews and visual captures are deterministic: seeded `Math.random`, a paused virtual clock advanced step by step after loading (timer-driven demos are fast-forwarded), real-time animations made instant, continuous motion treated as steady state, one browser context per capture.
- **Why:** gaps surfaced one at a time when tests were added reactively (a fixed delay, looser TypeScript settings than builders', a stale dev server whose crash looked like "never settled"). Skipping tests to move faster would compound regressions across the 200-screen refactor.
- **Effect:** the first full runs found and fixed seven buttons rendering links without `nativeButton={false}`, a hydration mismatch in settings/localization, a Recharts warning on every chart, a race in the capture runner, Vite reloading pages mid-test (a dependency scan mistook demo text for an import), and four sources of nondeterminism in captures. Accessibility debt is now a baseline (1,314 violating elements on 193 screen/viewports) that Phase 6 drives down.

## D-014: Actions may resolve with nothing

*2026-11-13* · Phase 3

- **Decision:** `Action` is `(input) => Promise<ActionResult | void>`: a builder can pass a plain `async (x) => { await api(x) }`, return `ok()`/`fail()` on some paths, or throw. Biome's `noConfusingVoidType` is ignored on exactly the two lines that need `void` (the `Action` type and `optimistic`), each with its reason.
- **Why:** void-free alternatives reject real builder code; the tests showed TypeScript's contextual typing breaks every union without `void`. Requiring `return ok()` everywhere would add friction to every wiring.
- **Effect:** approved by the maintainer as a targeted exception; the rule stays on everywhere else.
- **Update, 2026-11-16 (Phase 7):** `layouts/split-resizable` needs the same splitter. With the maintainer's approval the pattern moved into one shipped helper, `PaneResizer` (`packages/ui/src/wirefront/pane-resizer.tsx`), used by both screens. The repo still has exactly one ignore for this rule, on that helper. Home and End now follow the WAI-ARIA pattern (smallest and largest size of the controlled pane), arrows and drags follow the reading direction, Enter and double-click reset.

## D-015: Screen Contract locked (v1)

*2026-11-13*

- **Decision:** lock the [Screen Contract](Screen-Contract) after the Phase 4 pilot (`auth/sign-in`, `tables/members`, `dashboards/metrics-overview`).
- **Why:** the three pilots cover the patterns the rest of the catalogue needs (forms, server-driven lists with mutations, read-only data). Converting them added five rules: unwired means hidden, raw values in and formatted out, confirmed destructive actions with rolled-back optimistic updates, server-safe schemas, and lists that report every change.
- **Effect:** every Phase 5+ screen is converted to this contract. Changes go through a pull request to `SCREEN-CONTRACT.md` with a decision here. The contract test checks fixtures against each operation's response schema, and the browser check fails a ready-to-wire screen with any axe violation in any declared state.

## D-016: Overlapping devl.dev and Wirefront screens are both kept

*2026-11-13*

- **Decision:** keep both screens of every overlapping pair, under titles that say how they differ. Slugs, URLs and registry item names don't change.
- **Why:** the pairs serve different needs (a rich interactive flow next to a compact layout), so builders get the choice.
- **Effect:** the pairs and their titles:

| devl.dev | Wirefront |
|---|---|
| `auth/sign-in`: Minimal sign-in | `auth/login`: Split login |
| `auth/sign-up`: Minimal sign-up | `auth/centered-signup`: Centered signup |
| `auth/first-run`: AI workspace setup | `auth/onboarding`: Setup with progress dots |
| `calendars/calendar-week`: Drag-and-drop week | `calendars/week`: Week schedule |
| `dashboards/revenue-overview`: Revenue Story | `dashboards/revenue`: MRR overview |
| `dashboards/status-console`: Status Console | `dashboards/services`: Service health |
| `dev-tools/issue-tracker`: Keyboard issue tracker | `tables/issues`: Faceted issues table |
| `dev-tools/docs-site`: Docs Site | `layouts/docs-tree`: Docs tree |
| `apps/mail`: Mail | `layouts/inbox-rail`: Inbox rail |
| `layouts/inset-shell`: Inset Shell | `layouts/app-shell`: App shell |
| `layouts/split-shell`: Split Shell | `layouts/three-pane`: Three-pane |
| `layouts/hairline-shell`: Hairline Shell | `layouts/workspace-rail`: Workspace rail |
| `settings/appearance-settings`: Appearance with live preview | `settings/appearance`: Appearance options |
| `settings/connectors`: Connector directory | `settings/integrations`: Integrations grid |
| `settings/developer-settings`: API Keys & Webhooks | `settings/webhooks`: Webhooks |
| `settings/notification-settings`: Notification channels | `forms/notifications`: Notification matrix |
| `settings/profile-settings`: Profile editor | `settings/profile`: Account profile |
| `settings/security-settings`: Security checklist | `settings/security`: Security overview |
| `settings/team-roles`: Members & Roles | `settings/permissions`: Permission matrix |
| `settings/settings-and-plans`: Settings & Plans | `settings/billing`: Billing |
| `tables/admin-users`: Admin Users | `tables/members`: Team members |

`auth/forgot-password` and `auth/reset-password` no longer overlap: reset-password is now the "choose a new password" step. `profile/social-profile` is titled Social profile next to `profile/hero`.


## D-017: The split shell's resize handle keeps the ARIA window-splitter pattern

*2026-11-13* · Phase 5

- **Decision:** the work-panel handle in `layouts/split-shell` stays a focusable `role="separator"` with `aria-valuenow/min/max` and arrow-key resizing. Biome's `useSemanticElements` is ignored on that one element, with its reason.
- **Why:** the rule suggests `<hr>`, which can't take focus or keyboard input; a `<button>` would lose the current width for screen readers. The WAI-ARIA window splitter pattern is the accessible choice.
- **Effect:** approved by the maintainer as a targeted exception; the rule stays on everywhere else.

## D-018: Screens read the clock only through the provider

*2026-11-13* · Phase 6

- **Decision:** contract rule 7 now covers clock reads anywhere in a screen, not only during render: `useWirefront().now` or `useFormat`, never `Date.now()` / `new Date()`. Ids and toast keys created in the browser come from a counter.
- **Why:** 13 screens read the wall clock in effects and handlers (and used it for ids), so a pinned `now` in tests and previews had no effect, and two ids made in the same millisecond collided. Render-time `Math.random` is already caught by the browser check's hydration test.
- **Effect:** a catalogue test fails on any clock read in a shipped screen (multi-line code samples on screen are ignored). `Math.random` stays allowed in timers and handlers.

## D-019: shadcn primitives in packages/ui are upstream copies; fixes live in screens and Wirefront helpers

*2026-11-13* · Phase 6

- **Decision:** `packages/ui/src/components/ui/<shadcn primitive>.tsx` is a verbatim copy of what `shadcn add` installs (base-nova), apart from our licence header, relative import paths and one unused `React` import our stricter typecheck rejects. Accessibility, motion and RTL fixes go in the screens (call-site classes and props) or in Wirefront helpers under `packages/ui/src/wirefront/`, which ship with the screens (e.g. `ScrollRegion`, `calendarLabels`, `ScreenBoundary`).
- **Why:** registry items declare primitives as shadcn dependencies, so builders get upstream files, not ours. Fixes made inside our copies (tab contrast, calendar day names, slider names, scroll-area orientation, skeleton motion, logical properties) only changed the showcase; the install test caught two that no longer typechecked. The copies had also drifted from upstream before (e.g. Card's `font-heading`).
- **Effect:** the install test fails when an installed primitive differs from ours. Builders on RTL get shadcn's primitives as shadcn ships them (some use physical classes, e.g. TableHead's `text-left`); the screens themselves use logical properties.

## D-020: Status tokens plus an 8-colour category palette

*2026-11-13* · Phase 6

- **Decision:** screens colour with theme tokens only. Status meaning uses success / warning / info / destructive. Everything categorical (labels, avatars, calendars, chart series) uses `category-1..8`, each with `-strong` (a fill that carries white text) and `-foreground` (text on tints), with light and dark values. White and black stay allowed.
- **Why:** 2,685 raw palette classes made screens impossible to theme; five chart tokens weren't enough distinct hues for avatars and labels (maintainer's choice).
- **Effect:** the tokens ship through registry cssVars; a catalogue test bans raw palette classes in shipped screens (CSS variable definitions excepted).
