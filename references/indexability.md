# Can this URL participate in search?

Topic `indexability.access`. Google and Yandex web search, reviewed 2026-12-27. Use with [evidence and acceptance](evidence.md). Decide per URL, robot and date. Separate four stages below. Leave a stage open if its evidence is unavailable.

## 1. Discovery and request

Start with the intended address. A missing crawl row may reflect the seed, limits, filters, an interrupted queue or missing links. Check the inventory, incoming links, submitted sitemap and last verified bot request when available. A crawler's scheduled request is no evidence that a search engine visited.

For file failures, matching rules and OpenLinx checks use [the robots workflow](robots.md). For a specific robot, inspect the applicable `robots.txt` for that origin, its response and the exact path including parameters. Record the matching group and winning rule. A crawler configured to ignore rules cannot demonstrate permission. If the file itself failed, check engine-specific handling, caching and dates before deciding.

- [Googlebot](https://developers.google.com/crawling/docs/robots-txt/robots-txt-spec) uses the most specific matching agent, combining groups for that agent. Apply the most specific path rule, favoring access on a tie. Match scheme, host and port. For an AdsBot or Storebot-Google request, check the product exceptions in the robots workflow before drawing conclusions about the wildcard group.
- [Yandex groups](https://yandex.ru/support/webmaster/ru/robot-workings/user-agent) can override `*` with `Yandex`, and both with directives for a specific robot. Check [path precedence](https://yandex.ru/support/webmaster/ru/robot-workings/allow-disallow) by matching prefix length. Equal lengths favor `Allow`.

When a request is disallowed, mark response directives unread by that crawler unless separately observed. A saved response from another client is a different observation. [A URL may still appear in Google](https://developers.google.com/search/docs/crawling-indexing/robots/intro). Preserve authentication and private boundaries. For an intentionally public resource that must stay out of search, verify crawlers can see the exclusion rule within the approved access policy. Never expose a private page to diagnose exclusion.

## 2. Response and content

| Evidence | Decision and next check |
|---|---|
| 200 | Inspect the expected main content. Detect login walls, error messages, empty shells and differences by device, location or session. A possible soft 404 needs corroboration. |
| [204](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.3.5) or [205](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.3.6) | Neither supplies a document for a content audit. Preserve response directives and verify whether the endpoint was meant to serve a page. An empty 200 on an intended landing page warrants a separate check. |
| [206](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.3.7) | Check the requested and returned ranges. Preserve observed fields. Get the complete representation before reporting a missing element. |
| 301, 302, 303, 307 or 308 | Record every hop, status, destination, loop and failure. Test the final page independently. Distinguish temporary routing from intended replacement before suggesting changes. |
| [304](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.4.5) | Check the conditional request, validators and matching stored representation. Retest a normal GET before assessing the current page. |
| 401 or 403 | Confirm the intended audience and whether this client is representative. Check access configuration and verified request logs. |
| 404 or 410 | Check whether removal was deliberate. Restore required content, retain an intentional retirement or route to a verified equivalent when appropriate. |
| 429, 5xx, timeout or DNS error | Establish frequency, affected paths and last success. Check load, throttling or availability before retrying. A transient failure cannot date an index removal. |

[Google HTTP handling](https://developers.google.com/crawling/docs/troubleshooting/http-status-codes) treats 429 as overload even when the export groups it with client errors. Keep platform-specific effects separate from the observed response.

## 3. Directives on the actual response

Inspect each `X-Robots-Tag` header and each applicable meta tag in the initial response. Keep general and named directives with their scope. Check `none` as well as `noindex`. A `nofollow` alone concerns following links. For a PDF or other non-HTML file inspect the HTTP headers. On a rendered site compare initial markup with the rendered DOM and any available robot snapshot.

- [Google robots rules](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag) include general and applicable Google-specific restrictions. The stricter conflicting rule applies. A [noindex](https://developers.google.com/search/docs/crawling-indexing/block-indexing) must be visible to Googlebot. [Google may skip rendering](https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics) when the initial response contains it. For an intended public page fix the original producer even when JavaScript later removes the tag.
- [Yandex directives](https://yandex.ru/support/webmaster/ru/controlling-robot/metatags) include general and Yandex-specific rules. Explicit permitting directives take priority over conflicting prohibitions. Silence does not cancel `noindex`. Do not apply Google's conflict rule to Yandex.

When both sources impose a restriction, identify both producers. Check representative pages and exceptions before editing a shared template or proxy. When only a single crawler flag survives, request original tags and headers for an engine-specific conclusion.

## 4. Search outcome

A successfully fetched, allowed page with no observed exclusion is a **candidate**. If the report says discovered but not crawled, prioritize discovery and actual requests. If crawled but not indexed, compare the last fetched content, main content availability, duplicate alternatives and dates. If another URL was selected, inspect that pair. Without supporting evidence, keep possible causes as hypotheses.

Example. The campaign landing page and the order confirmation both return 200 and `noindex`. Only the campaign is intended for search. Remove its unintended directive at the identified layer, preserve the confirmation rule and retest both. Their current index states remain unknown until verified.
