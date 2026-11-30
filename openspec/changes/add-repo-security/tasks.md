# Tasks

## 1. Repository settings

- [x] 1.1 Turn on Dependabot alerts, Dependabot security updates and private vulnerability reporting with `gh api`. Verify: `vulnerability-alerts` returns 204; `automated-security-fixes` and `private-vulnerability-reporting` report `enabled: true`.
- [x] 1.2 Turn on CodeQL default setup (`state=configured`, `query_suite=default`). Verify: `code-scanning/default-setup` reports `configured` with `actions` and `javascript-typescript`, and the first CodeQL run completes.
- [x] 1.3 Turn on secret scanning and push protection. Verify: `security_and_analysis` on the repo shows both `enabled`.
- [x] 1.4 Add a `required_status_checks` rule to the "Main branch" ruleset (27968570). It requires `Check (ubuntu-latest)`, `Check (macos-latest)` and `Check (windows-latest)` from GitHub Actions, non-strict, and keeps the existing rules and Admin bypass. Verify: `rules/branches/main` lists `deletion`, `non_fast_forward` and `required_status_checks`.

## 2. Repository files

- [x] 2.1 Add the `npm` entry to `.github/dependabot.yml` as in design.md (ignores, groups, monthly, 7-day cooldown). Verify: `zizmor .github/` reports no findings, and the file validates against GitHub's dependabot.yml schema. (Done: zizmor reports nothing new; its one low finding is already in `release.yml` on `main`. The schema validator wasn't run, so the YAML was parsed and its keys checked by hand.)
- [x] 2.2 Add `SECURITY.md` covering supported versions, private reporting, scope and response expectations. Verify: the Security tab's policy page shows it after merge, and it contains no email address or personal details.
- [x] 2.3 Run `npm run typecheck`, `npm test` and `npm run build`. Verify: all pass with no new warnings.

## 3. Integration

- [x] 3.1 Open the PR. Verify: the three `Check (...)` jobs show as Required and pass, and CodeQL runs on the PR.

## Workflow follow-up

- After merge, check Insights → Dependency graph → Dependabot for config errors.
- Archive the change with openspec-archive once merged.
