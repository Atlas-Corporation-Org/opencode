# Atlas OpenCode fork

This repository is the **Atlas fork of [OpenCode](https://github.com/anomalyco/opencode)**
(`upstream`), maintained by Atlas Corporation. The fork stays as close to upstream
as possible; the Atlas-specific layer lives **outside** this repository.

## What the Atlas commit changes (branch `atlas` only)

- Product name a user sees: **"Atlas OpenCode"** — web app title
  (`packages/app/index.html`), web manifest
  (`packages/ui/src/assets/favicon/site.webmanifest`, via the
  `packages/app/public/site.webmanifest` symlink), terminal UI title
  (`packages/tui/src/app.tsx`), and the Windows executable description
  (`packages/*/script/build.ts`, set only for native Windows builds because Bun
  forbids exe metadata while cross-compiling).
- Names and titles only. No logo, no colour changes. Binary names, package
  names, internal IDs and the upstream version numbering are untouched.
- `.github/workflows/atlas-build.yml`: workflow_dispatch build of the
  windows-x64 and linux-x64 executables, no secrets used. Windows is built
  natively on a Windows runner because Bun forbids exe metadata while
  cross-compiling.

## Branch policy

- `atlas` = exactly one upstream release tag + one small Atlas commit on top.
- `dev` mirrors upstream `main` untouched (used for tracking and future rebases).

## Taking in a new upstream release

1. `git fetch upstream --tags`
2. `git checkout dev && git merge --ff-only upstream/main && git push origin dev`
3. `git checkout atlas && git reset --hard <new-upstream-tag>`
4. Re-apply the Atlas commit (`git cherry-pick atlas-fork-name` or replay the
   small diff: the files listed above + `atlas-build.yml` + this file).
   Conflicts should be rare: all edits are single strings or new files.
5. `git push --force-with-lease origin atlas`, then run `atlas-build.yml`.

## Atlas layers outside this repo

- Atlas harness layer (skills, guards, instance config):
  `C:/Users/Gebruiker/dev/atlas-opencode`
- Instance tooling (health checks, fleet plumbing):
  `C:/Users/Gebruiker/dev/atlas-stack-health/atlas-instance`

## Licence

The licence stays **MIT** (upstream OpenCode is MIT; no licence files changed).
