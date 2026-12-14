# Tasks

## 1. Page

- [x] 1.1 Add the Tabby Plugins menu to the header in `site/template.html`, before the Source link. Verify: a unit test in `site/render.spec.mjs` finds the menu in the header nav with the two entries and their URLs, in order.
- [x] 1.2 Add the menu's styles to `site/style.css`, adapted from the tabby-tomux site, and let the header links wrap. Name tabby-tomux as a source in `NOTICE`. Verify: `npm run site` builds, and in a browser the open menu is fully on screen at 320 CSS pixels and at desktop width, in light and dark mode.
- [x] 1.3 Check in a browser that the menu opens and closes with the keyboard (Tab to it, then Enter or Space).

## 2. Checks

- [x] 2.1 Run `npm run typecheck`, `npm test` and `npm run build`. Verify: all pass with no new warnings.

## Workflow follow-up

- After merge, run the Pages workflow by hand on `main` (or make a release), then check the menu on the live site.
- Archive the change with openspec-archive once merged.
