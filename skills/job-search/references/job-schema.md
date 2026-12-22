# Job schema

How to turn the rows of different job sources into one table, remove duplicates and write a CSV. Paths in this file are relative to the `job-search` skill folder; the other skills read it as `../job-search/references/job-schema.md`. The source field names per Actor are in `references/job-board-contracts.md` and `../company-hiring-check/references/company-contracts.md`.

## Columns

| Column | What goes in it |
|---|---|
| Title | the job title as posted |
| Company | the employer's name as posted (for an agency posting, the agency, with "via agency" in Notes when the row says so) |
| Location | city and country as posted; for a remote job, "Remote" plus any region or time-zone restriction the row gives ("Remote, US only", "Remote, Europe") |
| Work mode | On-site, Hybrid, Remote or Not stated, only from a field or tag that says so |
| Pay | the published range with currency and period, for example "EUR 60,000-75,000 a year" or "PLN 18,000-24,000 a month (B2B)"; "Not stated" when the row has none |
| Type | full-time, part-time, contract, internship, as posted |
| Level | seniority or years of experience, as posted |
| Posted | the posting date as YYYY-MM-DD, or the source's relative text ("3 days ago") when that is all it gives |
| Skills | up to five skills or tags from the row |
| Source | the board or career page (Greenhouse, Ashby, Glassdoor, Dice, StepStone, ...) |
| Link | the posting's own URL |
| Notes | anything that matters: "salary estimated by the site", "via agency", "visa sponsorship mentioned", language of the posting |

Never show recruiter or contact names, emails or phones anywhere, including the table and the CSV (see `references/data-rules.md`).

## Normalizing pay

- Keep the source's currency. Convert only when the user asks, and then say the rate and date used.
- Keep the period. When the user wants one comparable figure, convert hourly to yearly at 2,080 hours, daily at 260 days and monthly at 12 months, label the result "annualized", and keep the original in Notes. These factors are this plugin's convention, not the source's.
- When the source separates contract types (No Fluff Jobs `salaryContracts`, JustJoin.it pay per contract type), keep them apart; do not average them.
- A figure the site estimated (marked as an estimate in the row) is labelled "estimate" and kept out of medians of published ranges unless the user asks.

## Deduplicating

The same job is often on several boards, and agencies repost employers' jobs. Two rows are the same job when:
1. they have the same posting URL or the same source job ID; or
2. the company (case and legal suffix ignored: Inc, LLC, Ltd, GmbH, Sp. z o.o., S.L.) and the title (case, punctuation and seniority words in brackets ignored) match, and the location matches or both are remote.

Keep the row with the most fields (pay, posted date, skills) and list the other sources in Notes ("also on Dice"). Say how many duplicates were merged. Do not merge rows of the same title at the same company in different cities: those are separate openings.

## Sorting and filtering

- Default sort: most recent first. Sort by pay only when the user asks, and put rows without pay last.
- Apply the user's filters to every source, including those whose Actor could not filter: work mode, minimum pay, level, posted within N days, keywords that must or must not appear in the title. Say how many rows a filter removed.
- Drop rows that are clearly outside the requested place or role (an Actor's search can be broad); say how many.

## CSV

One row per job with the columns above, UTF-8, comma-separated, a header row, dates as YYYY-MM-DD, pay split into `pay_min`, `pay_max`, `pay_currency`, `pay_period` plus `pay_text` for the original wording. File name: `<role>-<place>-jobs-<YYYY-MM-DD>.csv` in the working folder (or a downloadable file in chat apps).
