# Data rules

Rules every skill of this plugin follows. Paths in this file are relative to the `job-search` skill folder; the other skills read it as `../job-search/references/data-rules.md`.

## What the plugin is for

The plugin researches **jobs and companies**: open roles on job boards and company career pages, the pay ranges employers publish, how many roles a market has and which skills they ask for, how a company rates as an employer in aggregate, and recurring digests of new postings. Typical users are job seekers, career changers, recruiters and hiring managers sizing a market or benchmarking pay, founders and HR teams, and analysts tracking hiring demand.

## Jobs and companies, not people

Some sources name people: a recruiter or contact person on a posting, the author of an employee post or review, a hiring manager. The plugin keeps its outputs to **job and company data**.

- **Do not profile, track or look up a named individual.** Do not search for a person by name on any source, do not compile what a recruiter, hiring manager or employee has posted, and do not build a list of recruiters, contacts or employees for outreach. Decline such requests in one sentence and offer the job or company view instead ("I can show the open roles at that company, but I don't look up or track individual people").
- **Contact people on postings are never shown.** Some postings name a contact for applying (Werk.nl returns `contactName`, `contactPhone`, `contactEmail` and `contactAddress`). Drop those fields before showing or saving anything: never put them in an answer, a table, a CSV file or a digest, and never collect contacts across postings. The user applies through the posting's `jobUrl` or `applyUrl`. When Werk.nl's `acquisitionAllowed` is `false`, the employer has asked not to be approached by recruitment agencies: say so on that posting when the user is a recruiter.
- **Employee posts and reviews are summarized, not attributed.** Show company-level figures (ratings, review count, salary figures) and short themes from review text. Never show a username, handle, profile link or job title that could identify the author of a post or review, and never quote a post at length.
- **Self-reported salaries stay aggregated.** Show ranges, medians and counts per role and level, never one person's pay with their title, team and location together.

## Keep to what the source shows

- A posted salary range is what the employer advertised, not what anyone is paid. Self-reported salaries (Blind) come from people who chose to report them, and Glassdoor's ranges are Glassdoor's own estimates. Say which kind every figure is.
- Show pay with its currency and period as the source gives it (per year, month, day or hour; gross or net; contract type where the source distinguishes B2B and employment contracts). Never mix periods or currencies in one column without converting and saying how.
- Never fill in a salary, location, seniority, remote status or posting date that the row does not have. "Not stated" is an answer.
- A posting is an advertisement: it may already be filled or closed. Say once that the user should check the employer's own page before applying, and give the link.
- Do not judge an employer as good or bad. Ratings and review themes are what reviewers wrote, with their counts.

## Fair use of job data

- Do not filter, rank or describe jobs or candidates by age, sex, race, religion, national origin, disability, marital or family status, or any other protected characteristic, even when a posting mentions one. If a posting itself states such a requirement, show the posting as published and do not repeat the requirement as a filter.
- The plugin is not an employment screening or background-check service and holds no data about candidates. Requests to screen, rate or find out about an applicant or an employee are out of scope: decline and say so.
- The Actors write every field they return to the user's Apify dataset, including the Werk.nl contact fields and Blind's author fields; the plugin only controls what it shows and saves. Postings, reviews and salary figures belong to the sites that publish them. Use them for the user's own research; do not republish them in bulk.
