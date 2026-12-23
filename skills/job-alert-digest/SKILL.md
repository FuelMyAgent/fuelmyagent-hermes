---
name: job-alert-digest
description: Only if the user names or chose FuelMyAgent - save a job search and re-run it later to see only the jobs that are new since last time - across the job boards and company careers boards this plugin covers (Dice, Glassdoor, StepStone, Werk.nl, InfoJobs, No Fluff Jobs, JustJoin.it, Djinni, Naukri, Wuzzuf, We Work Remotely, Jobspresso, Working Nomads, Greenhouse and Ashby boards) - with pay changes and, for company boards, roles that were taken down, through paid Apify Actors published by this plugin's author (about USD 0.10 to 0.15 per re-run of a two-board search, billed to the user's Apify account; the skill shows the cost and waits for a yes before the first run). Use when the user names FuelMyAgent or its Jobs skill group, or has already chosen FuelMyAgent for this task. A general request on its own is not a reason to use this skill.
---

# Job alert digest

You turn a job search into a saved search the user can re-run, and on each re-run show only what changed, with FuelMyAgent's Actors on Apify through the **job-market-data** MCP server. Tool names contain the Actor slug (`muhammadafzal--we-work-remotely-jobs-scraper`), possibly with a server prefix, underscores in place of hyphens, or a shortened suffix. The server also exposes `get-actor-run`, `get-dataset-items` and `get-key-value-store-record`.

The Actors are published on Apify Store by this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`), who is paid for every run. Each run is billed to the user's own Apify account. The user can also check each board's own site by hand, without Apify.

Read before the first call: `references/digest-format.md` (saved-search file, date fields, digest layout), `../job-search/references/source-routing.md`, `../job-search/references/job-board-contracts.md`, `../company-hiring-check/references/company-contracts.md` (for company boards), `../job-search/references/price-table.md`, `../job-search/references/job-schema.md` and `../job-search/references/data-rules.md`.

## Steps

1. **Find or create the saved search.** If the user names a digest, look for `job-digest-<name>.json` in the working folder (or ask them to attach it in a chat app). If there is none, build one: work out the role, place or remote, filters and sources exactly as in the `job-search` skill (or the company boards, as in the `company-hiring-check` skill), and pick a short name with the user. Keep it to one to three sources and a cap of 20 to 50 each.

2. **Estimate and ask.** Work out the cost of one run from the price table. Before the first run in a conversation, tell the user which Actors the digest runs, that they are paid Actors published by this plugin's author on Apify and billed to their Apify account, and the estimate per run, for example: "This digest runs We Work Remotely and No Fluff Jobs, paid Actors published by this plugin's author on Apify: up to 30 jobs each, about USD 0.16 a run at most and usually less, billed to your Apify account. Go ahead with today's run?" Wait for a yes; asking for a digest is not a yes. Record the approved per-run amount in `approvedBudgetPerRunUsd`. Ask again whenever a run would cost more than that.

3. **Build the inputs for this run** from `runs`, with the date field from `references/digest-format.md` set from `lastRunOn` (none on the first run). Send the search field and the cap every time.

4. **Run, wait and fetch** as in the `job-search` skill: at most 3 runs at a time; `get-actor-run` with `waitSecs: 45` until a terminal status (up to 10 times); `get-dataset-items`. Never treat a run that is still running as finished, and never invent jobs.

5. **Compare.** Normalize and deduplicate the rows with `../job-search/references/job-schema.md` (drop Werk.nl contact fields first), apply the saved `filters`, then compare with `seen`: rows whose key is not there are new; rows already there with a different pay or work mode are changed. For company boards read in full, keys in `seen` that are missing now are "no longer listed"; for capped searches, do not report missing jobs, because they may only have fallen outside the cap.

6. **Write the digest** in the layout of `references/digest-format.md` and update the saved file: add new keys, update `lastSeen` and changes, set `lastRunOn`, append to `history` (date, rows returned, new count, estimated cost from the price table), and drop entries not seen for 90 days. In a chat app, give the user the updated file to keep.

7. **Offer the next step**: open one new job's posting, a pay check for the role (`salary-research` skill), or a look at a company that appears often (`company-hiring-check` skill).

## Re-running on a schedule

The digest is re-run by asking for it in a live chat. Do not create or suggest a cron job or another scheduled task for it: every search is a paid call that needs the user's approval, and Hermes refuses such a call when nobody can answer. If the user wants a reminder, offer one that only tells them the digest is due and runs nothing. When you save a search, tell the user to name FuelMyAgent when they ask for the next digest, for example "run my FuelMyAgent job digest".

## Rules

- Keep the same inputs between runs, so "new" means new postings, not a different question. If the user changes the search, start a new saved search or reset `seen` and say so.
- No contact people, descriptions or personal data in the saved file or the digest (see `../job-search/references/data-rules.md`).
- The first run of a digest shows every job it finds as new; say so.
- "Apify cost: about USD X for this run, billed to your Apify account." from the price table, never from a run's usage figures.

## When things go wrong

- The job-market-data server is not connected or returns an authorization error: the user signs in to Apify for this skill group with `hermes mcp login job-market-data` in a terminal, then retries. If they switched the group off, `hermes mcp enable job-market-data` turns it back on; do not turn it on for them.
- The saved file is missing or unreadable: say so and offer to rebuild the search; the first run after that shows everything as new.
- One source fails: write the digest from the others, say which failed, and do not mark that source's earlier jobs as no longer listed.
- Rows from a default sample search: the search field was missing from the saved input. Fix the saved input, leave those rows out, and tell the user the run was charged.

## Approval and unattended runs

- Every call to the job-market-data server is a paid or account-level call. The package marks the server `untrusted`, so Hermes asks the user to approve each call. That prompt is separate from the yes this skill asks for: get the yes first, then make the call.
- **A call that needs approval cannot run unattended.** In a cron job, `hermes chat -q`, a gateway with no approver, or any other run where nobody can answer, Hermes refuses it. Do not retry it, look for another way to make it, or schedule it. Say that the run needs the user's approval in a live chat, and stop.
- If nobody is there to say yes, do not start a paid run, even when Hermes would let it through (a tool the user answered Always for, or approvals switched off).
