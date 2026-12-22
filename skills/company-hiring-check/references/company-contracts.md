# Company Actor contracts

Inputs and outputs of the Actors that read one named company: its Greenhouse or Ashby job board, and its Blind company page. Read from each Actor's live input schema, dataset schema and listing on 2026-12-17; no run went through the plugin before release. Paths in this file are relative to the `company-hiring-check` skill folder. Prices are in `../job-search/references/price-table.md`; the tool naming, `callOptions` and result-fetching rules are those of `../job-search/references/job-board-contracts.md`. People in Blind's rows are governed by `../job-search/references/data-rules.md`.

## Finding a company's board

Greenhouse and Ashby host many companies' career pages. Neither Actor searches across companies: you must name the board.

- A careers link on `job-boards.greenhouse.io/<token>` or `job-boards.eu.greenhouse.io/<token>` (the forms the Actor documents) means Greenhouse, and `<token>` is the board (for example `https://job-boards.greenhouse.io/gitlab`, confirmed on the live site on 2026-12-17). For a link on another greenhouse.io address, send the token alone.
- A careers link on `jobs.ashbyhq.com/<name>` means Ashby, and `<name>` is the board.
- Ask the user for the careers page link when they do not know the board. If you can read web pages yourself, open the company's careers page and look for one of these links. If you cannot tell, say so instead of guessing: a wrong board name still costs the start fee. A company whose careers page is on another system (or redirects a Greenhouse board to its own site, which the Greenhouse Actor does not support) is not covered by these two Actors: offer a keyword search with the company name on the job boards instead (`job-search` skill).
- Greenhouse publishes a free public JSON list of a board's jobs at `https://boards-api.greenhouse.io/v1/boards/<token>/jobs` (confirmed for `gitlab`). If you can fetch web pages, it is a free way to confirm a token before a paid run.

---

## Greenhouse job boards: `greenhouse-jobs-scraper`

The current public jobs of 1 to 20 named companies' Greenhouse boards, one row per job; with descriptions on, each job page is opened for the full description, company name and the employer's published pay ranges.

Input:
```json
{"boards": ["gitlab"], "keyword": "engineer", "location": "remote", "maxItems": 50, "includeDescription": true}
```
- `boards`: board tokens (`gitlab`) or HTTPS board URLs, 1 to 20. **Default ["anthropic"]**, so always send it. Single job URLs and boards that redirect to a company's own careers site are not supported.
- `maxItems`: 1 to 5,000, default 20; unique jobs saved and charged across all boards. With descriptions on, a run is limited to about 240 jobs (250 requests and 4 minutes), and Greenhouse may refuse requests after about 125 jobs.
- `includeDescription` (default true): needed for `companyName`, `location`, `department`, dates, descriptions and `salaryRanges`. Turn it off only for a quick count of a large board (titles and links only, up to 5,000 jobs): `companyName`, `location`, `department` and the dates then come back null, so the `location` and `department` filters and any grouping by them do not work in that mode.
- `keyword`: case-insensitive match on the **title only**. `location`: case-insensitive substring of the location text (`remote`, `London`). `department`: substring of the department. Empty keeps all.
- `maxPagesPerBoard`: 1 to 100, default 20 (up to 50 jobs a page).

Dataset row: `jobId`, `boardToken`, `title`, `url`, `source`, `scrapedAt`, `companyName`, `location`, `department`, `updatedAt`, `publishedAt`, `requisitionId`, `descriptionHtml`, `descriptionText`, `salaryRanges[]` (the employer's published ranges; empty when there are none and never inferred). On a live run on 2026-12-17 each range had `title` (for example "United States Salary Range"), `description` (HTML with the employer's notes, for example that the range is base salary for residents of one country), `min` and `max` as formatted text with the currency symbol (for example "$115,200") and `currency_type` (for example "USD"). There is no period field: take the period from `title` or `description`, and say so when neither states it. Other boards may use other keys, so show any you find as they come. No remote flag (use the location text), no apply-link field (show the job `url`), no employment type. Key-value record `SUMMARY`: counts, request attempts, warnings and charged jobs; jobs whose page failed are skipped, not charged, and listed there.

---

## Ashby job boards: `ashby-jobs-api`

Public postings of 1 to 50 named companies' Ashby boards, from Ashby's posting API, with structured pay where the employer discloses it.

Input:
```json
{"jobBoards": ["https://jobs.ashbyhq.com/Ashby"], "keyword": "engineer", "remoteOnly": false, "includeCompensation": true, "maxResults": 50}
```
- `jobBoards`: board names (`Ashby`) or `https://jobs.ashbyhq.com/<name>` URLs, 1 to 50. **Default ["Ashby"]**, so always send it. Not single job URLs.
- `maxResults`: 1 to 10,000, **default 100**, across boards; deduplicated by job ID.
- `keyword`: case-insensitive phrase in title, department, team, location or description (broad: "engineer" also matches descriptions that mention engineers).
- `locations`, `departments`, `teams`: lists of case-insensitive substrings.
- `employmentTypes`: free strings such as `FullTime`, `PartTime`, `Contract`, `Intern`, `Temporary`. `workplaceTypes`: `Remote`, `Hybrid`, `OnSite`. `remoteOnly` (default false): Ashby's remote mark.
- `publishedAfter`: an ISO date such as `2026-12-01`, not a relative date.
- `includeCompensation` (default true). `includeDescriptionHtml` (default false). `maxConcurrency`: leave at the default.
- Unknown input fields are rejected.

Dataset row: `jobId`, `jobBoard` (the board name; there is no company display-name field, so use the name the user gave), `title`, `department`, `team`, `employmentType`, `location`, `secondaryLocations[]`, `city`, `region`, `country`, `isRemote`, `workplaceType`, `publishedAt`, `jobUrl`, `applyUrl`, `descriptionPlain`, `descriptionHtml`, `compensationSummary` (the published text, for example "$150K – $190K • Offers Equity"), `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryInterval` (for example "1 YEAR"), `source`, `scrapedAt`. `salaryMin` and `salaryMax` come from the first pay component only; when `compensationSummary` shows several tiers or extra components, quote the summary.

---

## Blind company pages: `blind-by-guidepoint-scraper`

Public Blind (teamblind.com) company pages without login: the company profile with its overall rating, employee reviews, company discussions and recent salary submissions for one country. Every record costs the same, about 15 times a job row, so keep caps small.

Input (the plugin's default, company figures only):
```json
{"companyNames": ["Google"], "sections": ["profile"], "maxResults": 1}
```
- `companyNames`: Blind company names or URL aliases. **Default ["Microsoft"]**, so always send it. The alias is the one in the company's Blind URL: capitalised, with hyphens for spaces (`/company/Google`, `/company/Marvell-Semiconductor`, seen on the live site on 2026-12-17). It is not a keyword search.
- `sections`: any of `profile` (company figures), `reviews` (employee reviews), `posts` (company discussions), `salaries` (recent salary submissions). **Default ["reviews"].** This plugin uses `profile`, `reviews` and `salaries` only; it never requests `posts` (see `../job-search/references/data-rules.md`).
- `salaryCountrySlug`: Blind's country slug for the salary page, default `united-states` (for example `canada`); not free text.
- `maxResults`: 1 to 1,000, **default 50 (about USD 1.55)**; records across all companies and sections. Each company section reads one public page, so a large cap is not reached; the page size is not documented.
- `startUrls`: exact public `https://www.teamblind.com/company/...` pages, when the user pastes one. Send `companyNames` with the alias from that link as well: how the two inputs combine is not documented, and without `companyNames` the Microsoft default may also run and bill. Check the rows' `companyName`. `maxConcurrency`: leave at the default.
- Unknown input fields are rejected.

Dataset row (one schema for every record, with `recordType` `company`, `review`, `post` or `salary`): `recordType`, `id`, `sourceUrl`, `scrapedAt`, `companyName`, `companyAlias`, `title`, `content`, `itemUrl`, `authorAlias`, `authorCompany`, `jobTitle`, `location`, `countryCode`, `createdAt`, `overallRating`, `careerRating`, `workLifeBalanceRating`, `compensationRating`, `cultureRating`, `managementRating`, `pros`, `cons`, `helpfulCount`, `likeCount`, `commentCount`, `viewCount`, `totalCompensation`, `baseSalary`, `bonus`, `equity` (annual figures "in page currency"; there is no currency field), `salaryMetadata[]` (level, years of experience, location and work-mode labels of one submission), `companyWebsite`, `industry`, `employeeSize`, `foundedYear`, `reviewCount`, `logoUrl`.

How to use the rows:
- **`company` row**: `overallRating`, `reviewCount`, `industry`, `employeeSize`, `foundedYear`, `companyWebsite`. On a live run on 2026-12-17 the category ratings were null on this row; only `overallRating` and `reviewCount` carried ratings. `foundedYear` is text.
- **`review` rows**: use `overallRating` and the category ratings to give averages with the count, and `pros`/`cons` for a few short themes. Never show `authorAlias`, `authorCompany`, the reviewer's `jobTitle` or `location`, or `itemUrl`, and never quote a review at length.
- **`salary` rows**: aggregate `totalCompensation` (and base, bonus, equity) into a range and median per level label, with the count and the country slug. The rows carry no currency: label the figures "in the currency of Blind's <country> salary page (not stated in the data)". Never list single submissions with their labels.
- `post` rows are not requested by this plugin.
