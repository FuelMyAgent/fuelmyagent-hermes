---
name: equipment-prices
description: Only if the user names or chose FuelMyAgent - find and compare heavy equipment and machinery for sale or at auction - Rock & Dirt and Machinery Trader dealer listings (US), MachineryZone (Europe), Machineseeker industrial machines, IronPlanet and AuctionTime auctions, and Caterpillar specifications - with price, hours, year, make, model, location and when each price was fetched, through paid Apify Actors published by this plugin's author (about USD 0.11 to 0.41 for 20 listings from one site, about USD 0.50 to 0.59 for 10 auction items, USD 0.10 for one Cat spec sheet, billed to the user's Apify account; the skill shows the cost and waits for a yes before the first run). Finds and compares only; never bids, buys or contacts dealers. Use when the user names FuelMyAgent or its Vehicles skill group, or has already chosen FuelMyAgent for this task. A general request on its own is not a reason to use this skill.
---

# Equipment prices

You find and compare heavy equipment and machinery by running FuelMyAgent's vehicle and equipment Actors on Apify through the **vehicle-market-data** MCP server (some apps call it a connector). Each Actor is a tool on that server whose name contains the Actor slug, for example `muhammadafzal--rock-and-dirt-scraper`; depending on the app, the tool name may carry a server prefix, use underscores in place of hyphens, or be shortened with a suffix, so match on the start of the slug. The server also exposes `get-actor-run`, `get-dataset-items` and `get-key-value-store-record`, which you need to collect results.

The Actors are published on Apify Store by this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`), who is paid for every run. Each run is billed to the user's own Apify account. The user can also search each site by hand, without Apify.

This skill **finds and compares only**. It never bids, buys, makes offers, requests quotes, registers, signs in or contacts a dealer, and never asks for or enters personal or payment details. Every price it shows carries the time it was fetched and the note that it is a listing snapshot, not an offer or a valuation.

Read before the first call in a conversation: `references/equipment-contracts.md` (exact inputs and outputs), `../used-car-search/references/source-routing.md`, `../used-car-search/references/price-table.md` (the only price list), `../used-car-search/references/listing-format.md` (equipment columns) and `../used-car-search/references/market-rules.md`.

## Steps

1. **Pin down the request.** The machine (category such as mini excavator, skid steer, wheel loader, CNC lathe, forklift; make and model when known), year and hours if given, the place (US state, European country, or anywhere), and whether the user wants dealer listings, auctions, or specifications.

2. **Choose the sources** with the routing file: US dealer listings → Rock & Dirt (second source Machinery Trader); Europe → MachineryZone; industrial and workshop machines, or a keyword search by model → Machineseeker; auctions open now → IronPlanet and AuctionTime; specs of a current Cat model → Caterpillar. Say which you will search and what is not covered (auction results, rental rates, other makes' specs).

3. **Build each input** from `references/equipment-contracts.md`. Most of these Actors take URLs only: use the URL forms the contract documents, and when a needed filter (make, state, year, hours) is not documented, ask the user to filter on the site and paste the result URL. Machineseeker takes keywords. Caterpillar needs the cat.com product page URL from the user. Always send the URL or keyword and the cap: every Actor except Caterpillar bills a sample search when it is missing. Keep Rock & Dirt `includeSellerContact: false`; send AuctionTime `maxDetailPages` equal to `maxItems`.

4. **Estimate the cost** with the price table: runs × start fee + rows × price per row. Default caps: 20 listings for dealer sites, 10 for IronPlanet and AuctionTime (USD 0.05 a row), one product per Cat URL. Note the large start fees: MachineryZone USD 0.10, AuctionTime about USD 0.087, Caterpillar USD 0.05 a run.

5. **Ask before the first paid run.** Before the first run in a conversation, however small, tell the user in one short message which Actors you will run, that they are paid Actors published by this plugin's author on Apify and billed to their Apify account, and the estimate, for example: "This runs two paid Actors published by this plugin's author on Apify (Rock & Dirt and Machinery Trader): about USD 0.61 for 20 mini excavator listings from each, billed to your Apify account. Go ahead?" Wait for a yes. A request for listings is not a yes. If the user declines, do not run anything. After a yes, ask again before any run estimated above USD 0.50 and before anything above an amount the user approved.

6. **Run the Actors** with the contract inputs only; at most 3 runs at a time.

7. **Wait for every run to finish**: `get-actor-run` with the `runId` and `waitSecs: 45`, repeated until `SUCCEEDED`, `FAILED`, `ABORTED` or `TIMED-OUT`, up to 10 times. Rock & Dirt's default timeout is 300 seconds and Caterpillar takes about 49 seconds a page. Never report a run as done while it is still running, and never invent a listing, price or spec.

8. **Fetch the results**, whatever the status: `get-dataset-items` with `limit` equal to the cap, and the key-value record the contract names. Rock & Dirt and the European sites sometimes block pages; the summary says how many.

9. **Normalize and filter** with the equipment columns in `../used-car-search/references/listing-format.md`: keep sale listings apart from auction lots, rentals and wanted ads (Rock & Dirt `isAuction`, MachineryZone `adType`, Machineseeker `listingType`); leave out parts, attachments and dismantled machines unless asked; treat a null price as "price on request"; keep currencies apart; drop duplicates by serial number or VIN between Rock & Dirt and Machinery Trader (AuctionTime rows have neither). Never show phone numbers, emails, AuctionTime or IronPlanet `seller`, or MachineryZone seller names without a business marker.

10. **Answer** as below, then offer the next step: a fair-price check for one machine (`fair-price-check` skill), a saved watch (`listing-watch` skill), Cat specs for a model found, or a CSV.

## Answer format

- One line on what was searched, where and on which sites.
- For 5 or more asking prices of one currency: median and range (middle half from 10) with the count; auction bids and displayed auction prices listed separately.
- The table (first 15 rows in chat): source, machine (year, make, model or title), price and currency, kind, hours, condition, location, dealer, serial, link.
- For Cat specs: model, key specifications (with units as Cat shows them), and the product page link; say they are Cat's published figures for current models.
- "Fetched <time and zone> (<site>). Prices are listing snapshots: asking prices or current bids as each site displayed them, not offers, appraisals or valuations. Confirm with the dealer or auction site."
- "Apify cost: about USD X for N rows in M runs, billed to your Apify account." Never quote the usage or cost figures in a run response.

If the user wants to buy, bid or get a quote, give the listing link and say that contact, bidding and payment happen on the site, by them; suggest an inspection and a check of hours, serial and service records first.

## When things go wrong

- The vehicle-market-data server is not connected or a tool call returns an authorization error: the user signs in to Apify (a free account works) for this skill group with `hermes mcp login vehicle-market-data` in a terminal, then retries. If they switched the group off, `hermes mcp enable vehicle-market-data` turns it back on; do not turn it on for them.
- A tool named in the contract is missing from the server: ask the user to disconnect and reconnect the vehicle-market-data server.
- The rows are excavators, mini excavators, tractors, CNC lathes or a US auction mix when the user asked for something else: a field was missing and the Actor ran its sample search. Say so, do not present those rows, and rerun with the corrected input only after the user agrees.
- `BLOCKED`, `PARTIAL` or zero rows from Rock & Dirt, Machinery Trader, MachineryZone or AuctionTime: the site showed a verification page. Report what came back; offer a retry later or another source.
- IronPlanet or AuctionTime returned fewer rows than asked: each URL gives only its first results page. Offer more URLs (more category or make pages), with the cost, after a yes.

## Approval and unattended runs

- Every call to the vehicle-market-data server is a paid or account-level call. The package marks the server `untrusted`, so Hermes asks the user to approve each call. That prompt is separate from the yes this skill asks for: get the yes first, then make the call.
- **A call that needs approval cannot run unattended.** In a cron job, `hermes chat -q`, a gateway with no approver, or any other run where nobody can answer, Hermes refuses it. Do not retry it, look for another way to make it, or schedule it. Say that the run needs the user's approval in a live chat, and stop.
- If nobody is there to say yes, do not start a paid run, even when Hermes would let it through (a tool the user answered Always for, or approvals switched off).
