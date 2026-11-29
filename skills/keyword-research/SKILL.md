---
name: keyword-research
description: Use when the user wants keyword ideas, search volumes, or the keywords competitors rank for and the site does not. Typical requests: "keyword ideas for running shoes", "what should we write about", "search volume for these topics", "keyword gap with competitor.com", "which keywords are competitors getting that we miss", "content ideas from competitors". Uses MySEOChecker keyword research (DataForSEO, counted against the monthly limit), saved searches and keyword gap reports (a fresh gap needs a confirmation link).
license: MIT
---

# Keyword research and competitor gap

Before you start, read `references/principles.md` and follow it.

## Steps

1. Look at what is already there. `get_keyword_research_history` lists saved searches; reuse one if the seed matches, with its `query_id`. It costs nothing.
2. New ideas: call `keyword_ideas` with the seed, `location_code` and `language_code` (defaults USA and English: say so). Results are cached for 7 days. A fresh lookup counts against the team's monthly keyword research limit, so do not run many seeds without asking. Up to 3 seeds per request is a sensible default.
3. Competitor gap:
   - `get_competitors` for the registered competitors. A competitor that is not registered can be added with `add_competitor` after a yes.
   - `get_keyword_gap` with the `competitorId` returns the cached report. If there is none or it is old, tell the user a fresh gap is one paid request that counts toward the monthly gap allowance. Call `request_keyword_gap` only after they agree, give them the `confirm_url`, and say nothing has run yet. Check with `get_confirmation_status`; read the result once it says DONE.
4. Check what the site already ranks for before calling something a gap: if the site has Search Console, `sc_content_gap` and `sc_striking_distance` (from `list_sc_properties`) show queries where it already has impressions.
5. Group and write the answer.

## Grouping

- Cluster keywords by intent: informational (how, what, why), commercial (best, vs, review), transactional (buy, price, near me), navigational (brand names).
- One cluster maps to one page. Name the page: an existing URL to expand, or a new page to create.
- Within a cluster, sort by volume. Note competition level from the data, do not invent difficulty scores.
- Drop clusters that do not fit the business, and say why in one line.

## Answer format

1. One sentence: what was found (number of keywords and clusters, total monthly volume of the picked clusters).
2. A table per cluster: keyword, volume, CPC, competition, intent.
3. Mapping: cluster, existing page or new page, why.
4. Gaps against competitors: the top keywords they rank for that the site lacks, and which page should target them.
5. Data notes (cached data age, limits reached, Search Console not connected).
