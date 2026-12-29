# Changelog

## 1.0.0-rc.9

- Check which robots.txt retrieval could explain a saved response or skip after resuming an OpenLinx crawl.
- Include the URL request time and attempt count in the origin report. Compare expected child pages even when every Rule total agrees.

## 1.0.0-rc.8

- Check the size of robots.txt and the Yandex rule count separately. Test public paths before combining rules.
- Distinguish an unavailable robots file from a page response. Check the received file when a parser could have omitted a rule.

## 1.0.0-rc.7

- Separate response headers from Page flags and distinguish 204 and 205 from a sparse 200 or an incomplete 206.
- Show the number of parameter filters, Page availability and response completeness in the shared OpenLinx queries.
- Check named robots tags in the body for Google and distinguish missing headers from a recorded empty array.
- Explain how to replace a manual installation without retaining files from older versions.

## 1.0.0-rc.6

- Preserve escaped URL paths when reading sitemaps. Separate exact matches from crawler normalization and parameter removal.
- Reconcile the Yandex Webmaster archive, search list and change events. Count changes to indexing directives only for comparable observations.
- Check repeated X-Robots-Tag headers in an OpenLinx crawl, including responses without a Page row.

## 1.0.0-rc.5

- Ship the instructions, examples and agent prompts in English. Use the repository or a versioned download to install the skill.

## 1.0.0-rc.4

- Check Googlebot access independently from special-purpose Shopping, Ads and safety requests. Verify crawler class and purpose before interpreting a 200.

## 1.0.0-rc.3

### Changed

- Separate robots retrieval, per-token permission, actual requests and search reports. Check 429, 5xx, cache gaps, cross-origin redirects and conditional 304 responses. Check nested sitemap indexes and timestamps without offsets.
- Choose search engines from the requested market and page language independently of the conversation language.

## 1.0.0-rc.2

Release candidate prepared on 27 December 2026.

### Added

- Check XML sitemap scope separately for Google and Yandex. Distinguish the placement of child files from the scope of page entries.
- Reconcile the owner's inventory with complete or partial exports while keeping images and language alternatives separate.
- Compare page and sitemap dates, crawler identity, delivered versions and search reports after a release. See the price change example.

## 1.0.0-rc.1

Release candidate prepared on 27 December 2026.

### Added

- Check discovery, crawl permission, HTTP responses and indexing directives by URL, robot and date for Google and Yandex.
- Match target lists to crawl exports while keeping skipped requests, missing rows and deliberate exclusions separate.
- Plan launch checks and retest changes against dated search reports, with a control page for each fix.
- Work through the examples or inspect a saved OpenLinx schema 1 crawl with optional read-only queries.
