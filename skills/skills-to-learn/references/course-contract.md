# Course Actor contract

Input and output of the edX course Actor, read from its live input schema, dataset schema and listing on 2026-12-17; no run went through the plugin before release. Paths in this file are relative to the `skills-to-learn` skill folder. The price is in `../job-search/references/price-table.md`; the tool naming, `callOptions` and result-fetching rules are those of `../job-search/references/job-board-contracts.md`.

## edX courses: `edx-course-scraper`

Public edX (edx.org) courses for a topic page, a keyword that leads to a topic page, or edX topic and course URLs, one row per course with provider, level, duration and weekly effort. Retired courses are skipped and duplicates are merged.

Input:
```json
{"topic": "data-science", "maxResults": 10, "includeDetails": true}
```
- `topic`: an edX topic slug. **Default "python"**: always send the topic you mean, or `""` when you use `searchQuery` or `startUrls`. Topic slugs are lowercase and hyphenated, as in `https://www.edx.org/learn/<slug>`. Slugs seen on the live site on 2026-12-17: `data-science`, `machine-learning`, `artificial-intelligence`, `computer-science`, `data-analysis`, `python`, `excel`, `finance`, `leadership`, `english`, `spanish`.
- `searchQuery`: a keyword that the Actor maps to an edX topic page (for example "machine learning"); send `"topic": ""` with it. It is not a full catalogue search, so a skill with no edX topic page can return nothing.
- `startUrls`: `{"url": "..."}` items of `https://www.edx.org/learn/<slug>` topic pages or single course pages. Other domains are skipped. Send `"topic": ""` with them.
- `maxResults`: 1 to 200, default 25. A topic page lists from a few dozen to over a thousand courses; the Actor's selection order is not documented.
- `includeDetails` (default true): keep it on; off returns only title, URL and course ID.
- `maxConcurrency`: leave at the default.

Dataset row: `recordType` ("course"), `courseId` (for example "HarvardX+CS50x"), `title`, `url`, `description` (the schema calls it a short description), `provider` (the university or company, for example "Harvard University"), `institution` (the edX organization code), `subject` (comma-separated subjects), `level` (for example "Beginner"), `duration` (as published, for example "12 weeks"), `effort` (for example "12 hours per week"), `language` (a code such as "en"), `courseType` ("Course", "Professional Certificate" and others), `image`, `scrapedAt`, `sourceUrl`.

Not in the data: price, start dates, ratings, enrollment counts and a skills list. Say so when the user asks about cost or quality, and point to the course page.
