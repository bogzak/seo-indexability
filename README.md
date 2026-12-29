# SEO Indexability

**Why does a public guide still have `noindex` after launch?** This Agent Skill checks crawl access, responses and indexing rules for Google and Yandex. It identifies where a restriction comes from and gives the team a test for the fix.

[Instructions](SKILL.md) · [Examples](examples/english.md) · [Browse all SEO skills for Google and Yandex](https://github.com/bogzak/seo-skills)

## A fitting guide and its print view

> We want the fitting guide in Google. People should still be able to print it, but the print view should stay out of search. The editor removed `noindex` from the HTML. Can we close the ticket?

In this example, the `robots.txt` rules at `https://shop.example` allowed Googlebot to crawl both pages on 27 December 2026. Signed-out requests returned the full guide without a redirect. The proxy adds `X-Robots-Tag: noindex` to every path under `/guides/`.

| Path | HTTP | Robots meta in initial and rendered HTML | Response header |
|---|---|---|---|
| `/guides/fit` | 200 | Absent | `X-Robots-Tag: noindex` |
| `/guides/print/fit` | 200 | Absent | `X-Robots-Tag: noindex` |

**Keep the ticket open.** One of the two pages has an unintended restriction. The platform team should exempt the public guide at `/guides/fit` from the proxy rule. Keep the header on the print view. Leave other routes unchanged until their intended use is known.

**Acceptance test.** Fetch both URLs again without signing in. Check all response headers and both versions of the HTML. Both pages must still return 200 with the guide, and only the print view should carry `noindex`. Follow the print button to verify the destination. Search status remains unknown until you check each URL's indexed report in Search Console after a new crawl.

## Try it in a chat or from a folder

- **Chat.** Attach the single Markdown edition, `seo-indexability.md`, or paste the instructions and relevant references. Copy the question and observations above, stopping at the table. Ask for the affected URL, the rule to change and a test that protects the print view.
- **Folder.** Open the complete `seo-indexability` folder in a file-aware agent. Ask it to read `SKILL.md` and solve the first case in `examples/english.md` using only the supplied observations. Compare its answer with the worked result.

For your own case, give the exact URLs, their intended audience, the robot and the observation dates. Include any available headers, original HTML, crawl rows or dated search reports. A target list alone is enough to plan checks. You can work without a live site or crawler.

## Install

Review the [skill instructions](SKILL.md). From your project directory, run the [skills CLI](https://github.com/vercel-labs/skills) for the agents you use.

```sh
npx skills add bogzak/seo-indexability --project --agent codex --agent claude-code
npx skills list --project
```

Open a new session. Use `$seo-indexability` in Codex or `/seo-indexability` in Claude Code.

For a specific version, open the [releases](https://github.com/bogzak/seo-indexability/releases), download `seo-indexability.zip` and verify it against `SHA256SUMS`. Extract the ZIP into an empty folder. Place the entire `seo-indexability` folder in `.agents/skills/` for Codex or `.claude/skills/` for Claude Code.

For a manual update, save your edits outside the skills directory. Move the previous skill folder out of that directory before installing the new one. Extracting over an old copy can leave retired files in place.

If you extracted the folder next to your project, you can also install it from there.

```sh
npx skills add ../seo-indexability --project --agent codex --agent claude-code
```

## Included references

- Check [access and indexing rules](references/indexability.md) for robot groups, HTTP responses, meta tags and headers.
- Check [robots.txt access](references/robots.md) per origin and crawler. Check special crawler exceptions, file failures, matching prohibitions and crawl overrides.
- Check [XML sitemaps and freshness](references/sitemap.md) for file placement, missing pages, reliable dates and delivery of a new version to search crawlers.
- Use the [field workflows](references/indexability-cases.md) for launch checks, incomplete exports and release comparisons.
- Apply the [evidence and acceptance criteria](references/evidence.md) to separate site observations from search reports.
- Run the [optional OpenLinx queries](references/openlinx.md) to check coverage in a saved schema 1 crawl.

[Change history](CHANGELOG.md) · [License](LICENSE)
