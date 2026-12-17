# Tasks

## 1. Page

- [x] 1.1 Add tabby-browser-picker to the Tabby Plugins menu in `site/template.html`. Verify: the menu test in `site/render.spec.mjs` expects the three entries and their URLs, in order.

## 2. Checks

- [x] 2.1 Run `npm run typecheck`, `npm test`, `npm run build` and `npm run site`. Verify: all pass with no new warnings.
- [x] 2.2 Open the menu in a browser at 320 CSS pixels and at desktop width. Verify: the whole menu is on screen and the page does not scroll sideways.

## Workflow follow-up

- After merge, run the Pages workflow by hand on `main` (or make a release), then check the menu on the live site.
