# Distribution

How builders get Wirefront screens into their projects.

## Install with the shadcn CLI

Target experience once [Phase 2](Roadmap#phase-2-a-registry-that-installs) and [Phase 8](Roadmap#phase-8-launch) land:

```bash
# one-time: add the namespace (not needed once listed in the shadcn directory)
npx shadcn@latest registry add @wirefront=https://<domain>/r/{name}.json

# install a screen; shadcn/ui primitives it needs are installed too
npx shadcn@latest add @wirefront/tables-members
```

The registry serves:

- `/r/{name}.json`: one item per screen (`<category>-<design>`, e.g. `tables-members`), plus Wirefront's own components (`command`, `otp-field`, …). Every file installs under a `wirefront/` folder ([D-012](Decisions#d-012-wirefront-files-install-under-wirefront-folders)).
- `/r/registry.json`: the index, with `name`, `type` and `description` per item (searchable by the CLI).

Every item and the index are validated against shadcn's own schemas (`shadcn/schema`) in `npm test`, and `npm run test:install` installs them all into fresh Next.js, Vite and TanStack Start apps.

## shadcn registry directory

Listing Wirefront in the official directory lets builders install `@wirefront/…` with no setup. Before submitting:

- [ ] Registry hosted on a stable public domain, served over HTTPS without a bot challenge (the directory monitors availability and hides registries that are down for 7 days)
- [ ] Valid `registry.json` index
- [ ] Every item installs cleanly (Phase 2 CI job green)
- [ ] Licence clearly stated on the site and in every installed file

Then open a pull request to [shadcn-ui/ui](https://github.com/shadcn-ui/ui) adding `@wirefront` to the registry directory, following the contribution steps in the shadcn docs at that time.

## Licence on install

Installed screens are AGPL-3.0 (see [Decisions](Decisions#d-001-wirefront-stays-agpl-30)). Each file carries:

```ts
// SPDX-License-Identifier: AGPL-3.0-only
// Wirefront © 2026 Mantavyam Studios — https://github.com/mantavyamstudios/wirefront
```

## Hosting

Not decided yet ([open decision O-2](Decisions#open-decisions)). The site build needs `VITE_SITE_URL` set to the public domain so canonical and social URLs are absolute.
