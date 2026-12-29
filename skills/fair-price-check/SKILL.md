---
name: fair-price-check
description: Only if the user names or chose FuelMyAgent - check whether a used car's or machine's price is in line with comparable listings - pulls comparable asking prices from CARFAX and CarMax (US), AutoScout24 (Europe), Trade Me (New Zealand), YallaMotor (Gulf and Egypt), finished Cars & Bids auctions, or Rock & Dirt and Machinery Trader for equipment, then gives the median, the middle half, the sample size and where the user's price falls, with fetched times, through paid Apify Actors published by this plugin's author (about USD 0.16 to 0.81 for one check, about USD 1.31 with auction results added, billed to the user's Apify account; the skill lists every run with its cost and waits for a yes first). A listing comparison, not a valuation or appraisal. Use when the user names FuelMyAgent or its Vehicles skill group, or has already chosen FuelMyAgent for this task. A general request on its own is not a reason to use this skill.
---

# Fair price check

You compare one vehicle's or machine's price with comparable listings by running FuelMyAgent's vehicle Actors on Apify through the **vehicle-market-data** MCP server (some apps call it a connector). Each Actor is a tool on that server whose name contains the Actor slug, for example `muhammadafzal--autoscout24-scraper`; depending on the app, the tool name may carry a server prefix, use underscores in place of hyphens, or be shortened with a suffix, so match on the start of the slug. The server also exposes `get-actor-run`, `get-dataset-items` and `get-key-value-store-record`, which you need to collect results.

The Actors are published on Apify Store by this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`), who is paid for every run. Each run is billed to the user's own Apify account. The user can also compare listings by hand on each site, without Apify.

The result is **what comparable cars or machines were listed for, or reached at auction, in this sample, at the time shown**: not a valuation, appraisal, trade-in value or a price the user will get or pay. This skill never buys, bids, makes offers, signs in or contacts sellers, and never asks for or enters personal or payment details.

Read before the first call in a conversation: `references/price-method.md` (comparables, minimum sample sizes, figures, layout), `../used-car-search/references/source-routing.md`, `../used-car-search/references/car-listing-contracts.md`, `../car-auctions/references/auction-contracts.md` (for Cars & Bids), `../equipment-prices/references/equipment-contracts.md` (for machines), `../used-car-search/references/price-table.md` (the only price list), `../used-car-search/references/listing-format.md` and `../used-car-search/references/market-rules.md`.

## Steps

1. **Pin down the target.** You need make, model and year (trim helps), mileage or hours, and the country. A price the user is weighing (a listing or an offer) lets you say where it falls. A pasted listing link gives most of this; read the details from the user's words, and do not run an Actor just to read one listing unless the user agrees. Ask only for what is missing; never for names, contacts or finances.

2. **Plan the sample** with `references/price-method.md` and the routing file. Plugin defaults:
   - **US car**: CARFAX 40 listings near the user's ZIP code (`maxPages: 2`) plus CarMax 20; for an enthusiast or collector car, also 20 Cars & Bids auctions of the model.
   - **European car**: AutoScout24 50 listings on autoscout24.com with the country's `cy=` code, `fregfrom`/`fregto` around the year and `kmfrom`/`kmto` around the mileage, sent as three URLs (`page=1`, `2`, `3`) in one run with `maxListings: 50` and `scrapeDetailPages: true`; if fewer than 50 come back, say so.
   - **New Zealand**: Trade Me 50 with `make`, `model`, `minYear`, `maxYear`, `listedAs: classifieds`, `condition: used`, `sortOrder: default`.
   - **Gulf or Egypt**: YallaMotor 50 (`maxPages: 3`) for the make and model in the user's city or country.
   - **Equipment in the US**: Rock & Dirt 40 (`maxPages: 3`) from a category or filtered URL; add Machinery Trader 20 as a second source when the user wants more rows. **Europe**: MachineryZone 20 from a category or model URL. **Industrial machinery**: Machineseeker 50 by model keyword (`maxPages: 2`).
   Never mix countries, currencies, or new and used.

3. **Build each input** from the contracts, with the search field and the cap always sent; filter on the site and paste the URL when a contract has no input for a needed filter.

4. **Estimate the cost** with `../used-car-search/references/price-table.md` (runs × start fee + rows × price per row). A US car check (CARFAX 40, CarMax 20) is about USD 0.71; a European one about USD 0.17; Trade Me about USD 0.26; YallaMotor about USD 0.16; adding 20 Cars & Bids auctions about USD 0.61; a US equipment check (Rock & Dirt 40) about USD 0.41.

5. **Ask before the first paid run.** List every planned run with its rows and cost and the total, that they are paid Actors published by this plugin's author on Apify, billed to the user's Apify account, for example: "This runs two paid Actors published by this plugin's author on Apify: CARFAX, 40 RAV4 listings near 10001 (about USD 0.41), and CarMax, 20 RAV4 listings (about USD 0.30); about USD 0.71 in all, billed to your Apify account. Go ahead?" Wait for a yes. A request for a price check is not a yes. The yes covers exactly the runs listed, up to that total; ask again for anything more, and before any run above USD 0.50 that was not in the list. If the user declines, do not run anything.

6. **Run the Actors** with the contract inputs only; at most 3 runs at a time.

7. **Wait for every run to finish**: `get-actor-run` with the `runId` and `waitSecs: 45`, repeated until `SUCCEEDED`, `FAILED`, `ABORTED` or `TIMED-OUT`, up to 10 times. Never report a run as done while it is still running, and never invent a price.

8. **Fetch the results**, whatever the status: `get-dataset-items` with `limit` equal to the cap, and the key-value record the contract names.

9. **Pick comparables and work out the figures** exactly as `references/price-method.md` says: same make, model, country and condition; year within one (equipment two); mileage within ±25 percent (at least ±10,000 miles or ±15,000 km) or hours within ±30 percent; prices of one kind per range. Median from 5 comparables, middle half from 10, a mileage effect from 15 with mileage. Under 5, list the rows instead of a range.

10. **Answer** with the layout in `references/price-method.md`, then offer the next step: the full listing table or a CSV (`used-car-search` or `equipment-prices` skill), finished auctions for the model (`car-auctions` skill), or a saved watch for new listings under a price (`listing-watch` skill).

## Answer format

Always include:
- The sample: how many comparables, from which sites, the rules used, and how many rows were left out and why.
- One row per kind of price (dealer asking, private asking, finished auctions) with count, median, middle half and range, in its own currency.
- Where the user's price falls, when they gave one: below, within or above the middle half, and the difference from the median.
- Two or three sentences of caveats from `references/price-method.md`.
- "Fetched <first> to <last, with zone>. Prices are listing snapshots, not offers, appraisals or valuations."
- "Apify cost: about USD X for N rows in M runs, billed to your Apify account." Never quote the usage or cost figures in a run response.

Never write "worth", "market value", "you should pay" or "a good deal". Say how the price compares with the sample, and leave the decision to the user; suggest an inspection and a history and title check before buying.

## When things go wrong

- The vehicle-market-data server is not connected or a tool call returns an authorization error: the user signs in to Apify (a free account works) for this skill group with `hermes mcp login vehicle-market-data` in a terminal, then retries. If they switched the group off, `hermes mcp enable vehicle-market-data` turns it back on; do not turn it on for them.
- A tool named in the contract is missing from the server: ask the user to disconnect and reconnect the vehicle-market-data server.
- Fewer than 5 comparables: list them, say the sample is too small for a range, and offer one more run on a second site or with a wider year or mileage window (with its cost, after a yes).
- Rows of another model or a sample search came back: a field was missing or a URL was misspelled. Say so, leave them out of the figures, and rerun only after the user agrees.
- The country or category is not covered: say so (see the routing file) and offer what is covered, or a manual comparison on a site the user names.

## Approval and unattended runs

- Every call to the vehicle-market-data server is a paid or account-level call. The package marks the server `untrusted`, so Hermes asks the user to approve each call. That prompt is separate from the yes this skill asks for: get the yes first, then make the call.
- **A call that needs approval cannot run unattended.** In a cron job, `hermes chat -q`, a gateway with no approver, or any other run where nobody can answer, Hermes refuses it. Do not retry it, look for another way to make it, or schedule it. Say that the run needs the user's approval in a live chat, and stop.
- If nobody is there to say yes, do not start a paid run, even when Hermes would let it through (a tool the user answered Always for, or approvals switched off).
