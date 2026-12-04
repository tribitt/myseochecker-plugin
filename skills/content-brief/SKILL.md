---
name: content-brief
description: Use when the user wants a copywriter brief (ТЗ), a content task or a rewrite plan for a query or a page, built on their Search Console data. Typical requests: "write a brief for the copywriter on this query", "ТЗ копирайтеру на этот запрос", "how should we rewrite this page to get onto page one", "brief to fix cannibalization for this keyword", "content task for the low-CTR queries". Uses MySEOChecker Search Console reports and the same playbooks as the Brief button in the dashboard; the live title, description and headings of the ranking page are fetched for it.
license: MIT
---

# Copywriter brief from Search Console

Before you start, read `references/principles.md` and follow it.

## Steps

1. Find the site with `list_sc_properties`.
2. Find the query in a report, unless the user already gave one from a report:
   - close to page one: `sc_striking_distance`;
   - low CTR for its position: `sc_opportunities`;
   - impressions but no page that answers it: `sc_content_gap`;
   - several pages of the site compete for it: `sc_cannibalization`.
   If the user names a page and not a query, call `page_search_queries` for it and pick the query with the most to gain, then look it up in the matching report.
3. Call `get_brief_context` with the `property_id`, the `report` (striking, opportunities, content-gap or cannibalization), the `query` exactly as the report row has it, and the same `days`, `country` and `device` the report was read with.
4. Write the brief yourself. Follow `instructions` from the result and use `case` as the facts. The playbook in `instructions` is in Russian; write the brief in the user's language.
5. If the user wants briefs for several queries, do one call and one brief per query, and say which queries you skipped.
6. Offer to add the brief as a task with `save_seo_plan`; save only after a yes.

If `get_brief_context` is not available in this connection, build the same material from `page_search_queries` and `inspect_page`, and say that the brief is based on those.

## Rules for the brief

- Keep the page's head keyword. If `case` says the query is secondary for the page, the changes are additive: a new section, an FAQ, internal links. The title keeps the head term first.
- Start from the page as it is now: quote the current title and description from the result and give rewritten ones.
- Give options with the conditions for each, then 3 to 5 concrete actions for the copywriter. Do not pick a single option for them.
- Leave queries and URLs as they are; do not translate them.
- If the page could not be fetched (`fetched` false), say so and do not guess its current title.

## Answer format

The brief in Markdown, ready to hand to a copywriter:

1. The case in two or three sentences: query, page, position, impressions, clicks, what is wrong.
2. Options that fit this case, each with when to use it.
3. Actions for the copywriter, with the proposed title and description.
4. What to check afterwards: the query's position and CTR in Search Console in 2 to 4 weeks.
