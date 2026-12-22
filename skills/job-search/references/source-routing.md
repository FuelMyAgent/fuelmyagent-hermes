# Source routing

Pick the Actor from the country and the need with the first matching row. "Actor" names the tool on the job-market-data MCP server. Prices are in `references/price-table.md`; inputs in `references/job-board-contracts.md`, `../company-hiring-check/references/company-contracts.md` and `../skills-to-learn/references/course-contract.md`. Paths in this file are relative to the `job-search` skill folder.

## Jobs by role and place

| # | Country or need | Actor | Notes |
|---|---|---|---|
| 1 | United States, tech roles (software, data, IT, engineering) | `dice-jobs-scraper` | US city, state or ZIP; up to 10 role and place searches in one run (they share one cap: for per-place counts run one search per place); structured pay, skills, work mode, apply link |
| 2 | United States, any role; or the user asks for Glassdoor (places outside the US: test first, see below) | `glassdoor-jobs-scraper` | one keyword per run; pay may be Glassdoor's estimate; employer rating, size and industry; no description |
| 3 | Germany, Austria, Belgium | `stepstone-jobs-scraper` with `countryCode` `de`, `at` or `be` | USD 0.02 a job: say so before a run over 25 jobs; search-result summaries only |
| 4 | Netherlands | `werk-nl-job-scraper` | Dutch labels; drop the contact fields |
| 5 | Spain | `infojobs-spain-jobs` | Spanish listings; parsed annual pay where published |
| 6 | Poland, IT and related roles | `nofluffjobs-scraper` with `region: "pl"` | pay per contract type, skills, seniority; the market only, so filter the rows' `locations` for a city |
| 7 | Poland, a second IT source or a city and technology page | `justjoin-it-scraper` | by URL (`/job-offers/<city>/<category>`); about 50 jobs per URL |
| 8 | Czech Republic, Slovakia, Hungary, Ukraine, IT roles | `nofluffjobs-scraper` with `region` `cz`, `sk`, `hu` or `ua` | |
| 9 | Ukraine and other Djinni markets, tech roles; or the user asks for Djinni | `djinni-co-jobs-scraper` | country and city names; remote and experience only through the documented `filters` |
| 10 | India | `naukri-jobs-scraper` | USD 0.01 a job; up to 20 role and city searches in one run (they share one cap: for per-place counts run one search per place); yearly INR pay, experience, skills, employer rating |
| 11 | Egypt and the region Wuzzuf lists | `wuzzuf-jobs-scraper` | English or Arabic terms; one search per run, up to 100 jobs |
| 12 | Remote, anywhere | `we-work-remotely-jobs-scraper` | cheapest broad remote source; current feed only; no pay |
| 13 | Remote, newest postings | `working-nomads-scraper` | only about 40 jobs in the feed; add to row 12, never alone for depth |
| 14 | Remote, with apply links and pay text, or the user asks for Jobspresso | `jobspresso-remote-jobs-scraper` | USD 0.02 a job: say so before a run over 10 jobs |

Remote jobs inside a country: add the remote filter of that country's source (Dice `workplaceTypes: ["remote"]`, Glassdoor `isRemote: true`, No Fluff Jobs `remoteOnly: true`, JustJoin.it `/job-offers/remote`, Naukri `workMode: "remote"`, Djinni `filters: {"employment": "remote"}`), and add row 12 when the user accepts remote jobs open to their country.

Not covered as a dedicated source: France, Italy, Ireland, Portugal, the Nordics, Switzerland, Latin America, Asia outside India, Africa outside Egypt, Australia and New Zealand. Glassdoor's location field accepts places outside the US (its own examples are London and Toronto), but which countries it covers is not documented: this applies to the United Kingdom and Canada too, so offer one small Glassdoor search (5 jobs) as a test, check the rows' `location`, and if they are from another place, say the country is not covered rather than showing them. Never send a request to another country's board.

## Company hiring checks

These belong to the `company-hiring-check` skill.

| Need | Actor | Notes |
|---|---|---|
| Open roles at a company whose careers page is on Greenhouse | `greenhouse-jobs-scraper` | board token or URL; departments, locations, dates, published pay ranges |
| Open roles at a company whose careers page is on Ashby | `ashby-jobs-api` | board name or URL; structured pay, remote flag, apply link |
| Open roles at a company on another careers system | a job search with the company name as keyword on the board for its country (rows 1 to 11 above), keeping rows whose company matches | partial: only roles the company posts on that board |
| Employer rating, size, industry, headquarters | `glassdoor-jobs-scraper` with the company name as keyword (5 to 10 jobs) | the rating comes with the job rows |
| Employer rating in India | `naukri-jobs-scraper` (`companyRating`, `companyReviewsCount`) | from the job rows |
| Blind rating and review count | `blind-by-guidepoint-scraper` with `sections: ["profile"]` | one record |
| What employees say (themes) | `blind-by-guidepoint-scraper` with `sections: ["reviews"]` | about USD 0.03 a review: send `maxResults: 10` (the Actor's default is 50) |
| Self-reported pay at the company | `blind-by-guidepoint-scraper` with `sections: ["salaries"]` and the country slug | aggregate only |

## Pay data by region

These belong to the `salary-research` skill. "Published" is the employer's range on the posting; "estimate" is the site's own figure; "self-reported" comes from employees.

| Region | Actor | Kind of pay figure |
|---|---|---|
| United States, tech | `dice-jobs-scraper` | published, structured, in its own period (hourly for many contracts) |
| United States; other places after the 5-job test | `glassdoor-jobs-scraper` | Glassdoor's estimate: `salaryMin` is described as the 10th percentile or minimum estimated pay, `salaryMax` as the 90th percentile or maximum |
| Named companies on Greenhouse or Ashby | `greenhouse-jobs-scraper`, `ashby-jobs-api` | published by the employer, where disclosed |
| Germany, Austria, Belgium | `stepstone-jobs-scraper` | text; `salaryIsEstimate` marks StepStone's estimates |
| Netherlands | `werk-nl-job-scraper` | text detected in the description |
| Spain | `infojobs-spain-jobs` | published, parsed annual min and max where available |
| Poland, Czech Republic, Slovakia, Hungary, Ukraine | `nofluffjobs-scraper` (and `justjoin-it-scraper` for Poland) | published per contract type |
| Djinni markets | `djinni-co-jobs-scraper` | published min and max; currency and period only in the text |
| India | `naukri-jobs-scraper` | published, normalized to yearly INR |
| Egypt | `wuzzuf-jobs-scraper` | published, with currency and period |
| Remote | `jobspresso-remote-jobs-scraper` | text, when published; We Work Remotely and Working Nomads carry no pay |
| Total compensation at a named company | `blind-by-guidepoint-scraper` with `sections: ["salaries"]` | self-reported |

## Skills in demand

Sources whose rows list skills or tags: Dice `skills`, Naukri `skills`, No Fluff Jobs `mustHaveSkills` and `niceToHaveSkills`, JustJoin.it `requiredSkills` and `niceToHaveSkills`, Wuzzuf `skills`, We Work Remotely `skills`, Working Nomads `tags`. For the other sources, count skill terms in the description text (Jobspresso, Werk.nl detailed, Greenhouse, Ashby; InfoJobs and Djinni descriptions may be shortened), and say the counts come from description text. Glassdoor rows have no description and StepStone rows only a summary: they give no skills data.

## Courses

These belong to the `skills-to-learn` skill: `edx-course-scraper`, by edX topic slug.
