# Design

## Context

See proposal.md for the motivation. The plugin has no runtime `dependencies`: webpack treats Angular, RxJS, Tabby and Node built-ins as externals, so `dist/index.js` contains only the plugin's own code. All 17 issues `npm audit` reports are in dev dependencies, and 15 of them are in packages pinned to the Tabby release.

## Goals / Non-Goals

**Goals:**
- Turn on GitHub's free security features with as little ongoing noise as possible.
- Make Dependabot's npm updates safe to merge without checking upstream Tabby each time.

**Non-Goals:**
- Fixing or dismissing the existing alerts.
- Making any setting reproducible from code. Settings changes are documented in the PR and in this change, as with the release pipeline's GitHub settings.

## Decisions

- **Ignore host packages with name patterns, not version caps.** Any Angular, RxJS or Tabby bump has to follow a Tabby upgrade, which is a deliberate change made by hand. A wildcard `ignore` is simpler than tracking a version cap per package. Alternative: `versioning-strategy` or per-package caps. Rejected because a cap has to be updated every time Tabby moves.
- **Ignore TypeScript minor and major updates; ignore `@types/node` major updates.** Angular 15 requires TypeScript `>=4.8.2 <5.0`. Node 20 typings match the Node line the code targets. Patch updates still flow.
- **Group tooling into two PRs.** Build tooling changes together and is checked by `npm run build`. Test and site tooling is checked by `npm test` and `npm run site`. Two groups keep a broken bump easy to trace without one PR per package.
- **Monthly schedule, 7-day cooldown.** Matches the existing Actions entry's cooldown. Monthly keeps the PR volume low for dev-only tooling. Security updates are not held to the schedule.
- **Required checks: non-strict, admin bypass kept.** `strict_required_status_checks_policy: false`, so Dependabot PRs don't have to be rebased every time `main` moves. The existing Admin bypass stays, so the maintainer can still push small doc commits straight to `main`. The required contexts are bound to the GitHub Actions app (id 15368), so only Actions can satisfy them.
- **CodeQL default setup rather than a workflow file.** Default setup needs no YAML to maintain, and it covers the `actions` language, which audits the release workflow that publishes to npm.
- **No SPDX header in `SECURITY.md`.** CLAUDE.md requires one on source files only. The repo's other Markdown files have none.

## Risks / Trade-offs

- [Turning on alerts shows about 17 alerts that can't be fixed] → Leave them for a separate triage pass. Dismiss host-pinned ones as dev-only, tolerable risk.
- [A Dependabot ignore might also suppress a security update for a host package] → Intended: such a fix still has to wait for Tabby. The alert stays visible.
- [Required checks block merges if CI is broken for reasons outside the PR] → Admin bypass remains available.
