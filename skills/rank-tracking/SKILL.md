---
name: rank-tracking
description: Use when the user asks about keyword positions and rankings, wants to set up rank tracking, add keywords, or run a fresh position check. Typical requests: "how are our rankings", "which keywords dropped", "track these keywords for example.com", "add keywords to the tracker", "check positions now", "are we in the top 10 for X". Uses MySEOChecker rank trackers (DataForSEO checks behind a confirmation link) and Search Console tracked positions.
license: MIT
---

# Rank tracking

Before you start, read `references/principles.md` and follow it.

## How are we ranking

1. Call `list_projects` to find the rank tracker for the domain.
2. Call `get_rank_overview` (optionally with `domain`) for the distribution, trend and lost keywords. For one tracker in detail, call `get_rank_aggregate` with its `trackerId`.
3. If the site is in Search Console, `sc_tracked_positions` gives the average Google position from Search Console for the keywords the user follows there. No check is run and it costs nothing. Use it to cross-check a surprising move.

## Set up tracking

1. Confirm the domain, the keywords, the country, the language and desktop or mobile. Defaults are USA, English, desktop: say so if the user does not specify.
2. Call `create_rank_tracker` after a yes. It only sets up tracking and runs no check.
3. To add keywords to an existing tracker, call `add_keywords` after a yes.

## Run a fresh check

A position check costs one DataForSEO check per keyword.

1. Call `estimate_rank_check` with the `tracker_id`: free, returns the cost and whether the tracker is on cooldown.
2. Tell the user the cost. If they want to run it, call `request_rank_check`. It returns a `confirm_url` and a `confirmation_id`. Give the link to the user: the check runs only when they open it on MySEOChecker and click Run. The link works once for 30 minutes. A tracker checked in the last 6 hours is refused.
3. Later, call `get_confirmation_status` with the `confirmation_id`. DONE means the check started. Wait a few minutes, then read the results with `get_rank_aggregate`; they are fresh only when the latest check date is after the confirmation time. Otherwise say the check is still running.

## Reading the numbers

- Average position improves when weak keywords fall out of the checked depth. Always read it with the distribution (top 3, top 10, 11 to 20, 21 to 100, not ranked) and with lost keywords.
- Compare checked against ranked keywords in the trend: fewer ranked with a better average is not a gain.
- Daily moves of 1 to 3 positions are normal noise. Look at moves that hold across several checks.
- Rank tracker positions are from one location and device. Search Console positions are averages over all searches. They differ; neither is wrong.

## Answer format

1. One sentence: the overall direction.
2. Distribution now versus the start of the window.
3. Biggest gains and losses: keyword, position before and after, ranking page.
4. Lost keywords, if any.
5. Next step: a check to run (with its cost), keywords to add, or pages to work on.
6. Data notes.
