# Decisions

Each decision records what was decided, why, and what it changes. Newest at the bottom.

## Open decisions

| # | Question | Options | Needed by |
|---|---|---|---|
| O-1 | Form library | Base UI `Form` (no extra dependency) · React Hook Form | Phase 3 |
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
| `form`, `field`, `fieldset` | `field` + the chosen form library (O-1) |
| `frame`, `group`, `meter`, `toolbar`, `segmented-control`, `checkbox-group`, `number-field`, `auth-split-layout` | rebuilt as `@wirefront/*` items |
| everything else (`button`, `dialog`, `select`, `tabs`, `table`, …) | same name |

## D-005: Backend-agnostic screen contract

*2026-11-12*

- **Decision:** screens never fetch, route or pick a backend. Data and actions arrive through props; framework concerns go through `WirefrontProvider`.
- **Why:** builders use every stack. Wirefront's value is that the UI is finished and wiring is a few lines in whatever stack they chose.
- **Effect:** see [Screen Contract](Screen-Contract).
