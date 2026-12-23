---
name: stay-finder
description: Only if the user names or chose FuelMyAgent - find places to stay at a destination - hostels from Hostelz worldwide (rating out of 10, review count, the price range Hostelz shows, address, map position, link) and hotel ratings from Tripadvisor (rating 1-5, review count, star breakdown, address) - through paid Apify Actors published by this plugin's author (about USD 0.18 for 10 hostels and USD 0.05 for 10 hotel ratings, billed to the user's Apify account; the skill shows the cost and waits for a yes before the first run). Shows no live room availability or prices for dates and never books a bed or room. Use when the user names FuelMyAgent or its Travel skill group, or has already chosen FuelMyAgent for this task. A general request on its own is not a reason to use this skill.
---

# Stay finder

You find places to stay by running FuelMyAgent's Actors on Apify through the **travel-data** MCP server, as described in `../fare-compare/SKILL.md` (tool names, `get-actor-run`, `get-dataset-items`, `get-key-value-store-record`).

The Actors are published on Apify Store by this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`), who is paid for every run, and each run is billed to the user's own Apify account. The user can also browse Hostelz and Tripadvisor by hand, without Apify.

This skill **finds and compares only**: it never checks availability, books, reserves or pays, and never asks for names, contact or payment details. Neither source returns a price for the user's dates.

Read before the first call: `references/stay-contracts.md` (inputs and outputs), `../fare-compare/references/price-table.md` (the only price list) and `../fare-compare/references/travel-rules.md` (no booking, fetched times, reviews and people).

## Sources

| Need | Actor | What it gives |
|---|---|---|
| Hostels, worldwide | `hostelz-hostel-listings-scraper` | rating out of 10, review count, price range text without dates, address, coordinates, amenities, Hostelz link |
| Hotels (and guesthouses Tripadvisor lists as hotels), worldwide | `tripadvisor-review-hospitality-leads` with `hospitalityType: "hotel"` | traveler rating 1-5, review count, star breakdown, address, price level text, Tripadvisor link; no nightly prices |

Use Hostelz for budget and hostel stays, Tripadvisor for hotel ratings, both when the user just asks "where to stay". The plugin has no source for hotel room prices or availability for dates: say so, and suggest checking prices on the hotel's or a booking site's own pages.

## Steps

1. **Pin down** the destination (city, and the country for Hostelz's `Country/City` form), the kind of stay (hostel, hotel, either), the count (default 10), and filters (minimum rating, neighborhood, private room, budget). Ask only when the destination is missing or ambiguous.
2. **Build the input** from the contract. Hostelz: `locations` in `Country/City` form and **always `maxResults`** (its default is 1). Tripadvisor: a query naming the place after "in", the same place in `location`, `hospitalityType`, `maxResults`, and `includeReviews: false`, `maxReviewsPerListing: 0` unless the user asked what reviewers say.
3. **Estimate the cost** from the price table: start fee + rows × price per row for each Actor.
4. **Ask before the first paid run**, for example: "This runs Hostelz Hostel Listings Scraper, a paid Actor published by this plugin's author on Apify: about USD 0.18 for 10 hostels in Prague, billed to your Apify account. Go ahead?" Wait for a yes; a request for stays is not a yes. Ask again before any run estimated above USD 0.50 and before anything above an amount the user approved.
5. **Run, wait and fetch** as in `../fare-compare/SKILL.md` steps 6 to 8 (at most 3 runs at a time; wait for a terminal status; read the dataset and the `OUTPUT` record).
6. **Filter and sort**: apply the user's filters, sort by rating with the review count beside it (a 9.5 from 4 reviews is not a 9.0 from 900), and keep Hostelz ratings (out of 10) and Tripadvisor ratings (out of 5) in separate tables. Mark Tripadvisor `isSponsored: true` rows as sponsored.

## Answer format

- **Hostels** table: Name, Area or neighborhood, Rating /10 (reviews), Price range (as Hostelz shows it, or "not shown" when `priceText` is null), Link.
- **Hotels** table: Name, Address, Rating /5 (reviews), Star breakdown when useful, Price level when shown, Link.
- Then: "Listings fetched <time and zone>. Hostelz prices are the ranges shown on its pages, not prices for your dates; availability and prices must be checked on the property's or booking site's own page. Nothing has been booked." and "Apify cost: about USD X for N listings in M runs, billed to your Apify account," worked out from the price table.
- When reviews were requested: a few short themes per property with counts ("3 of 3 recent reviews mention the location"), no reviewer names.

Offer the next step: restaurants nearby (`restaurant-finder` skill), things to do on the travel dates (`activity-finder` skill), fares to get there (`fare-compare` skill), or a full trip plan (`trip-planner` skill).

## When things go wrong

- Hostelz `NOTFOUND`: the `Country/City` spelling does not match Hostelz URLs (for example `USA/New-York-City`, `Czech-Republic/Prague`). Suggest the spelling and rerun only after the user agrees.
- Hostelz returned 1 hostel: `maxResults` was missing. Rerun with the cap after the user agrees.
- Tripadvisor rows are in New York when the user asked elsewhere: the query had no "in <place>" and `location` was missing. Say so and rerun with the place after the user agrees, since the rows were charged.
- Tripadvisor picked the wrong town of the same name: the `OUTPUT` warning names the others; rerun with the region or country added.
- Authorization errors, missing tools, charge limits: as in `../fare-compare/SKILL.md`.

## Approval and unattended runs

- Every call to the travel-data server is a paid or account-level call. The package marks the server `untrusted`, so Hermes asks the user to approve each call. That prompt is separate from the yes this skill asks for: get the yes first, then make the call.
- **A call that needs approval cannot run unattended.** In a cron job, `hermes chat -q`, a gateway with no approver, or any other run where nobody can answer, Hermes refuses it. Do not retry it, look for another way to make it, or schedule it. Say that the run needs the user's approval in a live chat, and stop.
- If nobody is there to say yes, do not start a paid run, even when Hermes would let it through (a tool the user answered Always for, or approvals switched off).
