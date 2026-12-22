# Price table

This is the only price list for the plugin. Every skill works out costs from this file. Paths in this file are relative to the `job-search` skill folder; the other skills read it as `../job-search/references/price-table.md`. The prices are Apify Store pay-per-event prices on the FREE tier, read from each Actor's live listing on 2026-12-17. Paid Apify plans pay the same or less: about 20 percent less per row on the top tiers for most Actors, about half for Dice, about a third less for Ashby and Blind, and about 15 percent less for Jobspresso. All Actors belong to Apify user `muhammadafzal`.

A row is charged when it is written to the dataset. Every run also charges a start event for each started GB of the Actor's memory (one event at the default memory for every Actor here). The start fee column is the total per run at the default memory. For `werk-nl-job-scraper` and `naukri-jobs-scraper` the default memory is not published; live runs on 2026-12-17 ran at 1 GB, so one start event. Rows are charged only when written, so a search that finds nothing charges only the start fee.

Always estimate as **runs × start fee + rows × price per row**. A run response can include usage or cost fields (for example `usageTotalUsd`). Those are Apify's internal platform usage, not what the run is billed at, so never report them as the cost.

## Job boards

| Actor (tool slug) | Source | Charged per | Price per row | Start fee per run | Result cap field (default) | Example |
|---|---|---|---|---|---|---|
| `dice-jobs-scraper` | Dice.com (US tech) | job | USD 0.002 | USD 0.005 | `maxResults` (50) | 25 jobs: about USD 0.06 |
| `glassdoor-jobs-scraper` | Glassdoor job search | job | USD 0.005 | USD 0.005 | `maxResults` (20) | 20 jobs: about USD 0.11 |
| `stepstone-jobs-scraper` | StepStone Germany, Austria, Belgium | job | **USD 0.020001** | USD 0.006251 | `maxResults` (30 per query and per location) | 25 jobs: about USD 0.51 |
| `infojobs-spain-jobs` | InfoJobs Spain | job | USD 0.002501 | USD 0.006251 | `maxResults` (20) | 20 jobs: about USD 0.06 |
| `werk-nl-job-scraper` | Werk.nl Netherlands | vacancy | USD 0.002501 | USD 0.006251 | `maxResults` (10) | 20 vacancies: about USD 0.06 |
| `nofluffjobs-scraper` | No Fluff Jobs (PL, CZ, SK, HU, UA) | job | USD 0.002501 | USD 0.006251 | `maxResults` (20) | 25 jobs: about USD 0.07 |
| `justjoin-it-scraper` | JustJoin.it Poland | job | USD 0.002501 | USD 0.006251 | `maxResults` (10) | 30 jobs: about USD 0.08 |
| `djinni-co-jobs-scraper` | Djinni.co | job | USD 0.002501 | USD 0.006251 | `maxResults` (20) | 20 jobs: about USD 0.06 |
| `naukri-jobs-scraper` | Naukri.com India | job | **USD 0.010001** | USD 0.006251 | `maxResults` (50) | 25 jobs: about USD 0.26 |
| `wuzzuf-jobs-scraper` | Wuzzuf (Egypt and region) | job | USD 0.001 | USD 0.005 | `maxJobs` (10) | 20 jobs: about USD 0.03 |
| `we-work-remotely-jobs-scraper` | We Work Remotely feeds | job | USD 0.002501 | USD 0.006251 | `maxResults` (100 when omitted) | 25 jobs: about USD 0.07 |
| `jobspresso-remote-jobs-scraper` | Jobspresso | job | **USD 0.02** | USD 0.005 | `maxResults` (20) | 15 jobs: about USD 0.31 |
| `working-nomads-scraper` | Working Nomads feed (about 40 newest jobs) | job | USD 0.002501 | USD 0.006251 | `maxResults` (50, the whole feed) | 20 jobs: about USD 0.06 |

## Company boards and employer data

| Actor (tool slug) | Source | Charged per | Price per row | Start fee per run | Result cap field (default) | Example |
|---|---|---|---|---|---|---|
| `greenhouse-jobs-scraper` | a company's Greenhouse job board | job | USD 0.002 | USD 0.005 | `maxItems` (20) | 50 jobs: about USD 0.11 |
| `ashby-jobs-api` | a company's Ashby job board | job | USD 0.0015 | USD 0.005 | `maxResults` (100) | 50 jobs: about USD 0.08 |
| `blind-by-guidepoint-scraper` | Blind company page (profile, reviews, salary submissions) | record of any kind | **USD 0.03099** | USD 0.005 | `maxResults` (50) | profile only: about USD 0.04; profile and 10 reviews: about USD 0.35 |

## Courses

| Actor (tool slug) | Source | Charged per | Price per row | Start fee per run | Result cap field (default) | Example |
|---|---|---|---|---|---|---|
| `edx-course-scraper` | edX course catalogue | course | USD 0.005001 | USD 0.006251 | `maxResults` (25) | 10 courses: about USD 0.06 |

## Typical jobs

- A job search of 25 jobs on one board: about USD 0.03 to 0.10 on most boards; Glassdoor about USD 0.13; Naukri about USD 0.26; StepStone and Jobspresso about USD 0.51.
- A company hiring check (its Greenhouse or Ashby board up to 50 jobs, plus the Blind company figures): about USD 0.12 to 0.14. Ten Blind reviews add about USD 0.31; a Glassdoor search for the company's jobs and rating (10 jobs) adds about USD 0.06.
- Salary and demand research for one role and region with 100 jobs: about USD 0.21 on Dice; about USD 0.26 on No Fluff Jobs, JustJoin.it, We Work Remotely or InfoJobs; about USD 0.51 on Glassdoor; about USD 1.01 on Naukri; about USD 2.01 on StepStone. Twenty Blind salary submissions for one company: about USD 0.62.
- A saved job digest re-run (two sources, 25 jobs each, date-limited): about USD 0.10 to 0.15; the real charge is lower when fewer new jobs are posted.
- Courses for three skills (10 each, three runs): about USD 0.17.

## Defaults that cost money or hide results

Almost every Actor here runs a sample search when its search field is missing, and that search is billed (StepStone's behaviour with no `searchQueries` is not documented, and We Work Remotely requires `feedUrls`). Always send the search field, the place where the Actor takes one, and the cap:

- **Sample searches billed when the field is missing**: Dice "software engineer" in "New York, NY" (50 jobs; also runs alongside `startUrls` unless `searches: []` is sent); Glassdoor "Software Engineer" in "New York, NY" (20); StepStone Germany (`countryCode` "de"); InfoJobs "software engineer" (20); Werk.nl "software developer" (10); No Fluff Jobs Poland (`region` "pl", 20 jobs of every category); JustJoin.it the all-locations page (10); Djinni "software engineer" (20) when `searchQueries` and `startUrls` are both empty; Naukri "software engineer" in "bangalore" (50, about USD 0.51); Wuzzuf "software engineer" (10); Jobspresso all jobs in all categories (20, about USD 0.41); Working Nomads the whole feed (about 40); We Work Remotely 100 jobs when `maxResults` is missing; Greenhouse the `anthropic` board (20); Ashby the `Ashby` board (100); Blind `Microsoft` reviews (50, about USD 1.55); edX the `python` topic (25).
- **Caps that multiply**: StepStone's `maxResults` is per query and per location (2 queries × 3 cities × 30 = 180 rows, about USD 3.61).
- **Filters on by default that hide results**: Glassdoor `daysOld` 30 and `radius` 25 miles; Naukri `freshnessDays` 7. Send them explicitly.
- **Filters that drop rows without the field**: Dice `workplaceTypes` and `minimumSalary`; Werk.nl `contractTypes`, `educationLevels`, `hoursPerWeek`; We Work Remotely `skills`. Say so when a filtered run comes back short.
- **Expensive per row**: Blind (USD 0.031 a record), StepStone and Jobspresso (USD 0.02 a job), Naukri (USD 0.01 a job). Send the smallest cap that answers the question.
