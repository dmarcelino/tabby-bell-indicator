# Proposal

## Why

tabby-browser-picker, a fourth Tabby plugin by the same author, is published and has its own site. The Tabby Plugins menu on the project page links to the author's other plugins, but not to this one.

## What Changes

- The Tabby Plugins menu gets a third entry, after tabby-drop-n-paste: tabby-browser-picker, `https://tabby-browser-picker.dariomarcelino.com/`.

Not in scope: deploying the page (it deploys after a release, or when the Pages workflow is run by hand).

## Capabilities

### New Capabilities
<!-- None. -->

### Modified Capabilities
- `project-website`: the Tabby Plugins menu also links to tabby-browser-picker.

## Impact

- **Repo files:** `site/template.html`, `site/render.spec.mjs`.
- **Deployed site:** the menu changes from the next deploy on.
- **Plugin:** none. Nothing in `src/` or the bundle changes.
- **Dependencies:** none added.
