# Salary and demand method

How to turn job rows into pay figures and demand signals. Paths in this file are relative to the `salary-research` skill folder. Column mapping and pay normalization are in `../job-search/references/job-schema.md`; which source gives which kind of pay figure is in the "Pay data by region" table of `../job-search/references/source-routing.md`.

## Three kinds of pay figure, never mixed

| Kind | Sources | Label in answers |
|---|---|---|
| Published range | Dice, Ashby, Greenhouse, InfoJobs, No Fluff Jobs, JustJoin.it, Djinni, Naukri, Wuzzuf, Werk.nl and Jobspresso text, StepStone rows with `salaryIsEstimate: false` | "published by employers" |
| Site estimate | Glassdoor (`salaryMin`/`salaryMax` described as 10th and 90th percentile or estimated), StepStone rows with `salaryIsEstimate: true` | "Glassdoor estimate", "StepStone estimate" |
| Self-reported | Blind salary submissions | "self-reported on Blind" |

Compute each kind separately. Never put estimates or self-reported figures into a median of published ranges.

## Pay figures

1. Keep only rows with a pay figure of the kind you are summarizing, and say how many of all rows had one ("pay published on 38 of 100 postings").
2. Bring the rows to one currency and one period before any statistic. Keep the source's currency unless the user asks for a conversion (then give the rate and date). For a yearly view, annualize hourly at 2,080 hours, daily at 260 days and monthly at 12, and label it "annualized"; these factors are this plugin's convention. Naukri is already yearly INR; Ashby gives `salaryInterval`; Dice `salaryUnit`; Wuzzuf `salaryPeriod`; Glassdoor `salaryPeriod`; No Fluff Jobs and JustJoin.it give a period per contract; Djinni, StepStone, Werk.nl and Jobspresso give the period only in the text: read it from the text, and leave the row out when the text does not say.
3. Keep contract types apart where the source separates them (No Fluff Jobs `salaryContracts`, JustJoin.it `employmentTypes`): one set of figures per contract type, never an average across them. Keep hourly rates (Dice gives some pay by the hour) apart from yearly salaries unless the user wants them annualized together.
4. For each row take the midpoint of its range ((min + max) ÷ 2); with only one bound, use that bound and count such rows in the note.
5. Report: the number of rows used; the median midpoint; the middle half (25th to 75th percentile of midpoints) when there are at least 10 rows; and the lowest minimum and highest maximum seen. With fewer than 5 rows, list the ranges instead of a median and say the sample is too small.
6. Split by level when the rows carry one (Dice and Glassdoor titles, No Fluff Jobs `seniority`, JustJoin.it `experienceLevel`, Naukri experience years, Wuzzuf `careerLevel`, Blind level labels), with the same minimum counts per group.
7. Blind: aggregate `totalCompensation`, `baseSalary`, `bonus` and `equity` per level label, with counts; no single submission is shown (see `../job-search/references/data-rules.md`).

## Demand signals

The Actors return up to the cap you send, not the total number of jobs on the board. Never present a row count as the size of the market ("there are 100 data engineer jobs in Berlin"); say "in the 100 postings returned".

From the rows you can report:
- **Top employers**: companies with the most postings in the sample (staffing agencies marked as such when the row says so).
- **Work mode**: share remote, hybrid and on-site among rows that state it.
- **Level**: share by seniority or experience band among rows that state it.
- **Recency**: share posted in the last 7 and 30 days, from rows with a date.
- **Skills**: the share of postings listing each skill, from the skills fields in "Skills in demand" of `../job-search/references/source-routing.md`; top 10 to 15, with counts. For description-only sources, count whole-word matches of a skill list in full descriptions and say so.
- **Comparisons between places or roles**: only between runs of the same Actor with the same query wording, filters and cap, and only as shares within each sample.
- **Change over time**: only from saved digests or earlier reports of the same search (`job-alert-digest` skill).

## Caveats to state

- Published ranges show what employers advertised, often wide, and many postings show none; estimates and self-reported figures have their own biases. None of them is what a particular person will be offered.
- Samples come from one or two boards and are capped; they are indicative, not a survey.
- Dates: StepStone and Naukri may give relative dates, No Fluff Jobs `postedAt` can be a renewal date, Werk.nl has only an update date.
