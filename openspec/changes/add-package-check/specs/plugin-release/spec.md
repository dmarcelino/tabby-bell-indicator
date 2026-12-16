# Spec Delta

## MODIFIED Requirements

### Requirement: Published package contents
Each published package SHALL contain exactly the built plugin bundle (`dist/index.js`), `LICENSE`, `README.md` and `package.json`, and no other file. It SHALL NOT contain source files, tests or Tabby, Angular or RxJS code. The repository SHALL provide one command that checks the file list without publishing, and the release SHALL apply the same check.

#### Scenario: Package contents are checked before publishing
- **WHEN** the release workflow packs the package
- **THEN** it fails without publishing if `dist/index.js`, `LICENSE` or `README.md` is missing, or if the package holds any file not listed above

#### Scenario: Package contents are checked locally
- **WHEN** someone runs the package check after a build and the package would hold exactly the listed files
- **THEN** the check succeeds and prints the files

#### Scenario: Unexpected file in the package
- **WHEN** the package would also hold another file, for example `dist/index.js.map`
- **THEN** the check fails and names that file as unexpected

#### Scenario: Missing file in the package
- **WHEN** the package check runs and `dist/index.js` has not been built
- **THEN** the check fails and names `dist/index.js` as missing

#### Scenario: Manual publish from a clean checkout
- **WHEN** someone runs `npm publish` in a checkout with no `dist/` folder
- **THEN** the plugin is built before the package is packed

### Requirement: Continuous integration checks
Every pull request and every push to `main` SHALL run typecheck, unit tests, build and the package-contents check on Linux, macOS and Windows. A failure on any of them SHALL mark the check as failed.

#### Scenario: Pull request with a failing test
- **WHEN** a pull request makes a unit test fail on any of the three operating systems
- **THEN** the CI check on that pull request reports failure

#### Scenario: Pull request that changes the package contents
- **WHEN** a pull request makes the package miss a listed file or hold an extra one
- **THEN** the CI check on that pull request reports failure

#### Scenario: Pull request with passing checks
- **WHEN** typecheck, tests, build and the package-contents check pass on all three operating systems
- **THEN** the CI check reports success
