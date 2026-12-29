# Which robot could request this URL?

Use one row per origin, target URL, crawler token and observation time. For a count alone return observed rows and scope. For a diagnosis record the robots file actually served, the matching group and directive, evidence of a page request and any separate engine report. Keep private routes and credentials out of examples.

## Read the evidence in order

1. Match scheme, host and effective port to the origin requesting `/robots.txt`. Repeat for every target origin across a redirect. Keep query order, escaping, case and trailing slash. Drop the fragment only for the HTTP request. Record the status, redirect hops, retrieval time, available cached version and response body. A browser copy fetched today may differ from the one used during a crawl.
2. Identify the actual robot. An HTTP User-Agent string, a parsing token and a verified search crawler visit are three different facts. An unverified log entry claiming a popular bot is insufficient.
3. Pick the applicable group before comparing paths. Record every applicable rule, the winner and a boundary URL. Test wildcard and end-marker behavior on a path with and without parameters. Check missing or truncated lines and an accidentally served HTML error page. Leave complex or incomplete matches open for the engine's tool.
4. Distinguish the permission to request a URL, the response actually obtained, visible directives and reported inclusion. A disallowed request cannot prove that the robot saw a new noindex. Protect private content with access controls. Verify changes in a fresh permitted response, then check a dated recrawl and the engine's report separately.

## Google

For organic page access, check the rules for `Googlebot` separately. [Verify the request class](https://developers.google.com/crawling/docs/crawlers-fetchers/verify-google-requests) using the owner's records and the published ranges for that class or a forward-confirmed reverse lookup. Use the actual HTTP identity and product as well. A range shared by several crawlers cannot distinguish them. Keep addresses private.

[Special crawlers](https://developers.google.com/crawling/docs/crawlers-fetchers/google-special-case-crawlers?hl=en) have their own rules. `AdsBot-Google` and `AdsBot-Google-Mobile` ignore the wildcard group. Check the named token for each. `Storebot-Google` may disregard rules, including `*`, on merchant sites covered by Merchant Center agreements. Check the applicable terms before explaining a request. `Google-Safety` ignores robots.txt. A 200 for any of these leaves Googlebot access and indexing unconfirmed. [Google-Extended](https://developers.google.com/crawling/docs/google-extended) is a control token with no separate HTTP identity.

For standard Googlebot behavior check the [current Google specification](https://developers.google.com/crawling/docs/robots-txt/robots-txt-spec) before applying time windows. Use the most specific matching agent and combine groups for that agent. Do not mix in the wildcard group. When creating a named group, preserve every restriction still needed for that crawler, including those it previously received from `*`. Check a path that must remain blocked. More specific matching paths win and ties favor access. Rules apply independently on a different protocol, port or host.

[Google's robots.txt specification](https://developers.google.com/crawling/docs/robots-txt/robots-txt-spec) limits processing to 500 KiB (512,000 bytes). Check the delivered file after decompression, including comments and encoding. Locate the last complete rule before the limit. Test the affected paths when a line crosses it. A saved parser excerpt or the compressed transfer size alone cannot establish what Google read.

| Response for the robots file | Interpretation for Google |
|---|---|
| 2xx | Check the actual rules and parsing limits. A successful response may contain the wrong content. |
| HTTP redirect | Follow the recorded chain. Google documents at least five hops before treating an unresolved chain as a missing file. A script or meta refresh in the file cannot substitute for an HTTP redirect. |
| 4xx except 429 | Google assumes no robots restrictions, including for 401 and 403 on this file. A protected page can still deny access separately. |
| 429 or 5xx | Record first failure, recovery, last good copy and general site availability. Google describes a pause during the first 12 hours with retries, then use of a last good copy for up to 30 days. Without one crawling stops during that stage. After a prolonged failure an otherwise available site can be treated as having no file. General availability problems may keep crawling stopped. These intervals do not predict a page visit. |
| DNS or network failure | Google generally pauses crawling until recovery and generally does not reuse cached rules for this failure. Identify the failing request before applying a server-error scenario. |

Normal caching can last about a day and can vary with headers and failures. Recheck retrieval before judging a deployed change. [A disallowed URL can still appear in Google](https://developers.google.com/search/docs/crawling-indexing/robots/intro).

If Search Console reports a blocked source whose own path is allowed, [check each redirect hop](https://developers.google.com/search/docs/crawling-indexing/troubleshoot-crawling-errors). A block at a destination, including a login or a different host, can be reported against the starting URL. Retest the exact route with the relevant session state.

## Yandex

Check [file requirements](https://yandex.ru/support/webmaster/ru/controlling-robot/robots-txt), including location, size, encoding and a 200 response at the file or its redirect destination. Yandex documents redirects even to another host. Inspect which rules the destination actually serves. Verify failures through the [robots analyzer](https://yandex.ru/support/webmaster/ru/indexing-options/robots-txt-analyzer) and dated request data. The Google fallback times above apply only to Google.

Choose the [specific robot group](https://yandex.ru/support/webmaster/ru/robot-workings/user-agent) before `Yandex`, then `*` when no more specific group applies. For [Allow and Disallow](https://yandex.ru/support/webmaster/ru/robot-workings/allow-disallow), compare matching prefix lengths. A tie favors Allow. Check the [homepage exception](https://yandex.ru/support/webmaster/ru/adding-site/indexing-prohibition) when the main URL has external links.

Check two limits separately. The [file requirements](https://yandex.ru/support/webmaster/ru/controlling-robot/robots-txt) give a size of at most 500 KB. The [Yandex parsing error reference](https://yandex.ru/support/webmaster/ru/error-dictionary/robots-txt) also flags more than 2,048 rules. A small file can trigger this diagnostic. Use the analyzer on the exact file. Record which URLs it tested. The message alone cannot establish whether a particular rule was applied or a page was indexed.

Before shortening a long list, compare the proposed policy with the intended permissions for each affected group. Check protected paths, public siblings, the section root and a future URL. A broad prefix can block public pages. Keep an exception only if it represents the intended policy. Confirm the new file and boundary URLs in the analyzer and after a fresh retrieval.

## An existing OpenLinx crawl

For schema 1, use one saved crawl and confirm row coverage. This reads selected settings only. Under an override a blocked URL can have a recorded response. NULL policy values can mean no evaluation or unavailable rules. `robots_unreachable` differs from an explicit block. Check an origin's stored rules privately when needed. A rule count never establishes an engine's decision.

Compare origins before concluding that there were no 429 or 503 responses. A failure on the robots request can leave two known URLs skipped with zero attempts and another URL undiscovered because its only source was skipped. In that case the target status column is empty. Reconcile against a separate inventory. A short stored robots text with HTTP 200 can omit a line cut by the parser, including a line cut inside a comment. Check the original response before changing a rule.

```sql
SELECT o.origin, o.robots_state, o.robots_status_code, o.robots_fetch_error, o.robots_fetched_at,
       json_extract(c.config, '$.crawl.robots_user_agent') AS token,
       json_extract(c.config, '$.crawl.ignore_robots') AS ignore_robots,
       u.url, u.blocked_by_robots_txt, u.fetch_state, u.skip_reason, u.fetch_error, u.status_code,
       u.attempt_count, u.fetched_at
FROM urls u JOIN origins o ON o.id=u.origin_id CROSS JOIN crawl c
WHERE u.is_internal=1
ORDER BY o.origin, u.url
```

**After a resume.** OpenLinx 0.1.0rc1 can fetch a new robots file while retaining earlier responses and skips. The origin row describes the latest retrieval. A stored 200 can hide earlier redirects or failed attempts. Use logs to reconstruct intermediate hops and retries. Compare each recorded request time with `robots_fetched_at` and the run history, if available. A request that started earlier cannot establish access under the later file. A skip with zero attempts and no request time cannot be dated from that row. Look for an earlier snapshot or request log. With permission, run a fresh control under the intended policy. Include pages discoverable only through a skipped URL.

**Control case.** A wildcard group blocks `/closed` but allows `/closed/open`. A separate group for the selected token blocks only `/other`. Test all three paths before and after the change. Under the specific group, neither closed path is blocked by these rules. With the wildcard, only the longer exception passes under `/closed`. A different origin, an unknown file version or a missing log requires a separate row.
