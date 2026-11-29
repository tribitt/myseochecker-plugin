---
name: seo-plan
description: Use when the user wants an SEO plan, roadmap or task list for a site, or wants to update the progress of an existing plan. Typical requests: "make a 90-day SEO plan for example.com", "what should we do this quarter", "SEO roadmap", "prioritise our SEO work", "mark the title task as done", "what is left in our plan". Uses the MySEOChecker roadmap builder and saved plans that the team ticks off in the dashboard.
license: MIT
---

# SEO plan

Before you start, read `references/principles.md` and follow it.

## New plan

1. Call `get_seo_plan` for the site. If an active plan exists, tell the user: how many tasks are done, skipped and open. Ask whether they want a new plan (saving one archives the current plan with its ticks) or want to continue the current one.
2. Call `build_seo_roadmap` with the site. It gathers every module and returns initiatives with numbers, impact, effort, the metric to watch and the phase (weeks 1 to 2, 3 to 6, 7 to 12). It can take up to a minute on big sites.
3. Write the plan. Keep the roadmap's phases and order; you may merge or drop initiatives the user says are not relevant. Each task: what to do (naming pages or queries), a measurable goal, the metric to watch.
4. List what is not connected (the roadmap returns it) under Data notes, with what connecting it would add.
5. Offer to save with `save_seo_plan`. After a yes, save up to 60 tasks with `phase`, `title`, `goal`, `watch` and the roadmap initiative id as `source_id`. Give the user the link.

## Progress on a saved plan

1. Call `get_seo_plan` to get task ids and statuses.
2. When the user says a task is done or skipped, find it by title, confirm which one if unclear, then call `update_plan_task` with `status` and, for done, the day the work went live and a short note ("50 titles rewritten"). A done task adds a site annotation on that date, so traffic charts and later diagnoses show when the change happened.
3. For changes on the site that are not plan tasks (a migration, a new template), offer `add_annotation`.
4. When asked how the plan is going, report counts per status and, for done tasks with a metric to watch, check the metric with the matching tool (for example `page_search_queries` or `compare_sc_periods` from the done date).

## Reading the roadmap

- Impact and effort come from the roadmap's rules. Keep them; explain them if asked, do not re-score.
- If the traffic trend shows a fresh drop, the roadmap puts the diagnosis first. Do not skip it; the `traffic-drop` skill covers it.

## Answer format

1. One sentence: the main goal of the 90 days.
2. Three phase sections, each a table: task, goal, metric to watch, effort.
3. Data notes.
4. The save offer, or the saved plan's link.
