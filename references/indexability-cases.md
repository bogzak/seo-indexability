# Applying the access check

## Before launch

Build a test matrix for each page type and exception. Include visitor access, required engines, intended role, initial HTTP and markup, rendered content, sitemap policy, negative control and owner. Keep proposed behavior distinct from observations. A crawler is optional.

| Example goal | Acceptance test |
|---|---|
| Public product with inventory | A signed-out request returns the product, expected status and no applicable exclusion. Verify that a real item is still discoverable after filtering. |
| Public email preferences information page excluded by design | Eligible crawlers can read the planned exclusion. Verify an adjacent public page is unaffected. Personal management links and tokens stay protected. |
| Private account or staging environment | Verify access controls as agreed. Test the production rollout for accidentally inherited exclusions. |
| Discontinued item | Get the rule for an archive, true replacement or retirement. A stock flag alone does not choose among them. |

Example request — “How can we check whether a staging restriction carried over to production?” Test the exact production origin, response headers, initial HTML and shared template on one intended search page per relevant route plus a deliberate exclusion. Preserve staging restrictions.

## Lists and outside exports

Map equivalent fields in place. Record the target URL, expected role, original and final responses, fetch state and reason, parse status, agent, header and markup directives, timestamps and any separate engine report. Avoid importing a crawler's generic “non-indexable” as a specific reason. Preserve distinct observations across dates.

For a pure URL list, group by apparent template, propose representative controls and identify needed evidence. For an inventory plus export, join by exact URL first. Investigate variants explicitly. Count distinct targets, matched, missing and out-of-scope targets. Count repeated attempts separately. With an export alone, restrict conclusions to its observed coverage.

## Did a response carry an exclusion header?

For OpenLinx 0.1.0rc1, schema 1, use the [read-only workflow](openlinx.md). If the crawl includes `response_headers`, inspect every saved `X-Robots-Tag` field even when the Page is missing. This query omits unrelated header values.

```sql
SELECT u.url, u.status_code, p.url_id IS NOT NULL AS has_page,
       CASE WHEN u.status_code IS NULL THEN 'no_response'
            WHEN json_type(r.headers) IS NOT 'array' THEN 'headers_unavailable'
            WHEN h.key IS NULL THEN 'no_matching_field'
            ELSE 'observed' END AS field_state,
       h.key + 1 AS field_number, json_extract(h.value, '$[1]') AS x_robots_tag
FROM urls u
LEFT JOIN pages p ON p.url_id = u.id
LEFT JOIN response_headers r ON r.url_id = u.id
LEFT JOIN json_each(r.headers) h ON lower(json_extract(h.value, '$[0]')) = 'x-robots-tag'
WHERE u.is_internal = 1
ORDER BY u.id, h.key
```

Read all batches before grouping by URL. Keep field order, repeats and robot names. A joined string such as `googlebot: noindex, nofollow` can come from one field or from `googlebot: noindex` followed by a separate `nofollow`. The latter is a general instruction in the rc1 parser. Do not recover field boundaries by splitting on commas. Count distinct target URLs separately. `no_matching_field` covers a saved array with no matching name, including `[]`. A missing row on a recorded response leaves the fields unavailable. If headers are unavailable or the export is incomplete, check the original response. A missing Page cannot rule out a header restriction.

## Freshness and release comparisons

- Put publication or substantial update, first discovery evidence, last verified search bot request, server response, index report and current test on one timeline per URL. Record timezone or mark it unknown. A sitemap submission date cannot substitute for discovery. A user-agent string alone does not verify a bot.
- Compare equivalent windows and cohorts by template and release. Separate changed targets, new targets, missing observations, expected exclusions and regressions. An absent request in partial logs is inconclusive. With a single old snapshot, give the observed state and a retest plan.
- For a change in a crawler's `noindex` findings, pair exact URLs under the same rule, robot and scope. Count additions and removals only where both runs could test that rule. A skipped URL, a partial body or a missing Page can leave the comparison open. A 204 or 205 has no content and a 206 can contain only part of it. A change of media type can remove a Page and its findings even when a header exclusion persists. A parsed redirect body says nothing about the destination's directives. Check each response and retain any observed restrictions.
- Example. A manual changes from HTML to plain text. The crawler drops the Page row and the issue, but both responses carry `X-Robots-Tag: noindex`. The header persists. Report the format change and the gap in the Page comparison. Verify the intended header on a fresh response.
- For a site-side pass and a stale search report, state both. Example — “The release removed the header on 12 May. The latest indexed record reflects a crawl on 9 May. The configuration passed. Search verification is pending.”
