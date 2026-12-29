---
name: contractor-license-check
description: Only if the user names or chose FuelMyAgent - verify a contractor's state license - status, expiry, classifications, monetary limit, bond, insurance, workers' comp and public discipline - in Arizona, California, Colorado, Connecticut, Florida, Illinois (roofing), Louisiana, Massachusetts, Michigan, Nevada, North Carolina, Oregon, Tennessee, Texas, Virginia and Washington, through paid Apify Actors published by this plugin's author (about USD 0.01 to 0.03 per license on most boards and about USD 0.15 in Arizona, billed to the user's Apify account; the skill shows the cost and waits for a yes before the first run). Use when the user names FuelMyAgent or its Business checks skill group, or has already chosen FuelMyAgent for this task. A general request on its own is not a reason to use this skill.
---

# Contractor license check

You check contractor licenses on state boards with FuelMyAgent's Actors on Apify through the **business-records** MCP server (some apps call it a connector). Each Actor is a tool on that server whose name contains the Actor slug, for example `muhammadafzal--cslb-california-scraper`; depending on the app, the tool name may carry a server prefix, use underscores in place of hyphens, or be shortened with a suffix, so match on the start of the slug. The server also exposes `get-actor-run`, `get-dataset-items` and `get-key-value-store-record`, which you need to collect results.

The Actors are published on Apify Store by this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`), who is paid for every run. Each run is billed to the user's own Apify account. The user can also search each board's public license lookup by hand, without Apify.

Read before the first call in a conversation: `references/contractor-contracts.md` (exact inputs and outputs), `../vendor-due-diligence/references/source-routing.md` (which board for which state), `../vendor-due-diligence/references/price-table.md` (the only price list) and `../vendor-due-diligence/references/verification-rules.md` (permitted use, "not found", people in records). Virginia is in `../professional-license-check/references/professional-contracts.md`.

## Steps

1. **Pin down the request.** You need the state and either the license number (best: it is on the contractor's contract, estimate, truck or website) or the business name, plus the trade if the board licenses several (Michigan, Washington and Texas need it). Ask only for what is missing. If the purpose is screening an individual for employment, tenancy, credit or insurance, follow the verification rules and do not run the check.

2. **Route** with the contractor table in the routing file. For a state with no source, say so plainly, suggest the state board's own lookup, and stop: never send the request to another state's Actor. For Colorado, say that only electrical and plumbing contractors are covered; for Massachusetts, only Construction Supervisor Licenses; for Oregon, only active licenses.

3. **Build the input** from the contract. Always send the license number or name and a small cap: 1 for a license number, 3 to 5 for a name. Override the defaults the contract marks: sample values that are billed (Louisiana, Massachusetts, Michigan, Nevada, Tennessee), active-only filters that hide lapsed licenses (Washington, Illinois roofing, Colorado, Connecticut, Florida), and Florida's Miami and CGC defaults. Arizona needs `scrapeDetailPage: true`.

4. **Estimate the cost** from the price table: runs × start fee + rows × price per row.

5. **Ask before the first paid run.** Before the first run in a conversation, however small, tell the user in one short message which Actor you will run, that it is a paid Actor published by this plugin's author on Apify and billed to their Apify account, and the estimate, for example: "This runs California CSLB Scraper, a paid Actor published by this plugin's author on Apify: about USD 0.03 to check license 1000001, billed to your Apify account. Go ahead?" Wait for a yes. A request to check a contractor is not a yes. If the user declines, do not run anything, and give the board's own lookup page instead. After a yes, ask again before any run estimated above USD 0.50, before every Arizona run (USD 0.134 a record), and before anything above an amount the user approved.

6. **Run the Actor.** Call the tool with the input from the contract; never add fields the contract does not list. Start at most 3 runs at a time, and Virginia runs one after another with at most 10 license numbers each.

7. **Wait for every run to finish.** A tool response with status `RUNNING` or `READY` is not a result. Call `get-actor-run` with the `runId` and `waitSecs: 45`, repeat until the status is `SUCCEEDED`, `FAILED`, `ABORTED` or `TIMED-OUT`, up to 10 times (CSLB takes 10 to 15 seconds a license, and Arizona's detail mode is slow). Never report a run as done while it is still running, and never invent rows.

8. **Fetch the results**, whatever the status: `get-dataset-items` with the run's default `datasetId` and `limit` at least the cap. Read the run's status message too: a run can finish `SUCCEEDED` with a message that starts "Failed" or "Blocked", which is a failed check, not "not found". Check that the rows are for the license or business asked about (not the sample default, not Miami CGC licenses from Florida's defaults). When a name search returns several licensees, list them and ask which one, as the verification rules say.

9. **Answer** as below. Then offer what fits: the company's registration (`company-records-check` skill), a sanctions screen, or a full vendor check (`vendor-due-diligence` skill).

## Answer format

A license card per license:

- **License**: number, board, state, license type or classifications (with the board's codes, for example `C-10 Electrical`), limitation or monetary limit where given.
- **Status**: the plain label from the verification rules with the board's wording in brackets, the status date where given, issue and expiry dates. Mark an expiry date in the past or within 60 days.
- **Holder**: business name and DBA, entity type, qualifier or responsible managing individual as named on the record, city and state.
- **Bond and insurance**: bond company, amount and dates; liability insurance; workers' compensation (policy dates or exemption). For Oregon leave out the bond date, which only repeats the license expiry. Say "not published by this board" when the source has no such field, not "none".
- **Discipline**: disciplinary and administrative actions, complaints, violations with dates and the board's description; "none on the record" only when the source has that field and it is empty.
- **Source**: the record link (`detail_url`, `sourceUrl`, `licenseVerificationUrl`) and when the data was read or last updated.

For several licenses, a table: License, Holder, State, Type, Status, Expires, Bond, Workers' comp, Discipline, Link.

Then one line: "Apify cost: about USD X for N records in M runs, billed to your Apify account." Work it out from the price table. Never quote the usage or cost figures in a run response: they are Apify's internal platform usage, not the billed price.

End with: "This is the public license record as the board publishes it, not a certified verification; confirm on the board's page before you sign." When the license is fine, do not add advice the record does not support.

## Rules

- Follow `../vendor-due-diligence/references/verification-rules.md`: permitted use, "not found" is not "unlicensed", matching, and people in the records.
- Do not say whether a license is legally required for the job unless the board's own page or the user says so; licensing rules differ by state, city, trade and contract value.
- Show a sole proprietor's city and state, not the street address, unless the user is matching the address on their contract.

## When things go wrong

- The business-records server is not connected or a tool call returns an authorization error: the user signs in to Apify (a free account works) for this skill group with `hermes mcp login business-records` in a terminal, then retries. If they switched the group off, `hermes mcp enable business-records` turns it back on; do not turn it on for them.
- A tool named in the contract is missing from the server: the connection is older than the Actor list. Ask the user to disconnect and reconnect the business-records server.
- The rows are for license 45183 (Louisiana), CS-067262 (Massachusetts), 2101209706 (Michigan), 0014202 (Nevada) or a "Doe" search (Tennessee): the search value was not sent. Do not present them; they were charged, so rerun with the right value only after the user agrees.
- Florida returns only Miami CGC licenses, or nothing for a license that should exist: the defaults were not cleared. Rerun with `cities`, `licenseTypes` and `statuses` as `[]` and `onlyBusinessLeads: false` after the user agrees.
- Michigan returns nothing: the `licenseType` probably does not match the credential. Ask the user for the type, or offer one more run with the likely type.
- Washington returns `dataSource: "LNI_LICENSE_DATA"`: L&I Verify was unavailable and the Actor used L&I's daily license data, where county, owner roles, workers' comp and violation flags are empty, and which covers only Construction, Electrical, Plumbing and Elevator Contractors (a search for an electrician, plumber or other tradesperson then returns nothing). Say so and offer to retry later.
- Nevada finishes `SUCCEEDED` with no rows and a status message that starts "Failed: the NSCB response could not be parsed": the board's search page has changed and the Actor could not read it (this happened on 2026-12-17 and has been repaired). Report the check as not done, give the user the NSCB license search page, and do not present it as "not found".
- Virginia returns fewer rows than the license numbers you sent, or none, and the status message says "DPOR refused further requests" or starts "Blocked": the numbers without a row were not checked. List them as not checked, never as "not found", and offer another run after a few minutes.
- Tennessee returns companies you did not ask about: its search matches any word of the name. Keep the row whose name fits, and ask for the license number when none does.
- Texas finds nothing for a license number: TDLR numbers carry a prefix (an air conditioning contractor license looks like `TACLA00028749C`). Offer a business-name search under the right program before reporting "not found".
- CSLB ZIP searches return nothing: that search no longer works at CSLB. Use the license number or name.
- The run reports a charge limit or "maximum cost per run": the user's Apify spending limit stopped it. Report the rows delivered and suggest raising the limit in Apify Console or a smaller run.

## Approval and unattended runs

- Every call to the business-records server is a paid or account-level call. The package marks the server `untrusted`, so Hermes asks the user to approve each call. That prompt is separate from the yes this skill asks for: get the yes first, then make the call.
- **A call that needs approval cannot run unattended.** In a cron job, `hermes chat -q`, a gateway with no approver, or any other run where nobody can answer, Hermes refuses it. Do not retry it, look for another way to make it, or schedule it. Say that the run needs the user's approval in a live chat, and stop.
- If nobody is there to say yes, do not start a paid run, even when Hermes would let it through (a tool the user answered Always for, or approvals switched off).
