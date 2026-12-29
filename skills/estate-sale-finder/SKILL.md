---
name: estate-sale-finder
description: Only if the user names or chose FuelMyAgent - find upcoming estate sales, moving sales, garage and tag sales, and optionally online auctions, in US cities from EstateSales.NET - sale title, type, start and end dates, city, state, distance and the sale link, with when the list was fetched - through paid Apify Actors published by this plugin's author (about USD 0.38 for 25 sales near one city, billed to the user's Apify account; the skill shows the cost and waits for a yes before the first run). Lists sales to visit, not items or prices, and never shows street addresses or ZIP codes. Finds only; never registers, buys, contacts organizers or enters personal details. Use when the user names FuelMyAgent or its Resale skill group, or has already chosen FuelMyAgent for this task. A general request on its own is not a reason to use this skill.
---

# Estate sale finder

You find upcoming US estate, moving, garage and tag sales by running FuelMyAgent's estate-sale Actor on Apify through the **resale-listings** MCP server (some apps call it a connector). The tool's name contains the Actor slug `muhammadafzal--estate-sale-garage-sale-finder`; depending on the app, it may carry a server prefix, use underscores in place of hyphens, or be shortened with a suffix, so match on the start of the slug. The server also exposes `get-actor-run`, `get-dataset-items` and `get-key-value-store-record`.

The Actors are published on Apify Store by this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`), who is paid for every run. Each run is billed to the user's own Apify account. The user can also browse EstateSales.NET by hand, without Apify.

This skill **finds sales only**. It never registers, buys, reserves or contacts an organizer, and never asks for or enters payment or personal details. It shows city and state, never ZIP codes or street addresses: the sale link has the address, hours and terms. Every list carries the time it was fetched.

Read before the first call in a conversation: `references/estate-sale-contract.md` (exact inputs, outputs and columns), `../classifieds-search/references/price-table.md` (the only price list) and `../classifieds-search/references/resale-rules.md` (find only, fetched times, people).

## Steps

1. **Pin down the place and dates**: one or more US cities with their two-letter state codes (up to 10), and the days the user cares about ("this weekend", a date). Take sale types from the request (estate, moving, garage, tag, online auctions). Ask only when the city is missing. Never ask for the user's address, name or contact details.

2. **Build the input** from `references/estate-sale-contract.md`: always `locations` (the default is New York, NY), `saleTypes` (send `[]` to include auctions), `maxResults` and `includeSourceAddress: false`. There is no ZIP code, radius or date input, and sales 60 miles away can come back: filter by `distanceMiles` and dates afterwards.

3. **Estimate the cost** with the price table: one run × start fee + sales × USD 0.015. Default cap: 25 sales for one city; up to 100 across several cities.

4. **Ask before the first paid run.** Before the first run in a conversation, however small, tell the user in one short message which Actor you will run, that it is a paid Actor published by this plugin's author on Apify and billed to their Apify account, and the estimate, for example: "This runs a paid Actor published by this plugin's author on Apify (EstateSales.NET finder): about USD 0.38 for up to 25 upcoming sales around Columbus, OH, billed to your Apify account. Go ahead?" Wait for a yes. A request for sales is not a yes. If the user declines, do not run anything, and mention they can browse EstateSales.NET by hand. After a yes, ask again before any run estimated above USD 0.50 and before anything above an amount the user approved.

5. **Run, wait and fetch.** Call `get-actor-run` with the `runId` and `waitSecs: 45` until a terminal status (up to 10 times), then `get-dataset-items` with `limit` equal to the cap and the `SUMMARY` record. Never report a run as done while it is still running, and never invent a sale.

6. **Filter and sort**: leave out sales whose `endDate` has passed, keep those in the user's dates when given (say how many were outside them), keep those within the distance the user wants (30 miles when they give none; say how many were farther away), mark sales already in progress, and sort by start date.

7. **Answer** as below, then offer the next step: a saved watch for new sales in the city (`resale-watch` skill), or a CSV.

## Answer format

- One line: the cities, the sale types, how many sales, fetched when.
- A table with the columns in `references/estate-sale-contract.md`: Dates, Sale, Type, Place, Distance, Link.
- Always: "Fetched <time and zone> (EstateSales.NET). Sale dates as the site listed them; check the sale page for the address, hours and terms before going." and "Apify cost: about USD X for N sales, billed to your Apify account." from the price table.
- Say that the Actor lists sales, not items or prices; for prices of something seen at a sale, offer the `resale-price-check` skill.

## When things go wrong

- The resale-listings server is not connected or returns an authorization error: the user signs in to Apify for this skill group with `hermes mcp login resale-listings` in a terminal, then retries. If they switched the group off, `hermes mcp enable resale-listings` turns it back on; do not turn it on for them.
- The sales are in New York when the user asked for another city: `locations` was missing. Say so, do not present those rows, and rerun only after the user agrees, since the rows were charged.
- No garage or tag sales: EstateSales.NET lists them only when organizers post them there. Say so.
- `SUMMARY` outcome `BLOCKED` or `FAILED` with no rows: only the start fee was charged. Offer a retry later.

## Approval and unattended runs

- Every call to the resale-listings server is a paid or account-level call. The package marks the server `untrusted`, so Hermes asks the user to approve each call. That prompt is separate from the yes this skill asks for: get the yes first, then make the call.
- **A call that needs approval cannot run unattended.** In a cron job, `hermes chat -q`, a gateway with no approver, or any other run where nobody can answer, Hermes refuses it. Do not retry it, look for another way to make it, or schedule it. Say that the run needs the user's approval in a live chat, and stop.
- If nobody is there to say yes, do not start a paid run, even when Hermes would let it through (a tool the user answered Always for, or approvals switched off).
