---
name: technical-audit
description: Use when the user wants a technical SEO audit or health check of a site, or asks about broken links, redirects, orphan pages, sitemap errors, structured data, page speed or whether AI bots can read the site. Typical requests: "audit example.com", "technical SEO check", "find broken links", "which pages have no internal links", "is our schema valid", "why is the site slow", "is the sitemap ok". Uses the MySEOChecker crawl, Sitemap Health, Schema Checker, PageSpeed and AI access checks.
license: MIT
---

# Technical SEO audit

Before you start, read `references/principles.md` and follow it.

## Steps

1. Call `audit_site_technical` with the site. It reads the latest internal-link crawl and returns issues with severity, page count, the action to take and example pages, ordered by Search Console impressions.
2. No crawl yet, or the crawl is old? Tell the user what a crawl does (the whole site, up to 20,000 pages, minutes to a few hours, some load on their server). Call `request_site_crawl` only after they agree. It returns a `confirm_url`: give it to them and say nothing has started. Check later with `get_confirmation_status`: DONE means the crawl is queued, not finished. It starts within about 15 minutes and can take hours; `audit_site_technical` says when a crawl is still running. Meanwhile run the steps below that do not need a crawl.
3. Call `find_orphan_pages`: orphan, weakly linked and deep pages, indexable pages missing from the sitemap, broken internal link targets. For the 3 orphan or weak pages with the most impressions, call `suggest_internal_links` to get source pages and anchors.
4. Call `get_sitemap_health` without a site id to find the site, then with its `site_id` for broken, removed and warning URLs.
5. Structured data: `check_schema` on the home page and 2 to 4 key templates (a product, an article, a category). At most 10 URLs per call.
6. Speed: `check_core_web_vitals` on the home page and the template with the most traffic (mobile first). It takes 10 to 30 seconds per URL; do not run it on more than 3 URLs unless asked.
7. AI access: `check_ai_access` for the site (robots.txt rules for AI bots, llms.txt, whether the page text is there without JavaScript, firewall blocks).
8. Use `inspect_page` for one example page of the most serious issue, to quote what is actually on the page.
9. If the user asks for more pages of one issue, call `audit_site_technical` again with that `issue` code.

## Prioritise

Fix order, regardless of how many pages each issue has:

1. Server errors and broken internal links on pages with impressions.
2. noindex pages in the sitemap, canonicals pointing elsewhere, robots or firewall rules blocking search or AI search bots.
3. Redirect chains and links pointing to redirects.
4. Orphan pages with impressions (link them using the suggestions).
5. Titles, descriptions and H1 problems on pages with impressions.
6. Core Web Vitals in the poor range for real users (field data counts; the lab score is a hint).
7. The rest: images without alt, thin pages, messy URLs.

Search Console impressions decide ties: an issue on 5 pages that get traffic beats one on 500 pages nobody sees.

## Answer format

1. Two sentences: overall state and the single most urgent fix.
2. A table grouped by priority: issue, pages affected, example URL, fix.
3. Internal link suggestions for the top orphan pages: target page, source page, anchor.
4. Speed and AI access: one short block each.
5. Data notes (no crawl, no Sitemap Health, no Search Console).
