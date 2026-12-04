# MySEOChecker plugin

This plugin connects Claude, Codex or Cursor to your [MySEOChecker](https://myseochecker.site) account and adds nine SEO skills on top. The connector gives the assistant your Search Console history, rank trackers, AI search tracking, crawls, Sitemap Health and uptime data. The skills tell it how to use that data for common jobs, so a question like "why did traffic drop" gets the same careful answer every time.

There is no local code in this plugin. It is instructions plus one connector declaration.

## Skills

- `traffic-drop`: why a site lost Google traffic. Period comparison, Google update dates, your own site notes, uptime, sitemap and Core Web Vitals, then the first fixes.
- `quick-wins`: queries close to page one, low CTR against your own CTR curve, cannibalization, pages to refresh or prune.
- `content-brief`: a copywriter brief for one query from those reports, written from the live page and the playbook behind the dashboard's Brief button.
- `seo-report`: a client report for one site or all of them, saved in MySEOChecker so you can download DOCX or PDF or share a link.
- `seo-plan`: a 90-day plan from the roadmap builder, saved as tasks your team ticks off; done tasks show up as notes on the traffic chart.
- `technical-audit`: crawl issues ordered by Search Console impressions, orphan pages with link suggestions, sitemap, structured data, speed, AI bot access.
- `ai-visibility`: brand mentions and citations in ChatGPT, Claude, Gemini, Perplexity and AI Overviews, who gets cited instead, AI referral visits.
- `rank-tracking`: positions, movers and lost keywords; set up trackers and run checks with the cost shown first.
- `keyword-research`: keyword ideas with volumes, competitor gaps, grouped by intent and mapped to pages.

## Install

You need a MySEOChecker account; a new one starts with a 7-day free trial (Search Console, site audits, Core Web Vitals). The connector signs you in with OAuth the first time it is used; there is no API key to paste.

Claude (web, desktop, Cowork): Customize, then Plugins, then Add marketplace, and enter `tribitt/myseochecker-plugin`. Install MySEOChecker, then connect it on the Connectors tab.

Claude Code:

```
/plugin marketplace add tribitt/myseochecker-plugin
/plugin install myseochecker@myseochecker
```

If the connector does not ask you to sign in, add it directly with `claude mcp add --transport http myseochecker https://myseochecker.site/mcp` and run `/mcp`.

Codex:

```
codex plugin marketplace add tribitt/myseochecker-plugin
```

Then install MySEOChecker from the plugin directory in the Codex app and sign in when asked.

Cursor: install from Customize (or add this repository as a team marketplace in the Cursor dashboard), then sign in to the MySEOChecker server in the MCP settings.

Any other agent that supports Agent Skills and MCP: copy the folders from `skills/` into its skills directory and add the remote MCP server `https://myseochecker.site/mcp`.

## Tools that write or spend

Most tools only read your data. These spend credits or change something in your account:

- Paid, nothing runs until you click Run on a confirmation page in MySEOChecker: `request_rank_check` (one DataForSEO check per keyword), `request_site_crawl` (crawls your site), `request_keyword_gap` (one DataForSEO request, counts toward your monthly gap allowance).
- Counts toward your monthly keyword research limit: `keyword_ideas` (fresh lookups only, results are cached for 7 days). The skill keeps to a few seeds unless you ask for more.
- Add or change data in your account, called only after you say yes in the chat: `create_rank_tracker`, `add_keywords`, `add_competitor`, `add_geo_prompt` (the prompt text is sent to the Anthropic, OpenAI and Google Gemini APIs on each GEO run), `add_annotation`, `save_seo_plan`, `update_plan_task`, `save_seo_report`.
- Free, runs without asking: `check_schema` fetches the pages you name and saves the run in your Schema Checker history.

## Privacy and support

Privacy policy: https://myseochecker.site/privacy
Terms: https://myseochecker.site/terms
Support: support@myseochecker.site

## License

MIT
