---
name: seo-report
description: Use when the user wants an SEO report for a client, a manager or themselves, for one site or for all their sites. Typical requests: "monthly SEO report for example.com", "client report for October", "weekly SEO summary", "how did our sites do last month", "prepare a report I can send", "portfolio report for all clients". Uses MySEOChecker data (Search Console, rank tracker, AI search mentions, backlinks, uptime, sitemap, Core Web Vitals) and saves the report so it can be downloaded or shared.
license: MIT
---

# SEO report

Before you start, read `references/principles.md` and follow it.

## Steps

1. Work out the site and the period. Default period: the last full calendar month. For "weekly", the last 7 days with data.
2. One site:
   - Call `build_seo_report` with `site`, `from`, `to`. It returns every section in one call; sections the site has not set up come back as `connected: false`.
   - Write the report (format below).
   - Offer to save it with `save_seo_report`, and save after a yes. Pass the same `host`, `period_from`, `period_to` and the full markdown. Give the user the link it returns: from there they can download DOCX or PDF and share a public link.
3. Several sites ("all clients", "portfolio"):
   - List the sites with `list_sc_properties`.
   - If there are more than 5 sites, ask the user to confirm before running the report for each of them, and offer to limit it to the ones they name.
   - Call `build_seo_report` per site. Build one portfolio table first, then a short section per site. Sites with clicks down more than 20% go to the top.
   - Offer to save one report per site.

## Reading the numbers

- Compare with the previous period and with the same period last year. A month that looks bad against last month can be normal for the season.
- Google updates during the period explain moves across many pages; mention them when the dates line up.
- Rank tracker average position improves when weak keywords drop out. Read it with the distribution (top 3, top 10, not ranked).
- AI search mention rate depends on how many prompts are tracked. Report the change, not only the level.

## Report structure

1. Title: site, period.
2. Summary, 3 to 5 lines: the main result, the main reason, what needs the client's attention.
3. KPI table: clicks, impressions, CTR, average position; this period, previous period, same period last year, change.
4. What went up and what went down: top pages and queries both ways.
5. Rankings: distribution at start and end, biggest movers. AI Overview presence if tracked.
6. AI search visibility, backlinks, uptime, sitemap problems, Core Web Vitals: one short block each, only for sections that are connected.
7. Next month: 3 to 5 actions, each with a page or query.
8. Data notes: sections that are not connected, one line each.

Plain wording, no jargon the client would not know. If the user asks for a slide deck or a PDF, build it from the same content with the tools you have.
