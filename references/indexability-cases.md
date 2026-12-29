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

## Freshness and release comparisons

- Put publication or substantial update, first discovery evidence, last verified search bot request, server response, index report and current test on one timeline per URL. Record timezone or mark it unknown. A sitemap submission date cannot substitute for discovery. A user-agent string alone does not verify a bot.
- Compare equivalent windows and cohorts by template and release. Separate changed targets, new targets, missing observations, expected exclusions and regressions. An absent request in partial logs is inconclusive. With a single old snapshot, give the observed state and a retest plan.
- For a site-side pass and a stale search report, state both. Example — “The release removed the header on 12 May. The latest indexed record reflects a crawl on 9 May. The configuration passed. Search verification is pending.”
