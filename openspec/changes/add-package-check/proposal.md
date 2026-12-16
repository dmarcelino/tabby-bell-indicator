# Proposal

## Why

What goes into the npm package is only checked when a version tag is pushed, by shell code inside `release.yml`. A change that breaks the package therefore passes CI and only fails at release time, when the tag already exists and can't be moved. The release check also accepts any file under `dist/` except source maps, so an unexpected file there would be published.

tabby-drop-n-paste and tabby-tomux already solve this with an `npm run check:package` script that runs in CI, locally and in the release. This change brings it to this plugin.

## What Changes

- A new script, `npm run check:package`, fails unless `npm pack` would ship exactly `package.json`, `README.md`, `LICENSE` and `dist/index.js`. It names each missing or unexpected file.
- CI runs it after the build, on Linux, macOS and Windows.
- The release workflow uses the same script on the package it publishes, in place of its own shell check. The release check becomes stricter: any other file under `dist/` now stops the release.
- `AGENTS.md`, `README.md` and `doc/RELEASING.md` describe the check.

The published package doesn't change: today's build already holds exactly these four files.

Not in scope:
- narrowing `files` in `package.json` from `dist` to `dist/index.js`;
- running typecheck and tests in `prepublishOnly`, as the other two plugins do;
- pointing the script at more than the file list, for example at bundled dependencies or package size.

## Capabilities

### New Capabilities
<!-- None. -->

### Modified Capabilities
- `plugin-release`: the package holds exactly the listed files instead of at least those files, and CI checks this on every pull request and every push to `main`.

## Impact

- **New file:** `scripts/check-package.mjs`.
- **Changed files:** `package.json` (one script), `.github/workflows/ci.yml`, `.github/workflows/release.yml`, `AGENTS.md`, `README.md`, `doc/RELEASING.md`.
- **Plugin:** none. Nothing in `src/` or the bundle changes.
- **Dependencies:** none added.
