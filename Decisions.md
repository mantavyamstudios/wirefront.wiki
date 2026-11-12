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
- **Effect:** done in Phase 1, before the screen refactor. Components with no shadcn equivalent become `@wirefront/*` registry items.

| coss ui | shadcn/ui (Base UI) |
|---|---|
| `menu` | `dropdown-menu` |
| `toast` | `sonner` (or a Base UI Toast item) |
| `preview-card` | `hover-card` |
| `otp-field` | `input-otp` |
| `autocomplete` | `combobox` |
| `form`, `field`, `fieldset` | `field` + Base UI `Form` ([D-006](#d-006-base-ui-for-everything-including-forms)) |
| `frame`, `group`, `meter`, `toolbar`, `segmented-control`, `checkbox-group`, `number-field`, `auth-split-layout` | rebuilt as `@wirefront/*` items |
| everything else (`button`, `dialog`, `select`, `tabs`, `table`, …) | same name |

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
