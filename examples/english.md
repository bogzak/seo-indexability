# Indexability cases

The sites, observations and reports are fictional. All dates are in December 2026, UTC.

## Did Yandex exclude a product?

> We want `/a%2Fb` and `/a/b` in search. Only the first appears in the latest list of participating URLs. Should we add its tracking variant to the sitemap?

The complete XML contains both paths once under `https://shop.example`. The current Yandex archive shows `/a%2Fb` in search and a second row for `/a%2Fb?ref=x` with `fromSitemap=false` and `relCanonical` pointing to `/a%2Fb`. The export has no row for `/a/b`. A changes file records an exclusion for `/a%2Fb` on 20 December and a return on 23 December.

**Both targets are in the XML. One is confirmed in search, none confirmed excluded and one remains unknown.** Preserve the encoded slash. Check the exact `/a/b` URL and report coverage in Webmaster. Keep the extra variant separate. Its declared canonical explains why it can appear in the archive. Leave the sitemap unchanged.

## Can both robots read the archive rule?

> Old concert listings must stay public at their original URLs and out of Google and Yandex. Upcoming shows belong in search. Can we close the archive ticket?

On 27 December, `https://hall.example/robots.txt` returned 200 with these rules.

```text
User-agent: *
Allow: /

User-agent: Googlebot
Disallow: /events/
Allow: /events/live/
```

A signed-out browser received 200 and the full listing at both paths. Every page under `/events/archive/` is a public past event. The initial HTML for `/events/archive/jazz` contains `<meta name="robots" content="noindex">`. The live listing at `/events/live/folk` has no robots meta tag. Neither response has an `X-Robots-Tag` header.

| Robot | Archived show | Live show |
|---|---|---|
| Googlebot | `Disallow: /events/` blocks the request. The browser saw the tag, but this rule prevents Googlebot from reading it | The longer `Allow: /events/live/` wins |
| YandexBot | The `*` group permits the request. The exclusion is readable | The same group permits the request |

**Keep the ticket open.** Have the site administrator add `Allow: /events/archive/` to the Googlebot group. Keep the archive tag. The new rule lets Googlebot fetch the page and see the exclusion.

**Retest.** Evaluate both paths for both robots against the updated file. All four checks should allow crawling. Fetch both pages again and verify that only the archive carries `noindex`. After fresh crawls, check each URL separately in Search Console and Yandex Webmaster. Neither engine's current search status was supplied.

## The browser looks fixed in two builds

> The page inspector shows no restriction on our lamp guide. Search Console still reports `noindex`. Which build passes the Google release check?

The guide at `https://workshop.example/lamps` should appear in search. Its public print view, `/lamps/print`, should stay excluded. In both tests Googlebot was allowed, signed-out requests returned the full pages with HTTP 200, and there were no `X-Robots-Tag` headers. The print view kept `noindex` in its robots meta tag before and after rendering.

| Guide test | Initial robots meta | Rendered robots meta |
|---|---|---|
| 25 December | `noindex` | Absent after JavaScript ran |
| 27 December | Absent | Absent |

The indexed report in Search Console for `/lamps`, read on 27 December, shows exclusion by `noindex`. Its last crawl was on 23 December.

**Accept the 27 December build for the site check.** The earlier build relies on JavaScript removing the tag. Google may skip rendering when the initial response says `noindex`. The later build passes in both states and preserves the print rule.

**Search verification is pending.** Keep the initial response in the release test. Check the indexed report again once its crawl date falls after the fix. The 23 December crawl predates both builds.

## Did the crawler receive the new price?

> The shop changed a price at 09:00 and put today's date in the sitemap. Can we close the ticket?

At `https://shop.example/lamp` the price changed from 70 to 65. The owner verified crawler addresses and roles. All observations refer to the same visitor variant.

| Time | Observation |
|---|---|
| 08:40 | YandexBot received the price 70 and ETag `"a"` |
| 09:10 | Googlebot fetched the updated sitemap |
| 09:15 | YandexBot requested the page with `If-None-Match: "a"`. The server returned 304 |
| 09:20 | Googlebot received the page with status 200 and price 65 |
| 10:00 | Google's report shows yesterday's crawl. Its saved copy still shows 70 |

**Delivery of the new price is confirmed for Googlebot.** The sitemap supplied an update date. YandexBot received no new page body at 09:15. Whether either search result reflects the change remains open.

Compare origin and cache responses for the same request. With the old validator `"a"` expect 200, price 65 and an updated validator if used. A repeat check against the current version can return 304. Verify delivery to YandexBot and later reports from both engines. Compare the page entry's date with the published price change and the sitemap index date for that file with its own revision.

## Count PDFs with a recorded header

> Which of our four manuals returned `X-Robots-Tag: noindex`? Count unique targets and show the gaps only.

On 27 December a crawler checked `https://manuals.example`. The inventory contains `/a.pdf`, `/b.pdf`, `/c.pdf` and `/d.pdf`. The export records the full headers for every response.

| Requested path | Result | X-Robots-Tag |
|---|---|---|
| `/a.pdf` | 200 | `noindex` |
| `/a.pdf` | 200 | `noindex` |
| `/b.pdf` | 200 | Absent |
| `/c.pdf` | Skipped by crawl limit | Unchecked |
| `/d.pdf?print=1` | 200 | `noindex` |

**Two of four targets have responses. One has the header.** Both matches were for `/a.pdf`. The header was absent on `/b.pdf`. Three targets have exact rows. The crawler skipped `/c.pdf`, and `/d.pdf` has no row. The print URL is one extra address outside the inventory.

## Why does a blocked path return 200?

> The crawl shows `blocked_by_robots_txt=1`, HTTP 200 and `ignore_robots=1` for `/closed`. Later the robots file returned 503. Is the path available to Googlebot?

**Open issue.** The first snapshot records a policy block for the selected token and a successful override. The second records a file failure. Neither gives the rules used by Googlebot at the next request. Check the target origin, token, last good copy, failure interval and verified bot requests. Recheck a permitted exception on the same origin. Keep the actual index status separate.

## Why does Yandex flag a small robots file?

> Our file is only 50,132 bytes. We block issues 1 through 2,049. New issues, news and the archive index must stay public. Can we replace 2,049 Disallow rules with `Disallow: /archive/`?

**Keep the public archive accessible.** The Yandex analyzer flags more than 2,048 rules independently of file size. The proposed prefix also blocks the archive landing page, news and new issues.

| Test path | Intended access | Broad prefix |
|---|---|---|
| `/archive/2049/detail/` | Block | Block |
| `/archive/` and `/archive/?sort=recent` | Allow | Block |
| `/archive/news/` | Allow | Block |
| `/archive/2050/` and the next issue | Allow | Block |

First remove redundant rules. Combine a subtree only when the entire subtree has the same policy. If every numbered rule is needed, keep the proposed change on hold. For a new archive, reserve a separate prefix such as `/archive/history/` for restricted crawling. Moving existing URLs needs its own migration review.

Run the analyzer on the proposed file and test every row, including a future issue. Confirm the file served and the next verified requests. A warning alone does not tell us whether Yandex applied rule 2,049.

## Did the search crawler see the offer?

> The only group in the current robots.txt is `User-agent: *` with `Disallow: /offers/`. Logs confirm a Storebot-Google request for `/offers/blue` with HTTP 200. We want this public offer in ordinary search. Can we close the access ticket?

Keep it open. The wildcard blocks Googlebot under the supplied file. Storebot-Google may operate under a Merchant Center agreement. A permitted response to that robot does not prove which rule was in force at the time or what Googlebot saw. Check the dated file and applicable agreement.

For this one public path, test `Allow: /offers/blue$` in the existing group if the owner intends the exception for all matching robots. Check `/offers/blue`, `/offers/blue?size=s` and `/offers/draft`. Only the exact first path should pass. Preserve access controls and confirm a later Googlebot fetch, the page directives and its indexed status separately.

## Can the latest robots.txt explain a resumed crawl?

> The file now blocks catalog B. OpenLinx still shows a 200 with noindex for B and a robots skip for A. All 42 Rule counts agree with a new crawl. Should we remove the block?

**Check the dates first.** Before the pause the file blocked A. The recorded request to B predates the new robots file. The resumed run fetched that file and the child already queued from B. It kept the earlier skip for A. That row has no request time. The pre-pause snapshot and the request log establish the sequence.

A fresh crawl reached A and its child instead. Of six expected URLs only Home and a control page had a measured noindex result on both sides. A difference in coverage cannot establish a change to either catalog's directive. Verify which pages should be accessible before editing the file.
