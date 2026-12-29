---
name: car-auctions
description: Only if the user names or chose FuelMyAgent - look up enthusiast and salvage car auctions - finished and live Cars & Bids auctions by make or model, live Bring a Trailer auctions and any BaT listing the user pastes (sold, bid-to or live), and Copart salvage lots with damage, estimated retail value, yard and sale date - with bids, results and when each was fetched, through paid Apify Actors published by this plugin's author (about USD 0.15 for 10 BaT auctions, USD 0.33 for 20 Copart lots, USD 0.61 for 20 Cars & Bids auctions, billed to the user's Apify account; the skill shows the cost and waits for a yes before the first run). Finds and compares only; never bids, registers or signs in. Use when the user names FuelMyAgent or its Vehicles skill group, or has already chosen FuelMyAgent for this task. A general request on its own is not a reason to use this skill.
---

# Car auctions

You look up car auctions by running FuelMyAgent's vehicle Actors on Apify through the **vehicle-market-data** MCP server (some apps call it a connector). Each Actor is a tool on that server whose name contains the Actor slug, for example `muhammadafzal--cars-and-bids-scraper`; depending on the app, the tool name may carry a server prefix, use underscores in place of hyphens, or be shortened with a suffix, so match on the start of the slug. The server also exposes `get-actor-run`, `get-dataset-items` and `get-key-value-store-record`, which you need to collect results.

The Actors are published on Apify Store by this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`), who is paid for every run. Each run is billed to the user's own Apify account. The user can also browse each auction site by hand, without Apify; Bring a Trailer's model pages (for example bringatrailer.com/porsche/911/) list past results for free.

This skill **finds and compares only**. It never bids, registers for an auction, watches a lot, signs in or contacts a seller, and never asks for or enters personal or payment details. Every bid or result it shows carries the time it was fetched and the note that it is a snapshot, not an offer or a valuation.

Read before the first call in a conversation: `references/auction-contracts.md` (exact inputs and outputs), `../used-car-search/references/source-routing.md`, `../used-car-search/references/price-table.md` (the only price list), `../used-car-search/references/listing-format.md` and `../used-car-search/references/market-rules.md` (kinds of price, people).

## Steps

1. **Pin down the request.** Which car (make and model; years help), and whether the user wants finished results, what is live now, or salvage lots. A pasted Cars & Bids, Bring a Trailer or Copart link is the most exact input.

2. **Choose the source** with the routing file:
   - Finished results by model: **Cars & Bids** (its search and past-auction pages include finished auctions). Bring a Trailer's archive cannot be searched by the Actor: for BaT results, use the listing links the user pastes, or point them to BaT's model page to read by hand.
   - Live auctions: **Bring a Trailer** live page (with `searchQuery`), and Cars & Bids live auctions.
   - Salvage and damaged cars: **Copart** by keyword; current lots only, no sold prices.
   Say what is not covered (Copart and other salvage results, other auction houses).

3. **Build each input** from `references/auction-contracts.md`: always send the URL or query and the cap. Cars & Bids: the keyword search `https://carsandbids.com/search?q=<make>%20<model>` with `maxResults: 20`, `maxPages: 1` (confirmed in a live run; the `/search/<make>/<model>` path needs the site's own model slug and returned nothing for `porsche/911`). BaT live: `searchQuery` and `maxResults: 10`; BaT pasted links: `listingUrls` as `[{"url": "<link>"}]` objects with `maxResults` equal to the number of links. Copart: `https://www.copart.com/lotSearchResults?free=true&query=<keywords>` with `maxResults: 20`; only the keyword applies, so filter year and damage after the run.

4. **Estimate the cost** with the price table: runs × start fee + rows × price per row. Cars & Bids is the costliest here (about USD 0.03 a row).

5. **Ask before the first paid run.** Before the first run in a conversation, however small, tell the user in one short message which Actors you will run, that they are paid Actors published by this plugin's author on Apify and billed to their Apify account, and the estimate, for example: "This runs a paid Actor published by this plugin's author on Apify (Cars & Bids): about USD 0.61 for 20 BMW M3 auctions, finished and live, billed to your Apify account. Go ahead?" Wait for a yes. A request for auction prices is not a yes. If the user declines, do not run anything. After a yes, ask again before any run estimated above USD 0.50 and before anything above an amount the user approved.

6. **Run the Actors** with the contract inputs only; at most 3 runs at a time.

7. **Wait for every run to finish**: `get-actor-run` with the `runId` and `waitSecs: 45`, repeated until `SUCCEEDED`, `FAILED`, `ABORTED` or `TIMED-OUT`, up to 10 times. Never report a run as done while it is still running, and never invent a bid or a result.

8. **Fetch the results**, whatever the status: `get-dataset-items` with `limit` equal to the cap.

9. **Sort and label** each row by kind (see `../used-car-search/references/market-rules.md`):
   - Cars & Bids: separate live from finished by `status`. Label a finished `price` "final bid (sale not confirmed)" unless the row says sold, since the Actor does not document reserve-not-met auctions. Ended rows have no end date.
   - Bring a Trailer: `sold` → "sold for"; `unsold` → "high bid, not sold" (never a sale price); `live` → "current bid at <scrapedAt>, ends <endsAt>".
   - Copart: `currentBid` (0 means no bid yet) is a live bid; `estimatedRetailValue` is Copart's estimate. Neither is a sale price. Show `primaryDamage` and the yard.
   Drop rows of other models. Never show Cars & Bids seller usernames or Bring a Trailer seller coordinates; summarize BaT excerpts and Cars & Bids descriptions in a few words.

10. **Answer** as below, then offer the next step: a fair-price check against dealer listings (`fair-price-check` skill), a saved watch of these auctions (`listing-watch` skill), or a CSV.

## Answer format

- One line on what was searched and where.
- For finished results with 5 or more rows of one kind: median and range (and middle half from 10), labelled with the kind; fewer than 5, list them.
- The table: source, car (year, make, model), kind, amount and currency, mileage (Cars & Bids; BaT only from the title), bids, status and end time, location, link (first 15 in chat).
- "Fetched <time and zone>. Bids and results are snapshots from each site at the time shown, not offers or valuations. Auction prices depend on the reserve, fees and the day; the sites do not document fees here."
- "Apify cost: about USD X for N rows in M runs, billed to your Apify account." Never quote the usage or cost figures in a run response.

If the user wants to bid or buy, give the lot link and say that registration, bidding and payment happen on the auction site, by them; bidding conditions are on the auction site.

## When things go wrong

- The vehicle-market-data server is not connected or a tool call returns an authorization error: the user signs in to Apify (a free account works) for this skill group with `hermes mcp login vehicle-market-data` in a terminal, then retries. If they switched the group off, `hermes mcp enable vehicle-market-data` turns it back on; do not turn it on for them.
- A tool named in the contract is missing from the server: ask the user to disconnect and reconnect the vehicle-market-data server.
- The rows are Hondas (Cars & Bids), a mixed featured-vehicle list (Copart) or the general live page (BaT) when the user asked for something else: a field was missing and the Actor ran its sample. Say so, do not present those rows, and rerun with the corrected input only after the user agrees.
- Cars & Bids returns zero rows, or its SUMMARY says a model slug does not exist: the words or slug did not match the site. Try shorter keywords (for example the model alone) after the user agrees, or ask them to paste the URL from the site.
- The user wants BaT past results by model: say the Actor cannot search BaT's archive; offer their pasted listing links (one row each) or BaT's free model page by hand.

## Approval and unattended runs

- Every call to the vehicle-market-data server is a paid or account-level call. The package marks the server `untrusted`, so Hermes asks the user to approve each call. That prompt is separate from the yes this skill asks for: get the yes first, then make the call.
- **A call that needs approval cannot run unattended.** In a cron job, `hermes chat -q`, a gateway with no approver, or any other run where nobody can answer, Hermes refuses it. Do not retry it, look for another way to make it, or schedule it. Say that the run needs the user's approval in a live chat, and stop.
- If nobody is there to say yes, do not start a paid run, even when Hermes would let it through (a tool the user answered Always for, or approvals switched off).
