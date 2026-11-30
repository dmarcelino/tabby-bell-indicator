# Proposal

## Why

The repo is public and published to npm, but GitHub's free security features were off. No one was told about vulnerable dependencies, and there was no private way to report a vulnerability. Nothing stopped a pull request from being merged into `main` while CI was red. Dependabot only updated GitHub Actions, so the npm dev dependencies went stale. A plain npm entry isn't safe, though: Angular, RxJS and the Tabby packages must match the Tabby release the plugin targets.

## What Changes

- Repository settings turned on:
  - Dependabot alerts and Dependabot security updates;
  - private vulnerability reporting;
  - CodeQL default setup (GitHub Actions and JavaScript/TypeScript);
  - secret scanning with push protection.
- The "Main branch" ruleset now requires the three CI checks (`Check (ubuntu-latest)`, `Check (macos-latest)`, `Check (windows-latest)`) to pass before a change reaches `main`.
- `.github/dependabot.yml` gets an `npm` entry: monthly, with a 7-day cooldown.
  - It ignores the packages Tabby provides at runtime.
  - It keeps TypeScript on 4.9 and `@types/node` on 20.
  - It groups the build tooling into one PR and the test and site tooling into another.
- A new `SECURITY.md` says how to report a vulnerability privately and what is in scope.

Not in scope:
- triaging the dev-only alerts that appear once alerts are on;
- bumping `vitest` to a new major version;
- any change to the plugin's code or bundle.

## Capabilities

### New Capabilities
- `repository-security`: how vulnerabilities are reported, how dependencies are kept up to date without breaking compatibility with the host, and what a change needs before it reaches `main`.

### Modified Capabilities
<!-- None. plugin-release's "Continuous integration checks" requirement is unchanged; this change only makes those checks required. -->

## Impact

- **Repo files:** `.github/dependabot.yml` (changed), `SECURITY.md` (new).
- **GitHub settings** (made with `gh api` after the maintainer confirmed):
  - security and analysis settings;
  - private vulnerability reporting;
  - CodeQL default setup;
  - ruleset 27968570.

  They aren't in the diff, so the PR lists them.
- **Runtime:** none. The plugin code and the published package are unchanged.
- **Maintainer workflow:** pushing straight to `main` still works for repo admins, but GitHub logs it as a ruleset bypass.
