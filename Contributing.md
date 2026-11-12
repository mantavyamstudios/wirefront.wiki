# Contributing

Thanks for helping make Wirefront ready to wire.

## Before your first pull request

1. Read the [Screen Contract](Screen-Contract): every screen change should move a screen towards its definition of done.
2. Pick a task from the [Roadmap](Roadmap) or an open issue, and comment that you're taking it.
3. Sign the CLA (below).

## Contributor License Agreement

Wirefront is AGPL-3.0. Contributions are accepted under the [Wirefront CLA](https://github.com/mantavyamstudios/wirefront/blob/main/CLA.md), which grants Mantavyam Studios the right to distribute your contribution, including under a different licence later. You keep the copyright in your work.

The first time you open a pull request, the CLA bot comments with instructions. Reply on the pull request with:

> I have read the CLA Document and I hereby sign the CLA

You only sign once; it covers all your future contributions. Why a CLA and not a DCO is recorded in [Decisions](Decisions#d-003-cla-for-contributors).

## Local development

```bash
npm install
npm run dev               # http://localhost:4000
npm run typecheck
npm run audit:responsive  # needs the dev server
```
