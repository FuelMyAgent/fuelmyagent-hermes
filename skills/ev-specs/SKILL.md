---
name: ev-specs
description: Only if the user names or chose FuelMyAgent - compare electric car specs and list prices from EV Database - real-world range, efficiency, usable battery, fast-charge power, 0-100 km/h, towing, cargo, seats and new-car list prices in Germany, the Netherlands and the UK - and find used EVs for sale through the car listing sources, with when each figure was fetched, through paid Apify Actors published by this plugin's author (about USD 0.06 per model, USD 0.17 for three models, billed to the user's Apify account; the skill shows the cost and waits for a yes before the first run). Finds and compares only. Use when the user names FuelMyAgent or its Vehicles skill group, or has already chosen FuelMyAgent for this task. A general request on its own is not a reason to use this skill.
---

# EV specs

You compare electric cars by running FuelMyAgent's vehicle Actors on Apify through the **vehicle-market-data** MCP server (some apps call it a connector). Each Actor is a tool on that server whose name contains the Actor slug, for example `muhammadafzal--ev-database-scraper`; depending on the app, the tool name may carry a server prefix, use underscores in place of hyphens, or be shortened with a suffix, so match on the start of the slug. The server also exposes `get-actor-run`, `get-dataset-items` and `get-key-value-store-record`, which you need to collect results.

The Actors are published on Apify Store by this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`), who is paid for every run. Each run is billed to the user's own Apify account. The user can also read ev-database.org by hand, without Apify.

This skill **finds and compares only**: it never buys, reserves or contacts a dealer and never asks for personal or payment details. Range and consumption are EV Database's own estimates and prices are new-car list prices; every figure carries the time it was fetched.

Read before the first call in a conversation: `references/ev-contract.md` (exact input and output), `../used-car-search/references/price-table.md` (the only price list), `../used-car-search/references/source-routing.md` and `../used-car-search/references/market-rules.md`. For used EVs for sale, also `../used-car-search/references/car-listing-contracts.md` and `../used-car-search/references/listing-format.md`.

## Steps

1. **Pin down the request.** Which models (or a make), which market (the UK, Germany, the Netherlands, or Europe in general), and what matters most (range, charging, price, towing, space). A request like "best EV under 45,000 euros" needs a shortlist of models first: suggest 3 to 5 models from what the user says, and let them adjust, rather than reading the whole index.

2. **Plan the runs.** One run per model: `query` is one text match per run. `market` `uk` for the UK, `de` or `nl` for those countries, otherwise `eu`. `maxResults: 10` per model, `includeDetails: false` unless the user wants a detail the index does not have. Never send a blank `query`: it bills the whole index.

3. **Used EVs for sale**, when asked: use the `used-car-search` skill's sources with an electric filter (AutoScout24 `fuel=E` in the URL; Trade Me `fuel: "electric"`) or the model name (CARFAX, CarMax, YallaMotor). EV Database has no used prices.

4. **Estimate the cost** with the price table: runs × start fee + rows × price per row (about USD 0.06 per model at 10 rows).

5. **Ask before the first paid run.** Before the first run in a conversation, however small, tell the user in one short message which Actors you will run, that they are paid Actors published by this plugin's author on Apify and billed to their Apify account, and the estimate, for example: "This runs a paid Actor published by this plugin's author on Apify (EV Database) three times, once each for Model 3, Ioniq 6 and ID.7: about USD 0.17 for up to 10 variants each, billed to your Apify account. Go ahead?" Wait for a yes. A request for specs is not a yes. If the user declines, do not run anything. After a yes, ask again before any run estimated above USD 0.50 and before anything above an amount the user approved.

6. **Run the Actor** with the contract input only; at most 3 runs at a time.

7. **Wait for every run to finish**: `get-actor-run` with the `runId` and `waitSecs: 45`, repeated until `SUCCEEDED`, `FAILED`, `ABORTED` or `TIMED-OUT`, up to 10 times. Never report a run as done while it is still running, and never fill in a spec from memory.

8. **Fetch the results**, whatever the status: `get-dataset-items` with `limit` equal to the cap, and the `SUMMARY` record.

9. **Clean up**: the `query` is a text match, so drop variants of other models the text happened to match, and say so. Keep variants that are no longer sold apart, by `availability`. Keep each country's list price in its own currency (parse the text in `prices`; do not convert unless asked).

10. **Answer** as below, then offer the next step: used examples for sale (`used-car-search` skill), a fair-price check of a used EV (`fair-price-check` skill), or a CSV.

## Answer format

- A comparison table, one row per variant: name, drive, usable battery (kWh), EV Database range estimate (km), efficiency (Wh/km), fast-charge power (kW, average 10 to 80 percent), 0-100 km/h, towing capacity, seats, cargo (litres), list price per market, availability, link.
- A short reading of the table for what the user cares about, from the rows only (for example, which variant has the longest estimated range and which the fastest average charging).
- "EV Database figures fetched <time> UTC. Range and consumption are EV Database's real-world estimates under its standard conditions, not official figures or a guarantee; prices are new-car list prices as EV Database shows them, not quotes."
- "Apify cost: about USD X for N rows in M runs, billed to your Apify account." Never quote the usage or cost figures in a run response.

US buyers: say that EV Database has no EPA range or US prices; show km and convert to miles only when asked.

## When things go wrong

- The vehicle-market-data server is not connected or a tool call returns an authorization error: the user signs in to Apify (a free account works) for this skill group with `hermes mcp login vehicle-market-data` in a terminal, then retries. If they switched the group off, `hermes mcp enable vehicle-market-data` turns it back on; do not turn it on for them.
- A tool named in the contract is missing from the server: ask the user to disconnect and reconnect the vehicle-market-data server.
- Zero rows: the model's spelling differs on EV Database (for example `ID.4`, `EV3`, `e-208`). Suggest the site's spelling and rerun only after the user agrees.
- Many unrelated variants: the query was too short (for example `Kia`). Narrow it on the next run, with the user's yes.

## Approval and unattended runs

- Every call to the vehicle-market-data server is a paid or account-level call. The package marks the server `untrusted`, so Hermes asks the user to approve each call. That prompt is separate from the yes this skill asks for: get the yes first, then make the call.
- **A call that needs approval cannot run unattended.** In a cron job, `hermes chat -q`, a gateway with no approver, or any other run where nobody can answer, Hermes refuses it. Do not retry it, look for another way to make it, or schedule it. Say that the run needs the user's approval in a live chat, and stop.
- If nobody is there to say yes, do not start a paid run, even when Hermes would let it through (a tool the user answered Always for, or approvals switched off).
