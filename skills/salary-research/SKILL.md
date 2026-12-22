---
name: salary-research
description: Research pay and hiring demand for a role in a city, country or remote - published salary ranges from job postings (Dice, InfoJobs, No Fluff Jobs, JustJoin.it, Djinni, Naukri, Wuzzuf, StepStone, Greenhouse and Ashby boards), Glassdoor and StepStone estimates, self-reported total compensation at named companies on Blind, and demand signals (top employers, skills asked for, remote share, seniority mix) - through paid Apify Actors published by this plugin's author (about USD 0.21 to 0.51 for 100 postings on most boards, billed to the user's Apify account; the skill shows the cost and waits for a yes before the first run). Use when the user asks "how much does a data engineer earn in Berlin", "salary range for product managers in London", "what do Python developers make in Warsaw on B2B", "is this offer fair", "salary benchmark", "which skills are most in demand for DevOps", "compare pay in Kraków and Wrocław", or wants pay benchmarks or hiring demand for a role.
---

# Salary research

You estimate pay ranges and hiring demand for a role from job postings and employee-reported data, with FuelMyAgent's Actors on Apify through the **job-market-data** MCP server. Tool names contain the Actor slug (`muhammadafzal--nofluffjobs-scraper`), possibly with a server prefix, underscores in place of hyphens, or a shortened suffix. The server also exposes `get-actor-run`, `get-dataset-items` and `get-key-value-store-record`.

The Actors are published on Apify Store by this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`), who is paid for every run. Each run is billed to the user's own Apify account. The user can also read the postings on each board's own site, without Apify.

Read before the first call: `references/salary-method.md` (how to compute and label pay and demand figures), `../job-search/references/source-routing.md` ("Pay data by region" and "Skills in demand"), `../job-search/references/job-board-contracts.md`, `../company-hiring-check/references/company-contracts.md` (Greenhouse, Ashby, Blind), `../job-search/references/price-table.md`, `../job-search/references/job-schema.md` and `../job-search/references/data-rules.md`.

## Steps

1. **Pin down the role, place and level.** You need a role (as people title it on job boards), a city, country or "remote", and ideally a level (junior, mid, senior, or years of experience) and a contract type where it matters (B2B or employment in Poland, contract or salaried in the US). Ask only for what is missing. If the user wants to know whether an offer is fair, ask for the offer's figure, currency and period, and compare it with the published range; do not ask about the user's age, gender or any other personal characteristic.

2. **Choose the sources** from "Pay data by region" in the routing file: one main source with published pay for the place, a second source when it adds pay data (Glassdoor estimates next to Dice, JustJoin.it next to No Fluff Jobs), and Blind salary submissions only when the user names companies. Say which kind of figure each source gives. A place with no pay source: say so and offer remote boards or a Glassdoor test as the routing file describes.

3. **Size the sample.** About 100 postings per source for a role and place gives enough rows with pay on most boards; 50 for a narrow role or a small city. Pay is published on only part of the postings, so more postings mean more pay figures. Send the filters that make the sample match the question (level, remote, contract type, posted within 30 days), and the search field and cap every time, because each Actor runs a billed sample search without them. To compare places on Dice or Naukri, run one search per place: searches batched in one run share one cap, so the later ones can come back short and their counts are not comparable.

4. **Estimate and ask before the first paid run.** Work out each run from the price table and add them up. Tell the user in one short message which Actors you will run, that they are paid Actors published by this plugin's author on Apify and billed to their Apify account, and the estimate, for example: "This runs No Fluff Jobs and JustJoin.it, paid Actors published by this plugin's author on Apify: 100 senior Python jobs in Poland on each, about USD 0.51 in total, billed to your Apify account. Go ahead?" Wait for a yes; a question about pay is not a yes. Ask again before any run above USD 0.50 and before anything above the approved amount. For Naukri (USD 0.01 a job) and StepStone (USD 0.02 a job), offer 50 postings first.

5. **Run, wait and fetch** as in the `job-search` skill: at most 3 runs at a time; `get-actor-run` with `waitSecs: 45` until a terminal status (up to 10 times); `get-dataset-items` with `limit` equal to the cap. Never report a run as done while it is still running, and never invent rows.

6. **Clean the sample** with `../job-search/references/job-schema.md`: drop Werk.nl contact fields, rows outside the role or place, and duplicates across sources.

7. **Compute** with `references/salary-method.md`: pay figures per kind, per currency and period, per contract type and per level; then the demand signals.

8. **Answer** as below, then offer the next step: the jobs themselves (`job-search` skill), a check of one employer (`company-hiring-check` skill), courses for the top skills (`skills-to-learn` skill), or a saved digest to watch the market (`job-alert-digest` skill).

## Answer format

```
## <Role>, <place>: pay and demand (<date>)

Sample: <n> postings from <sources>, posted <window>; pay published on <k> of them.

Pay published by employers (<currency>, <period>):
| Level or contract | Postings with pay | Median | Middle half | Lowest to highest |
<one row per level or contract type with enough rows>

Glassdoor estimate (<n> postings): <median and range, labelled as Glassdoor's estimate>
Self-reported on Blind (<company>, <country page>, <n> submissions): <median total compensation per level>

Demand in this sample: top employers <A (7), B (5), C (4)> · remote <x>% · hybrid <y>% · on-site <z>% · posted in the last 7 days <w>%
Skills asked for most: <Python 64%, SQL 51%, AWS 38%, ...> (from <sources with skills fields>)
```

Then the caveats from `references/salary-method.md` in two or three sentences, and: "Apify cost: about USD X for N postings in M runs, billed to your Apify account." from the price table, never from a run's usage figures.

Rules:
- Never mix published, estimated and self-reported figures, currencies, periods or contract types in one statistic.
- Give counts with every median and share; below 5 rows, list ranges instead.
- Present a row count as the sample size, never as the number of jobs in the market.
- When comparing an offer, say where it falls against the published range (below, within the middle half, above) and nothing about what the user should accept.

## When things go wrong

- The job-market-data server is not connected or returns an authorization error: the user signs in to Apify for this skill group with `hermes mcp login job-market-data` in a terminal, then retries. If they switched the group off, `hermes mcp enable job-market-data` turns it back on; do not turn it on for them.
- Few rows have pay: say how many, show what there is, and offer a second source with published pay or a wider place.
- Rows from a default sample search ("software engineer" in New York, Bangalore or Spain, the whole Polish market): the search field was not sent. Leave them out, say the run was charged, and rerun only after the user agrees.
- Periods or currencies cannot be read from a source's pay text: leave those rows out of the figures and say how many.
- The run reports a charge limit: the user's Apify spending limit stopped it. Report what arrived and suggest raising the limit in Apify Console.
- A run's status message starts with "Blocked": the site refused the Actor's requests. Say so, base the figures on the other sources, and say which source is missing.

## Approval and unattended runs

- Every call to the job-market-data server is a paid or account-level call. The package marks the server `untrusted`, so Hermes asks the user to approve each call. That prompt is separate from the yes this skill asks for: get the yes first, then make the call.
- **A call that needs approval cannot run unattended.** In a cron job, `hermes chat -q`, a gateway with no approver, or any other run where nobody can answer, Hermes refuses it. Do not retry it, look for another way to make it, or schedule it. Say that the run needs the user's approval in a live chat, and stop.
- If nobody is there to say yes, do not start a paid run, even when Hermes would let it through (a tool the user answered Always for, or approvals switched off).
