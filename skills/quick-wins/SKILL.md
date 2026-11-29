---
name: quick-wins
description: Use when the user wants fast SEO gains from data they already have, or asks what to work on next for a site. Typical requests: "find quick wins for example.com", "which pages are close to page one", "where are we losing clicks to low CTR", "what content should we refresh", "which pages should we delete or merge", "low hanging fruit in Search Console". Uses MySEOChecker Search Console reports: striking distance, CTR opportunities, content gaps, cannibalization, refresh and pruning candidates.
license: MIT
---

# Quick wins from Search Console

Before you start, read `references/principles.md` and follow it.

## Steps

1. Find the site with `list_sc_properties`.
2. Run the free reports for the property. The `sc_*` reports take `days` (default 30; use 90 for small sites with few impressions):
   - `sc_striking_distance`: queries at positions about 4 to 15 that already get impressions, with the clicks each could gain.
   - `sc_opportunities`: queries whose CTR is below what the site's own CTR curve expects at that position, with missed clicks.
   - `sc_cannibalization`: queries where several pages of the site compete.
   - `find_refresh_candidates`: pages that lost clicks while keeping impressions, and pages that slipped from the top 10 to 11 to 20. It takes `window_days` (28 to 90, default 56), not `days`.
3. If the user asked about new content, also run `sc_content_gap`. If they asked about cleanup, also run `find_pruning_candidates`.
4. Pick the 5 to 10 best actions. One page usually appears in several reports; merge those rows into one action.
5. For the top 3 pages, call `page_search_queries` to see every query the page ranks for and its expected CTR. Use `inspect_page` when the action is a title, description or content rewrite, so the advice fits the page as it is now.
6. Write the answer. Offer `save_seo_plan` with the actions as tasks; save only after a yes.

## Ranking the actions

Order by expected clicks gained per hour of work:

1. Title and description rewrites on pages with high impressions and CTR well below expected (from `sc_opportunities` and `page_search_queries`). Cheap, fast to measure.
2. Striking distance queries at positions 4 to 10 on a page that already targets them: add a section, improve internal links to the page, tighten the heading.
3. Cannibalization with real impressions: pick one page per query, then merge, redirect or differentiate the others.
4. Refresh candidates that slipped out of the top 10.
5. Content gaps: new pages. Slower; put them last unless the user asked for them.
6. Pruning decisions (merge, remove, rewrite or noindex) come straight from `find_pruning_candidates` rules; quote its reason, do not invent your own.

## Reading the numbers

- Potential clicks in these reports are estimates from the site's own CTR curve, not promises. Say "up to".
- A query with many impressions at position 8 to 15 on a page that does not mention it is a content gap, not a striking distance win.
- Positions are averages across countries and devices. If the site is local, filter the `sc_*` reports with `country`, as the 3-letter code Search Console uses (usa, gbr, deu).

## Answer format

1. One sentence: the size of the opportunity (sum of potential clicks for the actions you picked, as "up to").
2. A table: action, page, main query, current position and CTR, why, effort (low, medium, high).
3. The top 3 actions spelled out, each with the exact change (for a title: the current title and a proposed one).
4. Data notes, if any.
