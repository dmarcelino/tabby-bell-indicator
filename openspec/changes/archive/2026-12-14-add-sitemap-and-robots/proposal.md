# Proposal

## Why

The project page at `tabby-bell-indicator.dariomarcelino.com` returns 200, has a canonical URL that points to itself and no `noindex`, but `/robots.txt` and `/sitemap.xml` both return 404. Crawlers get no sitemap and no explicit crawl rules for this host.

## What Changes

- The page build writes two more files into `_site/`:
  - `sitemap.xml`, listing the page's canonical URL;
  - `robots.txt`, which allows all crawlers and points to that sitemap.
- Both are generated from the same `SITE_URL` the canonical link uses, so they can't name a different host.

Not in scope:
- deploying the page (it deploys after a release, or when the Pages workflow is run by hand);
- submitting the sitemap to a search engine's console;
- `<lastmod>`, `<changefreq>` and `<priority>` in the sitemap. The build has no reliable date for when the content last changed, and Google ignores the other two.

## Capabilities

### New Capabilities
<!-- None. -->

### Modified Capabilities
- `project-website`: adds a requirement that the site serves a sitemap and a robots.txt that refers to it.

## Impact

- **Repo files:** `site/render.mjs`, `site/build.mjs`, `site/render.spec.mjs`.
- **Deployed site:** two new files, `/robots.txt` and `/sitemap.xml`, from the next deploy on.
- **Plugin:** none. Nothing in `src/` or the bundle changes.
- **Dependencies:** none added.
