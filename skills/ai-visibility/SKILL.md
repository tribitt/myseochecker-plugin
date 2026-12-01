---
name: ai-visibility
description: Use when the user asks how a brand or site shows up in AI search and AI assistants (ChatGPT, Claude, Gemini, Google AI Overviews), who gets cited instead, or how to get mentioned more. Typical requests: "are we visible in ChatGPT", "AI search visibility for our brand", "who do AI Overviews cite instead of us", "GEO report", "how much traffic do we get from AI assistants", "can AI bots read our site". Uses MySEOChecker GEO prompt tracking, Google AI Overview data from rank trackers, AI bot access checks, the AI page matrix, server logs and AI referral visits from MySEOChecker analytics or Google Analytics.
license: MIT
---

# AI search visibility

Before you start, read `references/principles.md` and follow it.

MySEOChecker has two separate sources. Keep them apart in the answer:

- GEO prompts: questions tracked in a GEO project and sent to ChatGPT (OpenAI), Claude and Gemini on each run. Whether each answer mentions the brand and cites the site, per engine.
- Google AI Overviews: for the keywords in the user's rank trackers, whether an AI Overview shows and which domains it cites.

## Steps

1. Call `list_projects`. Note the GEO project for the brand (`geoProjects`) and the rank tracker for the site (`trackers`).
2. Answers from ChatGPT, Claude and Gemini: call `build_seo_report` with the `site`, and a `from` / `to` period (default the last calendar month; use the last 28 days if the user asks about now). Read its GEO section: for each GEO project, mention and citation rates for this period and the previous one, overall and in `by_engine`. If the section comes back with `connected` false, there is no GEO project for the site: say what one is and that it is set up in MySEOChecker.
3. Google AI Overviews: call `get_geo_overview` with the rank tracker's `trackerId` for Google AI Overview presence and citation of the site on tracked keywords, with the trend.
4. Call `get_cited_domains` with the same `trackerId`: which domains Google AI Overviews cite for those keywords. These are the sources to get onto (reviews, directories, forums, media) or to compete with.
5. If the GEO project has competitors and a linked tracker, call `get_geo_competitor_visibility` with its `geoProjectId`: how often each competitor is cited in AI Overviews against the site.
6. Call `check_ai_access` for the site: are search and AI search bots allowed in robots.txt, does a firewall block them in practice, is the text there without JavaScript, is there an llms.txt.
7. Visits from AI assistants: call `get_site_analytics` with the site (MySEOChecker's own analytics): visits by assistant and the pages they enter on. If the site is not tracked there and the user has Google Analytics connected, call `ga4_ai_referrals` with the Search Console `property_id` (from `list_sc_properties`): visits from AI assistants and the pages they land on. If the tool is missing or not connected, add a data note.
8. Which pages to work on: call `get_ai_matrix` with the Search Console `property_id`. It puts each page in a quadrant (clicked and cited, cited only, clicked only, neither) and, if the user ran the classifier in the dashboard, gives a verdict per page. Pages clicked in Google but never cited are the first candidates for AI-friendly answers.
9. If `get_log_audit` has an audit of the site, quote how often AI bots actually crawl it. 0 hits can also mean the bot was not logged.
10. Offer to add tracking prompts with `add_geo_prompt` for questions the user cares about and does not track yet. Say that each prompt is sent to the Anthropic, OpenAI and Google Gemini APIs on every run. Add only after a yes.

## Reading the numbers

- Mention rate is the share of tracked answers that name the brand; citation rate is the share that link to the site. A brand can be mentioned without being cited.
- The rates depend on which prompts are tracked. Compare the trend over time and between engines on the same prompts, not with numbers from other tools.
- Never present Google AI Overview numbers as ChatGPT, Claude or Gemini numbers, or the other way round.
- A third-party site that Google AI Overviews cite for many keywords is where the answers come from. Getting listed or reviewed there is often faster than changing the own site.
- Blocked search bots (OAI-SearchBot, PerplexityBot, Claude-SearchBot and others) mean the site cannot be cited by that engine. Fix this before anything else. Training bots are a separate decision; do not push the user to allow them.
- AI referral visits are usually small next to Google. Report the trend and the landing pages, not only the total.

## Answer format

1. One or two sentences: how visible the brand is in AI answers and the trend.
2. ChatGPT, Claude, Gemini: mention and citation rate per engine, change against the previous period.
3. Google AI Overviews: keywords with an AI Overview, how often the site is cited, who is cited instead.
4. Technical access: blocked bots or rendering problems, if any.
5. AI referral traffic, if connected.
6. Pages to work on, from the AI matrix.
7. 3 to 5 actions, each concrete (a domain to get listed on, a page to add, a robots rule to change, a prompt to track).
8. Data notes.
