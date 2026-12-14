## ADDED Requirements

### Requirement: Site has a sitemap and a robots.txt that refers to it
The page build SHALL produce `sitemap.xml` and `robots.txt` next to the page, so they are served at `/sitemap.xml` and `/robots.txt`. The sitemap SHALL list the page's canonical URL and nothing else. The robots.txt SHALL allow all crawlers to fetch every path and SHALL give the sitemap's absolute URL on the page's own domain.

#### Scenario: Crawler fetches robots.txt
- **WHEN** a crawler requests `https://tabby-bell-indicator.dariomarcelino.com/robots.txt`
- **THEN** it gets a file that disallows nothing for any user agent and contains the line `Sitemap: https://tabby-bell-indicator.dariomarcelino.com/sitemap.xml`

#### Scenario: Crawler fetches the sitemap
- **WHEN** a crawler requests `https://tabby-bell-indicator.dariomarcelino.com/sitemap.xml`
- **THEN** it gets a sitemaps.org URL set with exactly one URL, `https://tabby-bell-indicator.dariomarcelino.com/`

#### Scenario: Sitemap matches the canonical
- **WHEN** the page is built
- **THEN** the URL in `sitemap.xml` is the same as the page's `<link rel="canonical">`
