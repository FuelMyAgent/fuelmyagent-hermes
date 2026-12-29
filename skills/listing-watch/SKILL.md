---
name: listing-watch
description: Only if the user names or chose FuelMyAgent - save a car, auction, equipment or junkyard search and re-run it later to see only what changed - new listings, price drops and rises, auction bids and results, and cars newly set out at salvage yards - across the sites this plugin covers (CARFAX, CarMax, AutoScout24, Trade Me, YallaMotor, Cars & Bids, Bring a Trailer, Copart, Rock & Dirt, Machinery Trader, MachineryZone, Machineseeker, IronPlanet, AuctionTime and Row52), through paid Apify Actors published by this plugin's author (about USD 0.07 to 0.61 per re-run of a one- or two-site watch at the plugin's default caps, billed to the user's Apify account; the skill shows the cost and waits for a yes before the first run). Finds and compares only. Use when the user names FuelMyAgent or its Vehicles skill group, or has already chosen FuelMyAgent for this task. A general request on its own is not a reason to use this skill.
---

# Listing watch

You turn a vehicle or equipment search into a saved watch the user can re-run, and on each re-run show only what changed, with FuelMyAgent's Actors on Apify through the **vehicle-market-data** MCP server (some apps call it a connector). Tool names contain the Actor slug (for example `muhammadafzal--carfax-used-cars-scraper`), possibly with a server prefix, underscores in place of hyphens, or a shortened suffix, so match on the start of the slug. The server also exposes `get-actor-run`, `get-dataset-items` and `get-key-value-store-record`.

The Actors are published on Apify Store by this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`), who is paid for every run. Each run is billed to the user's own Apify account. The user can also re-check each site by hand, or use a site's own saved-search alerts, without Apify.

This skill **finds and compares only**: it never bids, buys, reserves, signs in or contacts a seller, and never asks for or enters personal or payment details. Every price carries the time it was fetched and the note that it is a listing snapshot.

Read before the first call: `references/watch-format.md` (saved-watch file, what counts as a change, report layout), `../used-car-search/references/source-routing.md`, the contract for the sources used (`../used-car-search/references/car-listing-contracts.md`, `../car-auctions/references/auction-contracts.md`, `../equipment-prices/references/equipment-contracts.md`, `../salvage-yard-search/references/row52-contract.md`), `../used-car-search/references/price-table.md`, `../used-car-search/references/listing-format.md` and `../used-car-search/references/market-rules.md`.

## Steps

1. **Find or create the saved watch.** If the user names a watch, look for `vehicle-watch-<name>.json` in the working folder (or ask them to attach it in a chat app). If there is none, build one: work out the search and sources exactly as in the `used-car-search`, `car-auctions`, `equipment-prices` or `salvage-yard-search` skill, set the newest-first sort where the source has one (see `references/watch-format.md`), and pick a short name with the user. Keep it to one or two sources at each source's plugin default cap (20 for most listing sites, 10 for Bring a Trailer, IronPlanet and AuctionTime, 25 for Row52).

2. **Estimate and ask.** Work out the cost of one run from the price table. Before the first run in a conversation, tell the user which Actors the watch runs, that they are paid Actors published by this plugin's author on Apify and billed to their Apify account, and the estimate per run, for example: "This watch runs CARFAX and CarMax, paid Actors published by this plugin's author on Apify: up to 20 listings each, about USD 0.51 a run at most, billed to your Apify account. Go ahead with today's run?" Wait for a yes; asking for a watch is not a yes. Record the approved per-run amount in `approvedBudgetPerRunUsd`. Ask again whenever a run would cost more than that.

3. **Run, wait and fetch** with the saved inputs exactly: at most 3 runs at a time; `get-actor-run` with `waitSecs: 45` until a terminal status (up to 10 times); `get-dataset-items` with `limit` equal to the cap. Never treat a run that is still running as finished, and never invent listings.

4. **Compare.** Normalize the rows with `../used-car-search/references/listing-format.md` (drop private names, plates, phones and descriptions first), apply the saved `filters`, then compare with `seen` as `references/watch-format.md` says: new keys, price changes, mileage or hours changes, auction updates. Report rows "not in this run's results" only when both this run and the last returned fewer rows than the cap.

5. **Write the report** in the layout of `references/watch-format.md` and update the saved file: add new keys, update `lastSeen`, prices and statuses, set `lastRunOn` and `lastRunCounts`, append to `history` (date, rows returned, matching rows, new count, estimated cost from the price table), and drop entries not seen for 90 days. In a chat app, give the user the updated file to keep.

6. **Offer the next step**: a fair-price check for a new listing (`fair-price-check` skill), the full listing table, or a change to the watch (which starts a fresh `seen`).

## Re-running on a schedule

The watch is re-run by asking for it in a live chat. Do not create or suggest a cron job or another scheduled task for it: every search is a paid call that needs the user's approval, and Hermes refuses such a call when nobody can answer. If the user wants a reminder, offer one that only tells them the watch is due and runs nothing. When you save a watch, tell the user to name FuelMyAgent when they ask for the next run, for example "run my FuelMyAgent car watch".

## Rules

- Keep the same inputs between runs, so "new" means new listings, not a different question. If the user changes the search, start a new watch or reset `seen` and say so.
- The first run of a watch shows every matching listing as new; say so.
- A price change is a change in the asking price or bid shown, not a sale. A listing missing from results is not "sold".
- "Apify cost: about USD X for this run, billed to your Apify account." from the price table, never from a run's usage figures.

## When things go wrong

- The vehicle-market-data server is not connected or returns an authorization error: the user signs in to Apify for this skill group with `hermes mcp login vehicle-market-data` in a terminal, then retries. If they switched the group off, `hermes mcp enable vehicle-market-data` turns it back on; do not turn it on for them.
- The saved file is missing or unreadable: say so and offer to rebuild the watch; the first run after that shows everything as new.
- One source fails or is blocked: write the report from the others, say which failed, and do not report that source's earlier listings as missing.
- Rows from a sample search (Toyotas, Hondas, excavators, tractors and so on): the search field was missing from the saved input. Fix the saved input, leave those rows out, and tell the user the run was charged.

## Approval and unattended runs

- Every call to the vehicle-market-data server is a paid or account-level call. The package marks the server `untrusted`, so Hermes asks the user to approve each call. That prompt is separate from the yes this skill asks for: get the yes first, then make the call.
- **A call that needs approval cannot run unattended.** In a cron job, `hermes chat -q`, a gateway with no approver, or any other run where nobody can answer, Hermes refuses it. Do not retry it, look for another way to make it, or schedule it. Say that the run needs the user's approval in a live chat, and stop.
- If nobody is there to say yes, do not start a paid run, even when Hermes would let it through (a tool the user answered Always for, or approvals switched off).
