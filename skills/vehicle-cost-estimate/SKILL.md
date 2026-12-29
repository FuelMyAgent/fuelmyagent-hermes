---
name: vehicle-cost-estimate
description: Only if the user names or chose FuelMyAgent - estimate what a car listing search, fair-price check, auction lookup, EV comparison, equipment search, junkyard search, saved watch or market report will cost on Apify with FuelMyAgent's Vehicles group, before running anything. Use when the user names FuelMyAgent or its Vehicles skill group, or has already chosen FuelMyAgent for this task. A general request on its own is not a reason to use this skill. This is about the Apify cost of the plugin's searches, not the price of a vehicle.
---

# Vehicle cost estimate

Prices are in `../used-car-search/references/price-table.md` (FREE-tier Apify Store prices, read on 2026-12-17). Use that file as the only source; do not quote other numbers. Do not run any Actor from this skill.

This skill estimates the **Apify cost of the plugin's searches**. It does not estimate what a car or machine costs; for that, use the `used-car-search`, `fair-price-check` or `equipment-prices` skill (which ask for a yes before they run anything).

## How billing works (two or three sentences when asked)

The plugin is free. Each source is a pay-per-event Actor that this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`) publishes on Apify Store, billed to the user's own Apify account: one event per row written to the dataset (a listing, an auction, a lot, a vehicle record, a yard car, a product), plus a start fee per run (none for IronPlanet). Rows are charged only when written, so a search that finds nothing usually charges only the start fee. Free Apify accounts include monthly usage credit; paid Apify plans pay the same or less per row (see the price table). Every site can also be searched by hand, without Apify.

## Estimate

1. Decide the Actors with `../used-car-search/references/source-routing.md`.
2. Count rows per Actor: the cap you will send. Plugin defaults: 20 listings per car site (Cars For Sale 10); 40 CARFAX and 50 AutoScout24, Trade Me or YallaMotor for a price check; 20 Cars & Bids auctions, 10 Bring a Trailer auctions, 20 Copart lots; 10 EV Database records per model; 25 Row52 cars; 20 listings per equipment dealer site (Rock & Dirt 40 for a price check); 10 IronPlanet or AuctionTime items; one Caterpillar product per URL.
3. Count runs: most Actors take several URLs or keywords in one run (one start fee), with one cap shared across them. EV Database and Row52 take one search per run, and CARFAX one ZIP code, make and model per run unless the user pastes URLs. A fair-price check or report is one run per site.
4. Cost per Actor = runs × start fee + rows × price per row. AutoScout24's start fee is four events (about USD 0.074) and MachineryZone's two (USD 0.10); the price table already gives the total per run.
5. Present a small table (Actor, rows, runs, per row, start fee, subtotal) and the total as "about USD X". Say that the real charge is lower when the site has fewer results than the cap.
6. When the user asks for the cheapest option:
   - Cheapest per row: AutoScout24 (USD 0.002, but about USD 0.074 a run to start), YallaMotor and Row52 (USD 0.003), EV Database, Trade Me and Machineseeker (about USD 0.005).
   - Mid-range: CARFAX, CarMax, Rock & Dirt and MachineryZone about USD 0.01 a row (CarMax and MachineryZone also USD 0.10 a run to start); Bring a Trailer USD 0.014; Copart USD 0.016; Machinery Trader USD 0.02; Cars For Sale USD 0.025.
   - Costliest: Cars & Bids about USD 0.03, IronPlanet, AuctionTime and Caterpillar USD 0.05 a row (AuctionTime also about USD 0.087 a run to start, Caterpillar USD 0.05).
   - Send the smallest cap that answers the question, put several URLs in one run where the Actor accepts them, and skip a second source unless the user wants more rows.
   Examples from the price table: 20 car listings from one site about USD 0.07 to 0.30; a fair-price check about USD 0.16 (Gulf) to 0.71 (US car, two sites) or 0.81 (US equipment, two sites); 20 Cars & Bids auctions about USD 0.61; three EV models about USD 0.17; 25 junkyard cars about USD 0.08; 20 equipment listings about USD 0.11 to 0.41; a market report for one car about USD 1.31.
7. Add the rough time when asked: run times are documented for only some Actors. Rock & Dirt takes about 39 seconds for 10 listings with details, Machinery Trader about 40 seconds for 3, Caterpillar about 49 seconds a product page; EV Database a few seconds. Larger runs and detail pages take longer.

If the user then says to go ahead, hand over to `used-car-search`, `fair-price-check`, `car-auctions`, `ev-specs`, `equipment-prices`, `salvage-yard-search` or `listing-watch`, which ask for the yes before the first paid run.
