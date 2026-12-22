---
name: job-search
description: Search open jobs by role, place and remote across job boards - Dice and Glassdoor (US), StepStone (Germany, Austria, Belgium), Werk.nl, InfoJobs (Spain), No Fluff Jobs and JustJoin.it (Poland, Central Europe), Djinni, Naukri (India), Wuzzuf (Egypt), We Work Remotely, Jobspresso and Working Nomads - through paid Apify Actors published by this plugin's author (about USD 0.03 to 0.13 for 25 jobs on most boards, billed to the user's Apify account; the skill shows the cost and waits for a yes before the first run). Use when the user asks "find jobs", "data engineer jobs in Berlin", "remote Python jobs", "who is hiring product managers in London", "jobs in Bangalore for 3 years experience", "Dice", "Glassdoor jobs", "StepStone", "Naukri", "Djinni", "No Fluff Jobs", "remote jobs open to Europe", or wants job listings with pay, company, location, work mode and link.
---

# Job search

You find open jobs by running FuelMyAgent's job board Actors on Apify through the **job-market-data** MCP server (some apps call it a connector). Each Actor is a tool on that server whose name contains the Actor slug, for example `muhammadafzal--dice-jobs-scraper`; depending on the app, the tool name may carry a server prefix, use underscores in place of hyphens, or be shortened with a suffix, so match on the start of the slug. The server also exposes `get-actor-run`, `get-dataset-items` and `get-key-value-store-record`, which you need to collect results.

The Actors are published on Apify Store by this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`), who is paid for every run. Each run is billed to the user's own Apify account. The user can also search every job board by hand on its own site, without Apify.

Read before the first call in a conversation: `references/source-routing.md` (which Actor for which country and need), `references/job-board-contracts.md` (exact inputs and outputs), `references/price-table.md` (the only price list), `references/job-schema.md` (columns, pay, deduplication, CSV) and `references/data-rules.md` (people in the data, pay figures, fair use).

## Steps

1. **Pin down the request.** You need a role (title, skill or keyword), a place (city, region or country) or "remote", and a count. Infer what you can: "senior React jobs in Warsaw, remote is fine" is a role, a seniority, a city and a work mode; the default count is 25. Ask only when the role or the place is missing, or the place is ambiguous. Note filters: work mode, employment type, seniority or years of experience, minimum pay, posted within N days, company to include or exclude.

2. **Route** with `references/source-routing.md`. Use the first matching row for the country and the need; add a second source only when it adds something the user asked for (more volume, pay data, remote jobs open to their country). For a country with no source, say so and offer the Glassdoor test or remote boards as the routing file describes. Never send a request to another country's board.

3. **Build the input** from the contract. Send the role, the place where the Actor takes one, and the cap every time: every Actor runs a billed sample search ("software engineer" in New York, Bangalore or Spain, the whole Polish market) when its search field is left out. Put filters into the input where the Actor takes them (Dice, Glassdoor, StepStone, Werk.nl, No Fluff Jobs, Naukri, We Work Remotely, Jobspresso); for the rest, filter the rows afterwards, so raise the cap a little (about 1.5 times). Build JustJoin.it URLs from the patterns in the contract. Keep StepStone's cap per query and per location in mind.

4. **Estimate the cost** with `references/price-table.md`: runs × start fee + jobs × price per job.

5. **Ask before the first paid run.** Before the first run in a conversation, however small, tell the user in one short message which Actor you will run, that it is a paid Actor published by this plugin's author on Apify and billed to their Apify account, and the estimate, for example: "This runs Dice Jobs Scraper, a paid Actor published by this plugin's author on Apify: about USD 0.06 for 25 data engineer jobs in Austin, TX, billed to your Apify account. Go ahead?" Wait for a yes. A request for jobs ("find me data engineer jobs") is not a yes. If the user declines, do not run anything. After a yes, ask again before any run estimated above USD 0.50, before any StepStone run over 25 jobs or Jobspresso run over 10, and before anything above an amount the user approved. For more than 100 jobs, suggest a 25-job sample first.

6. **Run the Actor.** Call the tool with the input from the contract; never add fields the contract does not list. Start at most 3 runs at a time.

7. **Wait for every run to finish.** A tool response with status `RUNNING` or `READY` is not a result. Call `get-actor-run` with the `runId` and `waitSecs: 45`, repeat until the status is `SUCCEEDED`, `FAILED`, `ABORTED` or `TIMED-OUT`, up to 10 times. Never report a run as done while it is still running, and never invent jobs.

8. **Fetch the results**, whatever the status: `get-dataset-items` with the run's default `datasetId` and `limit` equal to the rows the run could write (the cap; for StepStone the cap × queries × locations), and the key-value record where the contract names one (`SUMMARY` for Greenhouse, `OUTPUT` for Wuzzuf). A run can succeed with fewer jobs than requested: the board had fewer, a filter applied after reading dropped them, or the user's maximum cost per run was reached. Say which.

9. **Normalize, filter and deduplicate** with `references/job-schema.md`. Drop Werk.nl contact fields before anything else. Apply the user's filters to every source, drop rows outside the place or role, keep StepStone `matchType: "main"` rows unless the user wants broader matches, merge duplicates across sources, and count what was removed.

10. **Answer** as below, then offer the natural next step: the pay range and demand for this role (`salary-research` skill), a closer look at one employer (`company-hiring-check` skill), a saved digest that shows only new jobs next time (`job-alert-digest` skill), or a CSV.

## Answer format

One table: Title, Company, Location, Work mode, Pay, Type, Level, Posted, Source, Link (columns in `references/job-schema.md`; leave out columns that are empty for every row). Most recent first unless the user asked otherwise. Show the first 25 rows in chat and say how many more are in the CSV.

Then one line: "Apify cost: about USD X for N jobs in M runs, billed to your Apify account." Work it out from `references/price-table.md`. Never quote the usage or cost figures in a run response: they are Apify's internal platform usage, not the billed price.

Rules:
- Show pay as the source gives it, with currency and period, and say when it is the site's estimate (Glassdoor ranges, StepStone `salaryIsEstimate: true`). Never fill in pay, location, seniority or a date the row does not have.
- Translate site-language labels (Vast, Bruto/año, Vaste werklocatie) into English and keep the original when it matters.
- No contact people anywhere in the answer (see `references/data-rules.md`). The apply link or the job page is how the user applies.
- Postings may already be filled: say once that the user should check the posting before applying.

## When things go wrong

- The job-market-data server is not connected or a tool call returns an authorization error: the user signs in to Apify (a free account works) for this skill group with `hermes mcp login job-market-data` in a terminal, then retries. If they switched the group off, `hermes mcp enable job-market-data` turns it back on; do not turn it on for them.
- A tool named in the contract is missing from the server: the connection is older than the Actor list. Ask the user to disconnect and reconnect the job-market-data server.
- The rows are "software engineer" jobs in New York, Bangalore or Spain, or Polish jobs the user did not ask for: the search field was missing and the Actor used its default. Say so, do not present those rows as the answer, and rerun with the corrected input only after the user agrees, since the rows were charged.
- Glassdoor rows are from another place: Glassdoor could not resolve the location and searched without one. Say so and ask for a clearer place name ("Austin, TX", "Manchester, England").
- JustJoin.it, Wuzzuf, We Work Remotely or Working Nomads return fewer jobs than asked: their filters run on what was read. Offer more specific URLs (JustJoin.it), more pages (Wuzzuf), the main feed (We Work Remotely) or another source.
- The run reports a charge limit or "maximum cost per run": the user's Apify spending limit stopped it. Report the jobs delivered and suggest raising the limit in Apify Console or a smaller run.
- The call is refused with "Maximum cost per run is less than the allowed minimum": a `maxTotalChargeUsd` in `callOptions` is below the Actor's minimum (USD 1.00 for Working Nomads). Nothing ran and nothing was charged; call again without it, keeping the result cap.
- The status message starts with "Blocked" or the summary record says `status: "blocked"`: the site refused the Actor's requests (seen on Wuzzuf). Say so, say that only the start fee and any rows delivered were charged, and offer another source or a later try; do not retry on your own.

## Approval and unattended runs

- Every call to the job-market-data server is a paid or account-level call. The package marks the server `untrusted`, so Hermes asks the user to approve each call. That prompt is separate from the yes this skill asks for: get the yes first, then make the call.
- **A call that needs approval cannot run unattended.** In a cron job, `hermes chat -q`, a gateway with no approver, or any other run where nobody can answer, Hermes refuses it. Do not retry it, look for another way to make it, or schedule it. Say that the run needs the user's approval in a live chat, and stop.
- If nobody is there to say yes, do not start a paid run, even when Hermes would let it through (a tool the user answered Always for, or approvals switched off).
