# Job board Actor contracts

Inputs and outputs of the job board Actors, read from each Actor's live input schema, dataset schema and listing on 2026-12-17. No run of these Actors went through the plugin before release, so treat the first run of each source in a conversation as a check: read the rows and any warnings, and compare them with what was asked. Prices are in `references/price-table.md` (paths in this file are relative to the `job-search` skill folder). The company-board Actors (Greenhouse, Ashby) and Blind are in `../company-hiring-check/references/company-contracts.md`; edX is in `../skills-to-learn/references/course-contract.md`.

All Actors belong to Apify user `muhammadafzal`. On the **job-market-data** MCP server the tool name is the Actor ID with `/` replaced by `--`, for example `muhammadafzal--dice-jobs-scraper`. Some apps add a server prefix, turn hyphens into underscores, or shorten a long name and add a suffix: match on the start of the slug. Each tool returns the run (`runId`, `status`, `storages.datasets.default.id`, `storages.keyValueStores.default.id`), not the rows. If a tool response already includes dataset items, use them; otherwise fetch them with `get-dataset-items`.

Run options (`memory`, `timeout`, `maxTotalChargeUsd`) go in the tool's `callOptions`, never inside `input`. A `maxTotalChargeUsd` below an Actor's own minimum makes Apify refuse the run before it starts (Working Nomads requires at least USD 1.00); the result cap in the input is what bounds the cost. Send only the input fields listed here: several of these Actors reject unknown fields.

## Shared rules

- **Always send the search terms and the result cap.** Almost every Actor below runs a sample search when its search field is left out ("software engineer" in New York, Bangalore or Spain, the whole Polish market, and so on), and that search is billed. The list is in "Defaults that cost money" in `references/price-table.md`.
- **The cap is per run on most Actors, but per query and per location on StepStone.** Read each section.
- **Many filters are applied after the pages are read** (JustJoin.it `keyword`, Wuzzuf `location`, We Work Remotely and Working Nomads filters), so a narrow filter can return fewer rows than the cap without any error. Say so when it happens.
- **Pay fields differ per source**: some give parsed numbers with currency and period, some only the site's text, and Glassdoor and StepStone may show the site's own estimate. Map them with `references/job-schema.md`.
- **Contact people**: Werk.nl returns a contact name, phone, email and address on many vacancies. Never show them anywhere: not in answers, tables, CSV files or digests (see `references/data-rules.md`).

---

## Dice, United States tech jobs: `dice-jobs-scraper`

Dice.com technology job listings. Each job's detail page is opened for pay, skills, work mode, employment type, dates and the apply link. Locations are US city, state or ZIP code.

Input:
```json
{"searches": [{"keyword": "data engineer", "location": "Austin, TX"}], "workplaceTypes": ["remote"], "datePostedDays": 7, "maxResults": 25}
```
- `searches`: 0 to 10 objects, each `{"keyword": "<role, skill or employer term>", "location": "<US city, state or ZIP; empty for all locations>"}`. Plain text, not Boolean. **Without `searches` the Actor runs "software engineer" in "New York, NY".**
- `startUrls`: up to 100 `{"url": "..."}` items of `https://www.dice.com/jobs?q=...` search pages or `https://www.dice.com/job-detail/...` pages. When you use them, also send `"searches": []`, otherwise the default New York search runs and bills as well.
- `maxResults`: 1 to 1,000, default 50; total across all searches and URLs.
- `maxPagesPerSearch`: 1 to 20, default 5 (about 20 jobs a page).
- `workplaceTypes`: any of `remote`, `hybrid`, `on-site`. Jobs without a work-mode label are dropped once any value is selected.
- `employmentTypes`: any of `full-time`, `part-time`, `contract`, `temporary`, `internship`.
- `datePostedDays`: 0 to 30 (0, the default, disables).
- `minimumSalary`: compares with the disclosed salary maximum in its own period (60 means USD 60 an hour for an hourly job); jobs without pay are dropped once set. It does not annualize, so leave it at 0 and filter the rows yourself when hourly and yearly jobs are mixed.
- `includeDescription` (default true): the description up to 20,000 characters. Turning it off does not make the run cheaper.

Dataset row: `jobId`, `title`, `companyName` (may be a staffing agency), `companyUrl`, `companyLogoUrl`, `location`, `locationCity`, `locationRegion`, `postalCode`, `countryCode`, `workplaceType` (`remote`, `hybrid`, `on-site` or null), `employmentTypes[]`, `employmentTypeText`, `salaryText`, `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryUnit` (`hour`, `day`, `week`, `month`, `year`), `description`, `skills[]`, `datePosted`, `validThrough`, `easyApply`, `applyUrl` (may be a Dice sign-in redirect), `jobUrl`, `searchKeyword`, `searchLocation`, `sourcePage`, `scrapedAt`. Deduplicated by `jobId` across searches.

---

## Glassdoor, jobs with pay and employer rating: `glassdoor-jobs-scraper`

One Glassdoor job search per run (one keyword), with the pay range, the employer's star rating and company facts. The location field accepts a city, state or country ("New York, NY", "London", "Toronto") or "Remote"; which Glassdoor country sites are covered is not documented.

Input:
```json
{"keyword": "Data Scientist", "location": "London", "maxResults": 20, "daysOld": 14}
```
- `keyword`: one job title, skill or company per run. **Default "Software Engineer".** For several roles, start several runs (each has its own start fee).
- `location`: **default "New York, NY".** If Glassdoor cannot resolve the place, the search runs with no location at all: check the rows' `location` values.
- `maxResults`: 1 to 1,000, default 20. A search reads at most 30 result pages.
- `daysOld`: 0 to 90, **default 30** (0 = any time). Send it explicitly.
- `jobType`: `all` (default), `fulltime`, `parttime`, `contract`, `internship`, `temporary`.
- `isRemote` (default false): remote jobs only.
- `radius`: miles around the location, 0 to 100, default 25.
- `minSalary`: annual amount (hourly annualized at 2,080 hours, monthly at 12; no currency conversion); jobs without pay are kept. `minRating`: 0 to 5; unrated employers are kept. `easyApply` (default false).
- `startUrls`: items are objects with a `glob` field, not `url`. The Actor takes only the keyword from a Glassdoor search URL (`https://www.glassdoor.com/Job/jobs.htm?sc.keyword=...`), and only when `keyword` is empty or at its default; the location still comes from `location` (default "New York, NY"). Prefer `keyword`.

Dataset row: `jobId`, `title`, `companyName`, `companyId`, `companyRating` (0 to 5), `companyLogo`, `companyWebsite`, `companySize`, `industry`, `headquarters`, `location`, `salary` (text with period), `salaryMin` and `salaryMax` (described as the 10th and 90th percentile or minimum and maximum **estimated** pay), `salaryCurrency`, `salaryPeriod` (`ANNUAL`, `HOURLY`, `MONTHLY`), `employmentType`, `isRemote`, `ageInDays`, `postedDate` (estimated from the listing's age), `sponsorshipLevel`, `jobUrl`, `companyUrl`, `searchKeyword`, `searchLocation`, `scrapedAt`. No description, apply link or reviews. Whether a listing without pay or rating is billed is not documented.

---

## StepStone, Germany, Austria and Belgium: `stepstone-jobs-scraper`

StepStone search-result pages (stepstone.de, stepstone.at, stepstone.be), one row per listing. The Actor states that StepStone no longer runs boards in the Netherlands, France or Ireland.

Input:
```json
{"searchQueries": ["Data Scientist"], "locations": ["Berlin"], "countryCode": "de", "datePosted": "week", "maxResults": 25}
```
- `searchQueries`: job titles or keywords (the Actor's examples: 'Data Scientist', 'Softwareentwickler', 'Buchhalter'). Each query runs in every location.
- `locations`: free-text cities or regions ("Berlin", "Wien", "Brussels"); empty searches the whole country.
- `countryCode`: `de` (default), `at` or `be`. Always send it.
- `maxResults`: 1 to 200, default 30, **per query and per location**: 2 queries × 3 cities × 30 is up to 180 billed rows. StepStone shows 25 jobs a page.
- `datePosted`: `any` (default), `24h`, `week`, `month`.
- `maxRequestRetries`: leave at the default.

Dataset row: `jobId`, `title`, `company`, `location`, `description` (the search-result summary, a few sentences), `jobUrl`, `companyUrl`, `salary` (text only), `salaryIsEstimate` (true when the figure is StepStone's estimate), `jobType`, `postedDate` (an ISO date and time, for example "2026-12-14T09:14:36.527Z", on a live run on 2026-12-17), `countryCode`, `scrapedAt`, `searchQuery`, `workFromHome` ("on site", "partially remote", "fully remote"), `matchType` (`main` for direct matches; `regional` and `semantic` rows are broader matches, also billed). No apply link. Keep `matchType: "main"` rows unless the user wants broader matches, and say how many others came back.

---

## InfoJobs, Spain: `infojobs-spain-jobs`

InfoJobs.net search results for Spain, one row per offer, deduplicated across queries. Detail pages are not opened (they sit behind a bot check).

Input:
```json
{"searchQueries": ["desarrollador python"], "locations": ["Madrid"], "maxResults": 20, "maxPages": 2}
```
- `searchQueries`: job titles or keywords. **Default ["software engineer"].**
- `locations`: free-text Spanish cities or regions; empty is all of Spain.
- `startUrls`: plain strings of InfoJobs search-result URLs (`https://www.infojobs.net/jobsearch/search-results/list.xhtml?keyword=...`); other URL forms are skipped.
- `maxResults`: 1 to 200, default 20, shared by all queries (a later query may get nothing).
- `maxPages`: 1 to 20, default 3, per search.
- `includeDetails`: has no effect; leave it out.

Dataset row: `jobId`, `title`, `company`, `companyUrl`, `companyLogo`, `location`, `salary` (text, for example "45000-50000 EUR gross per year" on a live run on 2026-12-17), `salaryMin`, `salaryMax` (parsed annual amounts when available), `salaryPeriod`, `contractType`, `workday`, `description` (as shown in search results), `publishedAt`, `jobUrl`, `searchQuery`, `scrapedAt`, `status` (`success`, `partial`, `failed`), `error`. Whether `partial` and `failed` rows are billed is not documented: leave `failed` rows out and say how many there were. There is no currency field (read it from `salary`). `remoteWork`, `requirements`, `companyRatingScore` and `companyRatingCount` exist in the schema but stay null, so do not promise them.

---

## Werk.nl, Netherlands: `werk-nl-job-scraper`

Public vacancies on Werk.nl (Netherlands), by keyword plus one city or postcode, or by vacancy URL.

Input:
```json
{"mode": "search", "searchQueries": ["data analist"], "location": "Utrecht", "maxResults": 20}
```
- `mode`: `search` (default) or `urls`.
- `searchQueries`: up to 10 titles or keywords. **Default ["software developer"].**
- `location`: one Dutch city or postcode ("Amsterdam", "1011AB"); empty is nationwide.
- `startUrls`: with `mode: "urls"` only, `{"url": "https://www.werk.nl/nl/vacatures/<id>"}` vacancy pages.
- `contractTypes`: `"1"` permanent, `"2"` possibly permanent, `"3"` temporary. `educationLevels`: `"1"` primary to `"6"` WO/master, `"7"` not specified. `hoursPerWeek`: `"1"` 0-8 up to `"6"` more than 40. Vacancies without the tag drop out once a filter is set.
- `responseFormat`: `concise` (default, description up to 600 characters) or `detailed` (with `maxDescriptionChars`, 500 to 10,000, default 2,500).
- `maxResults`: 1 to 100, default 10, for the whole run.

Dataset row: `jobId`, `title`, `companyName` (may be a staffing agency), `city`, `postcode`, `locationText`, `workLocationType` (Dutch text; the remote signal), `minHoursPerWeek`, `maxHoursPerWeek`, `workingTime`, `contractType`, `salaryType`, `salaryText` (detected in the description, for example "€3.405 - €5.349 p.m."), `description`, `referenceNumber`, `vacancyReference`, `updatedAt`, `expiresAt`, `applyUrl`, `acquisitionAllowed`, `jobUrl`, `searchQuery`, `source`, `scrapedAt`, and the contact fields `contactName`, `contactPhone`, `contactEmail`, `contactAddress`. **The contact fields cannot be switched off: drop them from every table, CSV and digest** (see `references/data-rules.md`). There is no first-posted date, only `updatedAt`. `minHoursPerWeek` and `maxHoursPerWeek` are both 0 when the vacancy states no hours: show "not stated", not 0. Default memory is not documented; a live run on 2026-12-17 ran at 1 GB, so a run charges one start event.

---

## No Fluff Jobs, Poland, Czech Republic, Slovakia, Hungary, Ukraine: `nofluffjobs-scraper`

No Fluff Jobs listings (IT and some non-IT roles) for one market per run, enriched from each job's detail endpoint, with every published pay range per contract type. Duplicate city postings are merged into one row.

Input:
```json
{"keywords": ["Python"], "region": "pl", "categories": ["backend"], "seniority": ["Senior"], "remoteOnly": false, "maxResults": 25}
```
- `region`: `pl` (default), `cz`, `sk`, `hu`, `ua`. It is a market, not a city: filter `locations` in the rows for a city.
- `keywords`: kept when any keyword matches title, company, technology or skills. A narrow keyword can return fewer rows than `maxResults`.
- `categories`: any of `backend`, `frontend`, `fullstack`, `mobile`, `embedded`, `testing`, `devops`, `architecture`, `security`, `artificialintelligence`, `data`, `businessintelligence`, `sysadministrator`, `projectmanager`, `businessanalyst`, `productmanagement`, `agile`, `ux`, `support`, `gamedev`, `erp`, `electronics`, `telecommunication`, `automation`, `robotics`, `sales`, `marketing`, `hr`, `finance`, `consulting`, `customerservice`, `officeadministration`, `logistics`, `law`, `other`.
- `seniority`: any of `Trainee`, `Junior`, `Mid`, `Senior`, `Lead`, `Expert`.
- `remoteOnly` (default false): fully remote only (not hybrid).
- `salaryCurrency` (`PLN` default, `EUR`, `USD`, `GBP`, `CZK`, `HUF`, `UAH`) and `salaryPeriod` (`month` default, `hour`): list-level normalization; `salaryContracts` keep the published currency and period.
- `enrichDetails` (default true): keep it on for pay per contract, skills and descriptions.
- `startUrls`: job pages `https://nofluffjobs.com/job/<slug>` or market/category pages such as `https://nofluffjobs.com/pl/backend` (other URL forms not confirmed on the live site).
- `maxResults`: 1 to 10,000, default 20. `maxPages`: 1 to 200, default 50 (how far the keyword filter scans). `maxConcurrency`: leave at the default.

Dataset row: `type`, `jobId`, `title`, `companyName`, `companyWebsite`, `companySize`, `category`, `seniority[]`, `locations[]` (for example "Warsaw, Poland", "Remote, Poland"), `remote`, `hybridDescription`, `salaryMinimum`, `salaryMaximum`, `salaryCurrency`, `salaryPeriod` (first contract only), `salaryContracts[]` (`employmentType`, `minimum`, `maximum`, `currency`, `period`, `paidHoliday`; every published contract), `primaryTechnology`, `mustHaveSkills[]`, `niceToHaveSkills[]`, `languages[]`, `description`, `requirements`, `dailyTasks[]`, `benefits[]`, `officePerks[]`, `recruitmentProcess[]`, `onlineInterview`, `applyType`, `postedAt` (published or renewed), `expiresAt`, `jobUrl`, `apiUrl`, `scrapedAt`. Use `salaryContracts` to compare contract types; the `employmentType` values are not documented, so show them as given.

---

## JustJoin.it, Poland IT: `justjoin-it-scraper`

JustJoin.it listing pages (search, category, city) or single offers; each offer page is opened. The Actor has no search box: you choose pages by URL, and `keyword` filters what those pages hold.

Input:
```json
{"startUrls": [{"url": "https://justjoin.it/job-offers/warszawa/python"}], "maxResults": 30}
```
- `startUrls`: `{"url": "..."}` items. **Default: the all-locations page.** URL forms confirmed on the live site on 2026-12-17: city `https://justjoin.it/job-offers/<city>` (`warszawa`, `krakow`, `wroclaw`, `poznan`, ...), city and category `https://justjoin.it/job-offers/<city>/<category>`, category `https://justjoin.it/job-offers/all-locations/<category>` (`python`, `java`, `javascript`, `data`, `devops`, `testing`, `security`, `pm`, `ai`, `analytics`, `admin`, `erp`, `crm`, `architecture`, `low-code` were seen), remote `https://justjoin.it/job-offers/remote`. Single offers: `https://justjoin.it/job-offer/<slug>`.
- Each listing URL yields **about 50 jobs, from its first page only**. For more, add more specific URLs (one per city or category).
- `keyword`: case-insensitive filter over title, company, description, skills and location of the collected jobs; it does not search the site.
- `maxResults`: 1 to 1,000, default 10, across all URLs. `maxConcurrency`, `maxRequestRetries`: leave at the defaults.

Dataset row: `jobId`, `title`, `company`, `companyUrl`, `companyLogoUrl`, `companySize`, `city`, `street`, `country`, `latitude`, `longitude`, `workplaceType` (`remote`, `hybrid`, `office`), `remoteInterview`, `experienceLevel`, `category`, `employmentTypes[]` (`type`, `currency` in lower case, `from`, `to`, `unit`, `gross`; one object per contract type, empty when pay is not published), `requiredSkills[]`, `niceToHaveSkills[]`, `description` (full), `publishedAt`, `validThrough`, `applyUrl` (null when applying on JustJoin.it), `jobUrl`, `sourceUrl`, `scrapedAt`. Show the `gross` flag as given (the Actor's B2B example has `gross: false`); do not explain it beyond what the row says.

On a live run on 2026-12-17 one Warsaw offer came back with `employmentTypes`, `requiredSkills` and `niceToHaveSkills` empty and `workplaceType`, `experienceLevel` and `category` null, although its description stated a B2B hourly rate and fully remote work. When these fields are empty, say that pay, skills and work mode are not in the structured data. You may quote pay or work mode from `description` as the posting's own text, marked "from the description", but leave such rows out of pay figures and skill counts.

---

## Djinni, tech jobs (remote and city-based): `djinni-co-jobs-scraper`

Djinni.co tech job listings, remote and city-based (the Actor's examples are Ukraine, Poland, Kyiv and Lviv), by keyword, country, city or saved search URL, with detail pages opened by default.

Input:
```json
{"searchQueries": ["python developer"], "countries": ["Ukraine"], "maxResults": 20}
```
- `searchQueries`: Djinni keyword searches, one per entry. **When both `searchQueries` and `startUrls` are empty the Actor searches "software engineer".** Ignored when `startUrls` are given.
- `anyWords`, `excludeWords`: Djinni's advanced-search "any of these words" and "exclude" strings.
- `countries`: English country names ("Ukraine", "Poland") or 3-letter codes ("POL"); empty is worldwide. `cities`: Djinni city names ("Kyiv", "Lviv").
- `filters`: extra Djinni query parameters as an object. Only two are documented: `{"employment": "remote"}` and `{"exp_level": "3y"}`. Other parameter names were not confirmed (the live site refused automated reading), so do not invent them.
- `startUrls`: plain strings of Djinni search URLs starting `https://djinni.co/jobs/`, when the user pastes one.
- `maxResults`: 1 to 200, default 20, across searches. `maxPages`: 1 to 20, default 3. `includeDetails` (default true). `maxRequestRetries`: leave at the default.

Dataset row: `jobId`, `title`, `company`, `companyUrl`, `location`, `remote`, `employmentType`, `experience`, `englishLevel`, `category`, `salary` (text), `salaryMin`, `salaryMax` (no currency or period field: read them from `salary`), `description` (full or shortened), `publishedAt`, `jobUrl`, `searchQuery`, `scrapedAt`, `status` (`success`, or `partial` for a search-card row without detail data), `error`. No skills field.

---

## Naukri, India: `naukri-jobs-scraper`

Naukri.com listings for 1 to 20 keyword and location searches in one run, deduplicated across searches, with pay normalized to yearly INR, experience range, skills and the employer's rating.

Input:
```json
{"searches": [{"keyword": "data engineer", "location": "bangalore"}], "freshnessDays": 15, "maxResults": 25, "responseFormat": "concise"}
```
- `searches`: 1 to 20 `{"keyword": "...", "location": "<Indian city or region; empty for all India>"}`. **Default "software engineer" in "bangalore".**
- `maxResults`: 1 to 1,000, default 50, across all searches. At about USD 0.01 a job, this is the main cost cap.
- `freshnessDays`: 0 to 30, **default 7** (0 disables). Send it explicitly.
- `experienceMin`, `experienceMax`: years, 0 to 50 (overlap match; jobs without disclosed experience are kept).
- `salaryMinLakhs`: 0 to 200, in lakhs a year (10 = INR 10 LPA); jobs without disclosed pay are kept.
- `workMode`: `any` (default), `remote`, `hybrid`, `office`.
- `sortBy`: `relevance` (default) or `date`.
- `responseFormat`: `detailed` (default; description up to 1,500 characters) or `concise` (description null). Use `concise` unless the user wants descriptions.

Dataset row: `jobId`, `title`, `companyName`, `companyUrl`, `companyLogoUrl`, `locations[]`, `workMode`, `jobType`, `experienceText`, `experienceMin`, `experienceMax`, `salaryText` ("12-18 Lacs P.A."), `salaryMinInr`, `salaryMaxInr` (yearly INR), `salaryCurrency`, `skills[]`, `description`, `postedAt`, `postedDateRelative`, `vacancyCount`, `companyRating`, `companyReviewsCount`, `ambitionBoxUrl`, `jobUrl`, `searchQuery` and `searchLocation` (the first search that found the job), `sourcePage`, `scrapedAt`. No apply link. Default memory is not documented; a live run on 2026-12-17 ran at 1 GB, so a run charges one start event.

---

## Wuzzuf, Egypt: `wuzzuf-jobs-scraper`

Wuzzuf job search (English or Arabic terms) for Egypt and the wider region, with skills, categories, career level and the published pay range.

Input:
```json
{"query": "accountant", "location": "Cairo", "maxJobs": 20, "maxPages": 2, "includeDetails": false}
```
- `query`: one search per run, English or Arabic. **Default "software engineer"**; an explicit `""` returns recent jobs.
- `location`: text matched against each job's area, city and country after the pages are read; a rare place can return fewer jobs (the `OUTPUT` record then warns). Raise `maxPages` for a narrow place.
- `maxJobs`: 1 to 100, default 10. `maxPages`: 1 to 10, default 2 (up to 50 jobs a page).
- `includeDetails` (default false): adds `description` and `requirements` with no extra page visits.

Dataset row: `jobId`, `jobUuid`, `title`, `company` (null when confidential), `location`, `city`, `country`, `workplace` (On-site, Hybrid, Remote), `employmentType`, `careerLevel`, `experienceYearsMin`, `experienceYearsMax`, `vacancies`, `salaryMin`, `salaryMax`, `salaryCurrency` (for example "EGP"), `salaryPeriod` (for example "Per Month"), `categories[]`, `skills[]`, `postedAt`, `expiresAt`, `description`, `requirements`, `jobUrl`, `searchUrl`, `searchRank`, `scrapedAt`. Key-value record `OUTPUT` explains an empty or short run. On a live run on 2026-12-17 Wuzzuf answered the Actor's job requests with a challenge (HTTP 403): the run ended `SUCCEEDED` with a status message starting "Blocked", `OUTPUT` `status: "blocked"`, 0 jobs and only the start fee charged. When that happens, say the site refused the request, that only the start fee was charged, and offer to try again later or another source; do not retry on your own.

---

## We Work Remotely, remote jobs: `we-work-remotely-jobs-scraper`

We Work Remotely RSS feeds (main feed and category feeds, up to 10 a run), filtered before writing, so filtered-out jobs are not billed. Only the jobs currently in the feeds are available (no history).

Input:
```json
{"feedUrls": ["https://weworkremotely.com/categories/remote-programming-jobs.rss"], "searchTerms": ["python"], "postedWithinDays": 14, "maxResults": 25, "includeDescriptionHtml": false}
```
- `feedUrls`: required, 1 to 10 URLs matching `https://weworkremotely.com/...rss`. The category feed above was confirmed on the live site on 2026-12-17; the main feed is `https://weworkremotely.com/remote-jobs.rss` per the Actor's own description. Other category feed URLs were not confirmed: when unsure, use the main feed and filter with `categories` or `searchTerms`.
- `searchTerms`: keeps a job when any term appears in title, company, location, category, skills or description.
- `categories`: exact feed category names, case-insensitive ("Full-Stack Programming", "Back-End Programming", "Sales and Marketing"). A near-miss name returns nothing.
- `regions`: phrase match on the job's `region`, `country` or `state` (for example "Anywhere in the World").
- `employmentTypes`: exact feed types ("Full-Time", "Contract"). `skills`: feed skill labels; jobs with no skills drop out once set.
- `postedWithinDays`: 1 to 365; omit for the whole current feed.
- `maxResults`: 1 to 1,000; **an API call that omits it uses 100.** Always send it.
- `includeDescriptionHtml` (default true): send `false` for smaller rows. `maxRequestRetries`: leave at the default.

Dataset row: `jobId`, `title`, `company`, `region` (remote eligibility, for example "Anywhere in the World"), `country`, `state`, `skills[]`, `category`, `employmentType`, `headquarters`, `companyWebsite`, `descriptionText` (full, without the apply paragraph), `descriptionHtml`, `postedAt`, `expiresAt`, `isExpired`, `logoUrl`, `jobUrl`, `sourceFeedUrl`, `scrapedAt`. No pay field and no apply-link field: show `jobUrl`.

---

## Jobspresso, remote jobs: `jobspresso-remote-jobs-scraper`

Jobspresso.co remote job listings by keyword, remote-eligibility region and category, with each job page opened for the full description, pay text and apply link. About eight times the price per job of the RSS-based remote sources.

Input:
```json
{"searchQueries": ["product designer"], "locations": ["Europe"], "maxResults": 15, "maxPages": 1}
```
- `searchQueries`: keywords (title, skill or company), each searched once per location. Default `[""]`, all jobs.
- `locations`: remote-eligibility regions ("United States", "Canada", "Europe"); default `[""]`, all.
- `jobTypes`: Jobspresso categories `ai-data`, `designer`, `developer`, `marketing`, `various`, `product-mgmt`, `sales`, `support`, `writing`; all nine by default. The live site shows more category labels than these nine, so prefer keywords and leave `jobTypes` at its default.
- `employmentTypes`: `full-time`, `part-time`, `contract`, `freelance`, `internship`.
- `startUrls`: plain strings of Jobspresso archive URLs (`https://jobspresso.co/jobs/?search_keywords=python&search_location=Canada`); when given, `searchQueries` and `locations` are ignored.
- `maxResults`: 1 to 200, default 20, across all searches. `maxPages`: 1 to 20, default 3, per keyword and location (20 jobs a page).
- `includeDetails` (default true): description, company website, pay text, apply link and employment types. Same price either way.

Dataset row: `jobId`, `title`, `company`, `companyTagline`, `companyWebsite`, `location` (remote eligibility), `remote`, `jobTypes[]`, `employmentTypes[]`, `postedAt`, `description`, `salary` (text, when published), `applicationUrl`, `jobUrl`, `logoUrl`, `source`, `searchQuery`, `scrapedAt`. No date filter.

---

## Working Nomads, newest remote jobs: `working-nomads-scraper`

The public Working Nomads jobs feed, which holds only about 40 of the most recent remote jobs; filters run on that feed. Useful as a cheap "what is new" source, not for depth.

Input:
```json
{"searchQueries": ["typescript"], "maxResults": 20}
```
- `searchQueries`: keeps a job when title, company, category, location, tags or description contain any term.
- `locations`: substring match on the feed's location text ("Worldwide", "Europe", "United States").
- `categories`: Working Nomads category names ("Development", "Design", "Marketing", "Customer Success"). `tags`: job tags ("python", "sales", "SEO"). Matching rules are not documented.
- `maxResults`: 1 to 50, **default 50, which is the whole feed.** Always send it.
- `startUrls`: leave empty (only the feed URL is accepted). `includeDescriptionHtml` (default false), `maxRequestRetries`: leave at the defaults.
- The Actor refuses to start when `callOptions.maxTotalChargeUsd` is below USD 1.00 (error "Maximum cost per run is less than the allowed minimum of $1.00"). Leave `maxTotalChargeUsd` out for this Actor or send at least 1.00; `maxResults` bounds the cost, and the whole feed (about 40 jobs) costs about USD 0.11.

Dataset row: `jobId`, `title`, `company`, `category`, `tags[]`, `location` (eligibility text, can be long), `publishedAt`, `description`, `descriptionHtml`, `jobUrl`, `sourceApiUrl`, `scrapedAt`. No pay, employment type or apply link.
