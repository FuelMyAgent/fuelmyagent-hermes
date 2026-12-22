---
name: real-estate-cost-estimate
description: Estimate what a property search, sold-price check, records lookup, neighborhood report or agent list will cost on Apify with the Real Estate Research plugin, before running anything. Use when the user asks "how much will it cost", "price per listing", "is it free", "how is this billed", "cheapest way to get", "cost of 500 listings", "what does a neighborhood report cost", or wants to compare the prices of the Compass, HAR, Trulia, Rightmove, OnTheMarket, Land Registry, PropertyPal, Idealista, Immobiliare.it, Immowelt, Domain, realestate.co.nz, Dubizzle, Zameen, Crexi, NYC sales, New Jersey tax list, county records, building permit, Realtor.com agent, Property Finder broker, FBI crime, GreatSchools, air quality, internet provider or Census sources, or asks about Apify credits, plans or charges for this plugin.
---

# Real estate research cost estimate

Prices are in `../property-search/references/price-table.md` (FREE-tier Apify Store prices, read on 2026-12-17). Use that file as the only source; do not quote other numbers. Do not run any Actor from this skill.

## How billing works (two or three sentences when asked)

The plugin is free. Each source is a pay-per-event Actor that this plugin's author publishes on Apify Store, billed to the user's own Apify account: one event per row written to the dataset (a listing, a sale, a parcel, an agent, a school), plus a small start event per run. Searches that find nothing charge only the start event, and blocked or duplicate rows are not charged. Free Apify accounts include monthly usage credit; paid Apify plans get tiered discounts per row, about 20 percent on the top tiers for most of these Actors.

## Estimate

1. Route the request with `../property-search/references/source-routing.md` and count rows per Actor.
2. Count runs per Actor: one run per place for most listing Actors; Compass, Rightmove (up to 10 places) and Realtor.com agents (up to 50) take several places in one run; one run per year for Land Registry; one run per section for a neighborhood report.
3. Cost per Actor = runs × start fee + rows × price per row. Rightmove: rows = `maxResultsPerType` × data types × places, plus USD 0.25 per run with the market report. Dubizzle: USD 0.036 per listing with `fetchDetails: true` (always), plus USD 0.017 per run.
4. Present a small table (Actor, rows, runs, per row, subtotal) and the total as "about USD X". Say that the real charge is lower when the source has fewer rows than requested.
5. When the user asks for the cheapest option:
   - US homes: HAR at USD 0.004 a listing (Texas, for sale), Compass at about USD 0.0052, Trulia at USD 0.06 only as a fallback.
   - UK: Land Registry at USD 0.002 a sale is the cheapest sold-price source; OnTheMarket at USD 0.003 and Rightmove at USD 0.005 a listing; skip the USD 0.25 Rightmove report unless the yield is wanted.
   - Europe and Australia: Domain and PropertyPal at USD 0.002, Idealista at USD 0.002 (USD 0.003 with details), Immowelt at USD 0.003, Immobiliare.it at USD 0.005.
   - Records: NYC sales at USD 0.002 a sale, New Jersey at USD 0.02 a parcel, county records at USD 0.049 a parcel: send `maxResults` 5 for one address.
   - Neighborhood report: about USD 0.20 for one US ZIP code (GreatSchools is most of it at USD 0.012 a school); air quality alone about USD 0.01, though it currently returns no reading for most US cities.
   Examples: 100 homes for sale in one US city on Compass about USD 0.53; 500 Land Registry sales over 5 years about USD 1.03 (5 runs); 25 US agents with phones about USD 0.13; 20 Dubai rentals on Dubizzle about USD 0.74.
6. Add the rough time: seconds to a minute for the open-data and API sources (Land Registry can take a few minutes on its large yearly files), about 12 to 15 Compass for-sale listings a minute, about 7 seconds per Idealista listing with details, several minutes for Dubizzle and for GreatSchools runs over 20 schools.

If the user then says to go ahead, hand over to `property-search`, `sold-price-check`, `property-records`, `neighborhood-report` or `agent-broker-leads`, which ask for the yes before the first paid run.
