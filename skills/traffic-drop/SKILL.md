---
name: traffic-drop
description: Use when the user asks why a site lost Google traffic, clicks or impressions, or wants to understand a change in organic traffic. Typical requests: "why did traffic drop on example.com", "clicks fell last week", "did the Google update hit us", "what happened to organic traffic", "traffic is down, what should we fix first". Uses MySEOChecker Search Console history, Google update dates, site notes, uptime, sitemap, Core Web Vitals and MySEOChecker analytics data.
license: MIT
---

# Traffic drop diagnosis

Before you start, read `references/principles.md` and follow it.

## Steps

1. Find the site with `list_sc_properties`. Note the last day with data.
2. Pick the periods. If the user named dates, use them. Otherwise leave the defaults (28 days ending at the latest data against the 28 days before). If the user says the drop started on a date, make the current period start there and compare with the same length before it.
3. Call `diagnose_traffic_drop` with the `property_id` and the periods. It returns the period comparison, uptime incidents, Sitemap Health URLs that broke, rank tracker average position, the weekly Core Web Vitals trend, all visitors against Google visitors from MySEOChecker analytics (its site_analytics block) and Google updates that overlap the periods.
4. Call `list_annotations` for the same site and dates. These are the team's own notes about changes (migration, new template, titles rewritten). Treat them as dates next to the data, not as proof.
5. The diagnosis already lists the top losing pages and queries. If you need longer lists, call `compare_sc_periods` once with a higher `limit`: it returns pages and queries together.
6. For the 3 to 5 pages that lost the most clicks:
   - `page_search_queries` for that page: did it lose position on its main queries, or keep position and lose CTR?
   - `sc_cannibalization` once for the property, then check whether these pages appear as competing pages.
   - On a multilingual site where language versions lost traffic, `check_hreflang` on the home page and one losing language page before you say anything about hreflang.
   - `cwv_history` for the page with `scope` set to url (it falls back to the origin when the page has too little traffic) if the diagnosis shows a Core Web Vitals change.
7. Write the answer (format below).
8. Offer two follow-ups and run them only after a yes:
   - `save_seo_plan` with the fixes as tasks (or add them to the existing plan from `get_seo_plan`).
   - `add_annotation` if the user tells you about a change on the site that is not noted yet.

## Reading the numbers

- Clicks and impressions down, position stable: demand fell (seasonality, fewer searches) or a SERP feature took the clicks. Check whether the same queries lost impressions.
- Impressions down, position worse on the main queries: a ranking loss. Look at the Google update overlap and at what changed on those pages.
- Impressions stable, CTR down, position stable: the snippet lost appeal or an AI Overview or other feature appeared. Title and description are the first fix.
- Impressions down while average position improves: the site stopped showing for weak long-tail queries. Often not a real loss; say so.
- A drop that starts inside a Google update rollout window and hits many pages at once points to the update. A drop on a few pages points to those pages.
- Several pages competing for the same query (cannibalization) while the leading page changes: consolidate or differentiate, do not rewrite both.
- The site_analytics block connected: if all visitors fell about as much as Google visitors, look beyond search first (tracking, an outage, demand). If only Google visitors fell, it is search.
- Uptime incidents or pages that turned broken in Sitemap Health during the window come first: they are the easiest to prove and to fix.
- A note in the annotations on the start date of the drop is a strong lead. Still say it is a coincidence in time until the data shows the affected pages are the changed ones.

## Answer format

1. One or two sentences: how much was lost (clicks, percent, period) and the most likely cause.
2. Causes ranked by evidence. For each: the evidence (numbers, dates, pages) and how confident you are.
3. A table of the top losing pages: page, clicks before and after, main query, position before and after.
4. First three fixes, each naming a page, query or setting.
5. Data notes, if any tool was missing.
