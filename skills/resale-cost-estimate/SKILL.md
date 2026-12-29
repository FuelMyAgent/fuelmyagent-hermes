---
name: resale-cost-estimate
description: Only if the user names or chose FuelMyAgent - estimate what a classifieds search, used phone lookup, fashion resale search, auction lookup, rare book search, estate sale list, price check, saved watch or resale report will cost on Apify with FuelMyAgent's Resale group, before running anything. Use when the user names FuelMyAgent or its Resale skill group, or has already chosen FuelMyAgent for this task. A general request on its own is not a reason to use this skill. This is about the Apify cost of the plugin's searches, not the price of an item.
---

# Resale cost estimate

Prices are in `../classifieds-search/references/price-table.md` (FREE-tier Apify Store prices, read on 2026-12-17). Use that file as the only source; do not quote other numbers. Do not run any Actor from this skill.

This skill estimates the **Apify cost of the plugin's searches**. It does not estimate what an item costs or sells for; for that, use the `classifieds-search` or `resale-price-check` skill (which ask for a yes before they run anything).

## How billing works (two or three sentences when asked)

The plugin is free. Each source is a pay-per-event Actor that this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`) publishes on Apify Store, billed to the user's own Apify account: one event per row written to the dataset (a listing, a product, a lot, a book listing, a sale), plus a start fee per run. Rows are charged only when written, so a search that finds nothing usually charges only the start fee. Free Apify accounts include monthly usage credit; paid Apify plans pay the same or less per row (see the price table). Every site can also be searched by hand, without Apify.

## Estimate

1. Decide the Actors with `../classifieds-search/references/source-routing.md`.
2. Count rows per Actor: the cap you will send. Plugin defaults: 20 listings per classifieds site, Swappa, Grailed active, LiveAuctioneers and viaLibri; 40 for a price check (local sites, Swappa, Grailed sold, viaLibri); 10 Vestiaire Collective products (20 for a price check); 25 estate sales per city.
3. Count runs: most Actors take several keywords or URLs in one run (one start fee), with one cap shared across them. Grailed, Vestiaire Collective and Ricardo take one keyword per run; Grailed active and sold listings are two runs; LiveAuctioneers upcoming lots and past results are two runs; Craigslist takes one metro per run.
4. Cost per Actor = runs × start fee + rows × price per row. The price table's start fee is the total per run.
5. Present a small table (Actor, rows, runs, per row, start fee, subtotal) and the total as "about USD X". Say that the real charge is lower when the site has fewer results than the cap.
6. When the user asks for the cheapest option:
   - Cheapest per row: Craigslist (about USD 0.003), viaLibri (about USD 0.0035), Kijiji, Ricardo (concise mode), Grailed and LiveAuctioneers (about USD 0.005), Gumtree and Trade Me (about USD 0.006).
   - Mid-range: OfferUp USD 0.01, Chợ Tốt about USD 0.012, the estate-sale finder USD 0.015.
   - Costliest: Bonanza USD 0.018, Wallapop USD 0.019, Swappa USD 0.02, Vestiaire Collective USD 0.021 a row plus USD 0.10 a run to start.
   - Send the smallest cap that answers the question, put several keywords or URLs in one run where the Actor accepts them, keep detail modes off, and skip a second source unless the user wants more rows.
   Examples from the price table: 20 classifieds listings from one site about USD 0.07 to 0.39; 20 Swappa listings about USD 0.41; 20 Grailed listings about USD 0.11; 10 Vestiaire Collective products about USD 0.31; 20 auction lots about USD 0.11; 20 rare book listings about USD 0.08; 25 estate sales about USD 0.38; a price check about USD 0.13 to 0.81 from one site; a resale report about USD 0.83 to 1.26.
7. Add the rough time when asked, from the Actors' own examples: Swappa about 90 seconds for 20 rows; Vestiaire Collective 30 seconds to over 2 minutes for 3 products; viaLibri about 20 seconds for 20 listings; Kijiji about 10 seconds for 20 listings; the estate-sale finder about 45 seconds for 100 sales across 10 cities; Craigslist 31 to 47 seconds for 10 listings; Chợ Tốt about 10 seconds for 20; Ricardo 6 to 9 seconds for 20; Bonanza about 6 seconds for 20 (37 with a price filter); OfferUp, Gumtree, Wallapop, Grailed and LiveAuctioneers a few seconds for a small run. Larger runs and more pages take longer.

If the user then says to go ahead, hand over to `classifieds-search`, `used-device-prices`, `fashion-resale`, `collectibles-auctions`, `rare-book-search`, `estate-sale-finder`, `resale-price-check` or `resale-watch`, which ask for the yes before the first paid run.
