# Design

## Context

See `proposal.md` for the motivation. What shapes the approach:

- `release.yml` packs the package in the repo root, passes the tarball's name on as a step output, and checks `tar -tzf` output with `grep`. The `publish` job downloads the artifact named `package` and expects exactly one `.tgz` in it.
- `package.json` lists `files: [dist, LICENSE, README.md]`, so everything under `dist/` is packed. `NOTICE` is not packed: it covers only `site/`, which isn't in the package either.
- The production build writes only `dist/index.js` and empties `dist/` first. `npm run watch` also writes a source map there.
- tabby-drop-n-paste has `scripts/check-package.mjs` (MIT, same author). tabby-tomux uses a copy of it. The two differ only in their headers and file lists.

Tried on 2026-12-16 in a scratch clone of `13715ff` with drop-n-paste's script and this plugin's file list (macOS, Node 24.22, npm 11.19): it passed on a production build, and failed as intended with an extra `dist/index.js.map`, without `dist/index.js`, and on input that isn't npm's JSON.

## Goals / Non-Goals

**Goals:**
- One file list, used locally, in CI and in the release.
- The same script and workflow steps as the other two plugins, so a fix in one can be copied to the others.

**Non-Goals:**
- Sharing the script between the plugins as a package or from the superproject. Each plugin must build and release from its own clone.

## Decisions

### D1: Port drop-n-paste's script
`scripts/check-package.mjs` is copied from tabby-drop-n-paste, with the expected list changed to `LICENSE`, `README.md`, `dist/index.js`, `package.json`, and with support for npm 12 added (D6). It reads npm's JSON from stdin, prints one line per problem, and exits 1 on a wrong file list and 2 on unreadable input.

Copy from drop-n-paste, not from tomux: drop-n-paste's copy is the original and is MIT like this plugin, while tomux's is marked GPL-3.0-only.

*Alternative:* move the existing shell check into a script. It needs bash, `tar` and `grep`, which npm scripts on Windows can't rely on, and it would be a third version of the same check.

### D2: `npm pack --dry-run --json | node scripts/check-package.mjs`
The script has the same name and command as in the other plugins. A dry run writes no tarball, and a pipe works in both `sh` and `cmd.exe`, which npm uses on Windows.

It doesn't build first. Without a build it fails with `missing dist/index.js`; after `npm run watch` it fails on the source map. Both messages say what is wrong.

### D3: The release checks the package it publishes
The `Pack` step packs into `$RUNNER_TEMP/pkg` and saves npm's JSON. The `Check package contents` step runs the script on that JSON, requires exactly one `.tgz` and prints its contents. The upload step takes the `.tgz` from the same folder. These are drop-n-paste's steps. The artifact keeps its name, so the `publish` job doesn't change.

*Alternative:* leave `release.yml` alone and only add the script to CI. That is less risk to the release, but leaves two lists that can drift apart, and the weaker one would guard what is published.

### D4: `files` stays `dist`
With `files: [dist]`, an unexpected build output makes the check fail, so someone looks at it. With `dist/index.js` it would be left out silently.

*Trade-off:* the other two plugins do list single files. The published result is the same.

### D5: No unit test for the script
The other plugins have none either. CI runs the passing case on three operating systems for every pull request, and the tasks check the failing cases by hand.

### D6: Accept the output of npm 11 and npm 12
npm 11 prints `npm pack --json` as an array of packages, npm 12 as an object keyed by package name. The original script accepts only the array, so on npm 12 it fails on a correct package (reproduced with npm 12.2.3). CI and the release pin Node 24, not npm, and contributors may use either version. The script therefore takes the values of whichever it gets and still requires exactly one package.

The same fix goes into tabby-drop-n-paste and tabby-tomux, in their own pull requests, so the copies stay the same apart from their headers and file lists.

## Risks / Trade-offs

- **[Risk] The changed release steps only run for real at the next tag.** → They are copied from a workflow with the same structure, and the tasks run their shell code locally. They run in `verify`, before anything is published, so a mistake stops the release without publishing.
- **[Risk] A later change adds a file to the package on purpose, and CI fails.** → Intended. Adding it to the list in `scripts/check-package.mjs` makes the change explicit.
- **[Risk] npm changes its `--json` output again.** → The script exits 2 and prints what it got, so the check fails instead of passing by accident.
