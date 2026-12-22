---
name: company-hiring-check
description: Check what a named company is hiring for - every open role on its Greenhouse or Ashby careers board with departments, locations, posting dates and published pay ranges - plus its employer rating, size and industry from Glassdoor and Blind and, on request, short themes from Blind employee reviews and aggregated self-reported pay, through paid Apify Actors published by this plugin's author (about USD 0.12 to 0.14 for a board of up to 50 jobs plus the Blind rating, billed to the user's Apify account; the skill shows the cost and waits for a yes before the first run). Use when the user asks "is Stripe hiring", "open roles at GitLab", "what is Ramp hiring for", "which teams are growing at", "does this company post salaries", "what do employees say about working at", "Glassdoor rating of", "Blind reviews", "company hiring check", or wants a company's job board, hiring by department and location, or employer sentiment. Company data only; it never looks up individual employees or recruiters.
---

# Company hiring check

You look at one company as an employer: what it is hiring for and how it rates, with FuelMyAgent's Actors on Apify through the **job-market-data** MCP server. Tool names contain the Actor slug (`muhammadafzal--greenhouse-jobs-scraper`), possibly with a server prefix, underscores in place of hyphens, or a shortened suffix. The server also exposes `get-actor-run`, `get-dataset-items` and `get-key-value-store-record`.

The Actors are published on Apify Store by this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`), who is paid for every run. Each run is billed to the user's own Apify account. The user can also open the company's careers page, Glassdoor or Blind by hand, without Apify.

Read before the first call: `references/company-contracts.md` (Greenhouse, Ashby and Blind inputs and outputs, and how to find a company's board), `../job-search/references/price-table.md`, `../job-search/references/source-routing.md` (the "Company hiring checks" table), `../job-search/references/job-board-contracts.md` (Glassdoor and the boards used for a keyword search) and `../job-search/references/data-rules.md`.

## Steps

1. **Pin down the company and the question.** You need the company name and, ideally, its careers page link. Note what the user wants: all open roles, roles in a department, team, location or seniority, whether it publishes pay, its employer rating, or what employees say. If the user names a person (a recruiter, a hiring manager, an employee), say the plugin does not look up individuals and continue with the company.

2. **Find the board.** Follow "Finding a company's board" in `references/company-contracts.md`: a `job-boards.greenhouse.io/<token>` link means the Greenhouse Actor, a `jobs.ashbyhq.com/<name>` link means the Ashby Actor. If the board is unknown, ask for the careers page link, or read the careers page yourself if you can. If the company uses another system, offer a keyword search with the company name on the job boards for its country (`job-search` skill), keeping only rows whose company matches, and say this shows only roles it posts on those boards.

3. **Plan the runs.** A standard check is:
   - the company's Greenhouse or Ashby board, up to 50 jobs (all of them when the user wants the full picture and the board is larger; a Greenhouse board with descriptions on stops at about 240 jobs);
   - the Blind company figures (`sections: ["profile"]`, `maxResults: 1`).
   Add on request: a Glassdoor search with the company name as keyword (5 to 10 jobs) for its Glassdoor rating, size, industry and headquarters; up to 10 Blind reviews for themes; Blind salary submissions for one country (aggregated); Naukri for an Indian employer's rating.

4. **Estimate and ask once for the plan.** Work out each run from the price table and add them up. Show the plan as a short list (Actor, input, estimate) with the total, say these are paid Actors published by this plugin's author on Apify and billed to the user's Apify account, and wait for a yes, for example: "A hiring check of GitLab runs two paid Actors published by this plugin's author on Apify: its Greenhouse board, up to 50 jobs, about USD 0.11, and its Blind rating, about USD 0.04. Total about USD 0.14, billed to your Apify account. Go ahead?" A request for a company check is not a yes. Ask again before any single run above USD 0.50 and before anything above the approved amount; Blind costs about USD 0.03 a record, so say so before more than 10 reviews or salary rows.

5. **Run** with inputs from the contracts: always send the board, the company name or alias, and the cap, because every one of these Actors has a billed default company (Anthropic, Ashby, Microsoft). Start at most 3 runs at a time.

6. **Wait and fetch**: `get-actor-run` with `waitSecs: 45` until each run reaches `SUCCEEDED`, `FAILED`, `ABORTED` or `TIMED-OUT` (up to 10 times), then `get-dataset-items`, and the Greenhouse `SUMMARY` record. Never report a check as done while its run is still running, and never invent rows.

7. **Check the match.** Make sure the Glassdoor rows' `companyName` and the Blind `companyName` are the company asked about (a keyword search can return other employers that mention the name). Leave out rows of other companies and say so.

8. **Write the answer** as below. For a file, or several companies, write the file yourself in the same layout, in the working folder.

## Answer format

```
## <Company>: hiring check (<date>)

Open roles: <n> on its <Greenhouse | Ashby> board (<link>)
By department: <Engineering 23, Sales 9, ...>    By location: <Remote 12, London 8, ...>
Work mode: <Remote n, Hybrid n, On-site n, not stated n>   (Ashby; for Greenhouse from the location text)
Posted in the last 30 days: <n>   Oldest open posting: <date>
Published pay: <n of N postings show a range>; for example <title: range as published>

| Title | Department | Location | Posted | Pay (published) | Link |

Employer ratings: Glassdoor <x.x> (from job listings) · Blind <x.x> from <n> reviews
<Size, industry, headquarters, from Glassdoor or Blind>

What employees say (Blind, <n> reviews read): <3 to 5 short themes with counts, for example "pay rated well (7 of 10)">
Self-reported pay (Blind, <country>, <n> submissions): <median and range per level label>
```

Then: "Apify cost: about USD X for N records in M runs, billed to your Apify account." from the price table, never from a run's usage figures.

Rules:
- Count and group from the rows; never estimate how many people a company employs or hires from the posting count, and never call a company good or bad to work for.
- Pay: show the employer's published range as given (Ashby `compensationSummary`, Greenhouse `salaryRanges`), and say how many postings have none. Keep Blind pay separate and label it self-reported.
- Reviews: themes and counts only, no usernames, aliases, reviewer job titles or locations, no long quotes. Never request Blind `posts`.
- Say the board shows the company's current public postings on the run date; a posting can be closed already.

## When things go wrong

- The job-market-data server is not connected or returns an authorization error: the user signs in to Apify for this skill group with `hermes mcp login job-market-data` in a terminal, then retries. If they switched the group off, `hermes mcp enable job-market-data` turns it back on; do not turn it on for them.
- A board run returns no jobs: the token may be wrong, the board may redirect to the company's own site, or the company has no open roles. Say which is likely, do not guess another token, and ask the user for the careers page link.
- Rows from Anthropic's or Ashby's own board, or Microsoft on Blind: the company field was not sent and the Actor used its default. Leave those rows out and tell the user the run was charged.
- Greenhouse stops at about 125 to 240 jobs or lists skipped jobs in `SUMMARY`: Greenhouse limited the requests; skipped jobs were not charged. Report the count and offer a listings-only run (`includeDescription: false`) for the full count; that mode returns titles and links only, with no location, department or dates to group by.
- Blind returns no company row: the alias did not match. Ask the user for the company's Blind page link and pass it in `startUrls`, with `companyNames` set to the alias in that link: which input wins when both are sent is not documented, and leaving `companyNames` out runs the billed Microsoft default. Keep only rows whose `companyName` or `companyAlias` is the company asked for.

## Approval and unattended runs

- Every call to the job-market-data server is a paid or account-level call. The package marks the server `untrusted`, so Hermes asks the user to approve each call. That prompt is separate from the yes this skill asks for: get the yes first, then make the call.
- **A call that needs approval cannot run unattended.** In a cron job, `hermes chat -q`, a gateway with no approver, or any other run where nobody can answer, Hermes refuses it. Do not retry it, look for another way to make it, or schedule it. Say that the run needs the user's approval in a live chat, and stop.
- If nobody is there to say yes, do not start a paid run, even when Hermes would let it through (a tool the user answered Always for, or approvals switched off).
