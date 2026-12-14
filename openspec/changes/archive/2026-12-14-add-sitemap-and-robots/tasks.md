# Tasks

## 1. Build

- [x] 1.1 Add `buildSitemap()` and `buildRobots()` to `site/render.mjs`, both derived from `SITE_URL`. Verify: unit tests in `site/render.spec.mjs` cover the sitemap's single URL, its match with the canonical, and the robots.txt rules and `Sitemap:` line.
- [x] 1.2 Write `sitemap.xml` and `robots.txt` into `_site/` in `site/build.mjs`. Verify: `npm run site` lists both files and they exist in `_site/`.

## 2. Checks

- [x] 2.1 Run `npm run typecheck`, `npm test` and `npm run build`. Verify: all pass with no new warnings.

## Workflow follow-up

- After merge, run the Pages workflow by hand on `main` (or make a release), then check that `/robots.txt` and `/sitemap.xml` return 200 on the live site.
- Archive the change with openspec-archive once merged.
