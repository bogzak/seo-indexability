# XML sitemaps and fresh content

Use the section that answers the question. For an existing crawl, use the supplied XML or export. Never treat a crawl as an inventory of submitted URLs. Keep the report in the user's language.

## Can the engine use these files?

Record each file's exact URL, discovery or submission method, last processing record, HTTP result and parse coverage. Check UTF-8, XML escaping and absolute URLs. For a single sitemap check 50,000 page URLs and 50 MB **uncompressed**. For an index count sitemap files, up to 50,000. Count the uncompressed size of gzip files. An HTML navigation page can help discovery but cannot be submitted as a sitemap to Google Search Console. Inspect missing, corrupt and truncated children. Do not fetch embedded URLs or expand external entities when analyzing an export.

| Relationship | Google | Yandex |
|---|---|---|
| Sitemap → pages | [Location](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap) normally limits coverage to the containing directory and descendants. Account for direct submission through Search Console. | [URL location errors](https://yandex.ru/support/webmaster/ru/error-dictionary/sitemap) apply to pages outside the containing directory and descendants. Do not transfer Google's submission exception. Check the [same-domain requirements](https://yandex.ru/support/webmaster/ru/controlling-robot/sitemap). |
| Index → child sitemaps | [Index placement](https://developers.google.com/search/docs/crawling-indexing/sitemaps/large-sitemaps) requires the same directory or below. List individual sitemaps directly. Google does not support an index pointing to another index. Check the same site rule and any documented cross-site setup. | [Index warnings](https://yandex.ru/support/webmaster/ru/error-dictionary/sitemap) specify the same site. A sibling directory alone does not establish a Yandex rejection. Check each child's own scope. |

Example. An index under `/maps/` points to a file under `/products/` containing only product URLs in that directory. For Google, move the index to the root and update its references. Leave the product file in place. Check the old references and each engine's processing report. Treat a submitted file and a processed file separately.

## Which pages are missing?

1. Fix the intended list and exceptions with the owner. Establish the complete set of relevant maps for this release. For XML count direct `urlset/url/loc` entries in the [sitemap namespace](https://www.sitemaps.org/protocol.html). Separate child files, image URLs and [language alternatives](https://developers.google.com/search/docs/specialty/international/localized-versions). Check extension targets on their own merits before changing them.
2. Keep the file, occurrence, XML text of the URL and `lastmod`. Parse XML once. `<loc>https://site.test/a%2Fb?x=1&amp;y=2</loc>` gives `https://site.test/a%2Fb?x=1&y=2`. Preserve `%2F`, literal `+`, parameter order and repeated keys. Keep `/a%2Fb` and `/a/b` distinct. Count invalid entries, repetitions, unique URLs, intended matches and extras separately. If a relevant child is missing, unmatched targets remain unresolved. Never infer that a child missing from an export failed on the server.
3. Join from the owner's list to map entries and crawl responses independently by exact URL. Preserve initial redirects, blocked, skipped, failed and missing targets. Check crawl seeds before claiming independent discovery. Report matches after normalization or parameter removal separately and keep every original URL. A 200 on `/p` leaves the response to `/p?ref=x` unknown if the crawler stripped `ref` before requesting it.
4. Retest the generator against the same policy with one required URL and one intentional exclusion. A URL may belong in the map and still carry an unintended `noindex` or canonical. Fix the producer of that restriction. Removing a URL from a map cannot enforce privacy.

## Which Yandex report did the owner export?

- The [Sitemap-based archive](https://yandex.ru/support/webmaster/ru/service/stat-all-pages) requires a sitemap fetched by Yandex. It can include variants declaring a canonical to a listed URL. Join on `url`. Keep `fromSitemap`, the declared `relCanonical`, search `status`, crawler `httpCode` and `lastAccess` separate. A variant with `fromSitemap=false` does not prove a sitemap omission or Yandex's choice of canonical.
- The [Searchable pages list](https://yandex.ru/support/webmaster/ru/service/searchable) can show up to 50,000 participating URLs. An absent row leaves participation unknown. For recent changes, order each URL's `event` records by the search database's `updateDate`. Keep the robot visit date `lastAccess` separate. Check for later events and the current status before counting exclusions.

Record report dates, filters and coverage. Count confirmed inclusions, exclusions and unknowns over the owner's targets. Report extra URLs separately.

## Did a new version reach search?

- In a page entry compare `lastmod` with a substantial published change. In an index compare it with the child file's revision. For Google use a date alone or include a time zone with the time. A timestamp such as `2026-12-27T09:00:00` has no offset. Verify the reporting clock before adding one. Keep date-only evidence at day precision when comparing releases. Shared timestamps invite a sample check against revision history. [Google](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap) relies on verifiably accurate dates and ignores `priority` and `changefreq`. [Yandex](https://yandex.ru/support/webmaster/ru/controlling-robot/sitemap) describes relative `priority` for crawl order. Setting every URL to the same value gives no ordering. Promise neither timing nor rankings.
- For each URL and engine compare the published version with the body actually served to a verified search crawler. Check [Google](https://developers.google.com/crawling/docs/crawlers-fetchers/verify-google-requests) and [Yandex](https://yandex.ru/support/webmaster/ru/robot-workings/check-yandex-robots) identity and purpose. Keep inspection tools, sitemap fetches, gaps in log coverage and site-side tests separate. A 200 can serve an old version. A [304](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.4.5) sends no new body. Check prior copies, validators, CDN and origin before assigning cause.
- Report delivery, the dated index record and the remaining check separately. A verified fetch after release does not establish which version appears in search.
