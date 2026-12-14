# Proposal

## Why

The author's Tabby plugins each have a project page, and the tabby-tomux page already links to the others from a "Tabby Plugins" menu in its header. The tabby-bell-indicator page links to none of them, so a visitor here can't find the other plugins.

## What Changes

- The page header gets a "Tabby Plugins" menu, before the Source and npm links, with two entries:
  - tabby-tomux, `https://tabby-tomux.dariomarcelino.com/`
  - tabby-drop-n-paste, `https://tabby-drop-n-paste.dariomarcelino.com/`
- The menu is a `<details>` element, as on the tabby-tomux page, so it needs no JavaScript.
- The header links may wrap onto a second line, so the header fits narrow screens.

Not in scope:
- deploying the page (it deploys after a release, or when the Pages workflow is run by hand);
- the header of the other plugins' sites.

## Capabilities

### New Capabilities
<!-- None. -->

### Modified Capabilities
- `project-website`: adds a requirement that the header has a Tabby Plugins menu.

## Impact

- **Repo files:** `site/template.html`, `site/style.css`, `site/render.spec.mjs`, `NOTICE`.
- **Deployed site:** the header changes from the next deploy on.
- **Plugin:** none. Nothing in `src/` or the bundle changes.
- **Dependencies:** none added.
