---
name: job-market-cost-estimate
description: Estimate what a job search, company hiring check, salary and demand research, job digest re-run or course list will cost on Apify with the Job Market Research plugin, before running anything. Use when the user asks "how much will it cost", "price per job", "is it free", "how is this billed", "cost of 500 jobs", "what does a salary benchmark cost", "how much is a weekly digest", "cheapest way to", or wants to compare the prices of Dice, Glassdoor, StepStone, Werk.nl, InfoJobs, No Fluff Jobs, JustJoin.it, Djinni, Naukri, Wuzzuf, We Work Remotely, Jobspresso, Working Nomads, Greenhouse, Ashby, Blind or edX sources, or asks about Apify credits, plans or charges for this plugin.
---

# Job market cost estimate

Prices are in `../job-search/references/price-table.md` (FREE-tier Apify Store prices, read on 2026-12-17). Use that file as the only source; do not quote other numbers. Do not run any Actor from this skill.

## How billing works (two or three sentences when asked)

The plugin is free. Each source is a pay-per-event Actor that this plugin's author publishes on Apify Store, billed to the user's own Apify account: one event per row written to the dataset (a job, a Blind record, a course), plus a small start event per run. Rows are charged only when written, so a search that finds nothing charges only the start event. Free Apify accounts include monthly usage credit; paid Apify plans pay the same or less per row (see the price table). Every board can also be searched by hand on its own site, without Apify.

## Estimate

1. Route the request with `../job-search/references/source-routing.md` and decide the Actors.
2. Count rows per Actor: the cap you will send (25 jobs for a search, about 100 for salary research, up to 50 for a company board, 1 Blind record for the company figures, 10 reviews or 20 salary submissions on request, 10 courses per skill). StepStone's cap is per query and per location, so multiply.
3. Count runs: one per Actor for most searches; several roles or places fit in one run on Dice (10 searches), Naukri (20), StepStone, InfoJobs, We Work Remotely, Greenhouse (20 boards) and Ashby (50 boards), and several roles (not places) on Werk.nl, which saves start fees. On Dice and Naukri the searches in one run share one cap, so a comparison between places needs one run per place; Glassdoor and Wuzzuf take one search per run; edX one topic per run; a digest costs the same each time it runs.
4. Cost per Actor = runs × start fee + rows × price per row.
5. Present a small table (Actor, rows, runs, per row, subtotal) and the total as "about USD X". Say that the real charge is lower when the board has fewer matching jobs than the cap, and that date-limited digest re-runs usually return fewer rows.
6. When the user asks for the cheapest option:
   - Wuzzuf at USD 0.001, Ashby at USD 0.0015, Dice and Greenhouse at USD 0.002 a job, and the USD 0.0025 boards (InfoJobs, Werk.nl, No Fluff Jobs, JustJoin.it, Djinni, We Work Remotely, Working Nomads) are the cheapest.
   - Glassdoor at USD 0.005, Naukri at USD 0.01, StepStone and Jobspresso at USD 0.02 a job: send the smallest cap that answers the question, and use a sample of 25 to 50 first.
   - Blind at USD 0.031 a record: the company figures need one record; reviews and salary submissions only when asked.
   - For a company's open roles, its Greenhouse or Ashby board is cheaper and more complete than a keyword search on the job boards.
   Examples: 25 US data engineer jobs on Dice about USD 0.06; 100 Python jobs in Poland on No Fluff Jobs about USD 0.26; 100 jobs in Bangalore on Naukri about USD 1.01; a hiring check of one company (board of 50 jobs and Blind figures) about USD 0.12 to 0.14; a weekly digest of two boards at 25 jobs each about USD 0.10 to 0.15 a week; courses for three skills about USD 0.17.
7. Add the rough time when asked: run times are not published for most of these Actors. Documented: a Greenhouse run with descriptions stops after about 4 minutes (about 240 jobs), and Glassdoor's prefilled 3-job search finishes in a few seconds.

If the user then says to go ahead, hand over to `job-search`, `company-hiring-check`, `salary-research`, `job-alert-digest` or `skills-to-learn`, which ask for the yes before the first paid run.
