# Tasks

## 1. Package check

- [x] 1.1 Add `scripts/check-package.mjs` from tabby-drop-n-paste (design D1), with the expected list `LICENSE`, `README.md`, `dist/index.js`, `package.json`, and make it accept the output of npm 11 and npm 12 (design D6). Verify: `diff` against drop-n-paste's copy with the same npm 12 fix shows only the removed `dist/THIRD-PARTY-LICENSES.txt` line.
- [x] 1.2 Add `"check:package": "npm pack --dry-run --json | node scripts/check-package.mjs"` to `package.json` (design D2). Verify:
  - after `npm run build`, `npm run check:package` passes and lists four files;
  - with an extra `dist/index.js.map` it fails and names that file;
  - without `dist/index.js` it fails and names it;
  - `echo nope | node scripts/check-package.mjs` exits 2;
  - the first three also hold with npm 12.
- [x] 1.3 Document the command in `AGENTS.md` (Commands and "Done means") and in `README.md` (Development). Verify: both name `npm run check:package` and the four files match the script's list.

## 2. CI and release

- [ ] 2.1 Add a `Check package` step (`npm run check:package`) to `.github/workflows/ci.yml`, after `Build`. Verify: the step runs and passes on Linux, macOS and Windows in the pull request's checks.
- [x] 2.2 Replace the `Pack`, `Check package contents` and `Upload package` steps in `.github/workflows/release.yml` as in design D3. Verify: the two shell steps run locally in bash with `RUNNER_TEMP` set to an empty folder, pass on a clean build and fail with an extra file in `dist/`; nothing refers to `steps.pack` any more; the artifact is still named `package`; `actionlint` passes if available.
- [x] 2.3 Update `doc/RELEASING.md`: what `verify` checks, and the new CI step. Verify: the text matches both workflows.

## 3. Checks

- [x] 3.1 Run `npm run typecheck`, `npm test`, `npm run build`, `npm run check:package` and `openspec validate add-package-check --strict`. Verify: all pass with no new warnings.

## Workflow follow-up

- At the next release, check in the `verify` job's log that the package check ran and listed four files.
- Archive the change with openspec-archive-change once merged.
