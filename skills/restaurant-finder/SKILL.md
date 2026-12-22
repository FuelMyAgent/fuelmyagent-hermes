---
name: restaurant-finder
description: Find places to eat at a destination - OpenTable restaurants (rating and sub-ratings, cuisine, price band, address, map position), Tabelog in Japan (rating, lunch and dinner budget, hours, closed days) and Tripadvisor restaurant ratings anywhere - through paid Apify Actors published by this plugin's author (about USD 0.05 to 0.11 for 10 restaurants, billed to the user's Apify account; the skill shows the cost and waits for a yes before the first run). Never books a table and returns no time slots. Use when the user asks "where to eat in Chicago", "best Italian restaurants in Boston", "ramen in Shibuya", "Tabelog ratings", "restaurants near my hotel in Lisbon", "fine dining in New York under $50", or wants restaurants for a trip.
---

# Restaurant finder

You find restaurants by running FuelMyAgent's Actors on Apify through the **travel-data** MCP server, as described in `../fare-compare/SKILL.md` (tool names, `get-actor-run`, `get-dataset-items`, `get-key-value-store-record`).

The Actors are published on Apify Store by this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`), who is paid for every run, and each run is billed to the user's own Apify account. The user can also browse OpenTable, Tabelog and Tripadvisor by hand, without Apify.

This skill **finds and compares only**: it never books a table, joins a waitlist or pays, and never asks for names, contact or payment details.

Read before the first call: `references/restaurant-contracts.md` (OpenTable and Tabelog), `../stay-finder/references/stay-contracts.md` (Tripadvisor), `../fare-compare/references/price-table.md` (the only price list) and `../fare-compare/references/travel-rules.md` (no booking, fetched times, reviews and people).

## Sources

| Destination or need | Actor | Notes |
|---|---|---|
| Cities where OpenTable has coverage (mostly US; also London, Toronto and others it lists) | `opentable-scraper` | free-text search; ratings, cuisine, price band, address; reviews off by default (billed per review) |
| Japan | `tabelog-japan-restaurant-scraper` | needs a Tabelog search or restaurant URL; ask the user to paste one for their area and cuisine |
| Anywhere, or as a second view | `tripadvisor-review-hospitality-leads` with `hospitalityType: "restaurant"` | rating 1-5, review count, price level, address; reviews off by default |

For a city outside OpenTable's coverage and outside Japan, use Tripadvisor. If OpenTable returns few or no restaurants for a city, say so and offer Tripadvisor.

## Steps

1. **Pin down** the destination (and neighborhood or hotel area if given), cuisine, budget, count (default 10) and filters (minimum rating, outdoor seating, open on a given day). Ask only when the destination is missing.
2. **Build the input** from the contract: OpenTable `searchTerms` that include the place (for example "sushi San Francisco"), `maxResults`, `includeReviews: false`; Tabelog `startUrls` from the user (never run it without one: the default URL is a billed Shibuya ramen search), `maxResults`, `maxPages: 1`; Tripadvisor a query with "in <place>", `location`, `hospitalityType: "restaurant"`, `maxResults`, `includeReviews: false`, `maxReviewsPerListing: 0`.
3. **Estimate the cost** from the price table (OpenTable reviews cost USD 0.003 each when turned on).
4. **Ask before the first paid run**, for example: "This runs OpenTable Scraper, a paid Actor published by this plugin's author on Apify: about USD 0.10 for 10 Italian restaurants in Chicago, billed to your Apify account. Go ahead?" Wait for a yes; a request for restaurants is not a yes. Ask again before any run estimated above USD 0.50 and before turning on reviews.
5. **Run, wait and fetch** as in `../fare-compare/SKILL.md` steps 6 to 8.
6. **Filter and sort** by the user's criteria, then by rating with review counts beside it. Keep each source's rating scale in its own column (OpenTable 1-5, Tripadvisor 1-5, Tabelog its own scale).

## Answer format

One table per source: Name, Cuisine, Area or address, Rating (reviews), Price band or budget, Hours when known, Link. Leave out empty columns. Then:
- "Listings fetched <time and zone>. No table has been booked; check opening hours and book on the restaurant's or OpenTable's own page."
- "Apify cost: about USD X for N restaurants in M runs, billed to your Apify account," from the price table.
- When reviews were requested: short themes with counts, no reviewer names, initials or locations.

Offer the next step: things to do nearby on the travel dates (`activity-finder` skill), places to stay (`stay-finder` skill), or a trip plan (`trip-planner` skill).

## When things go wrong

- Tabelog returned Shibuya ramen when the user asked for something else: `startUrls` was missing. Say so and rerun with the user's URL after they agree.
- OpenTable returned restaurants from another city: the search term did not include the place. Rerun with the place in the term after the user agrees.
- Tabelog `warnings` mention a challenge page: Tabelog refused some pages; report what came back.
- Authorization errors, missing tools, charge limits: as in `../fare-compare/SKILL.md`.

## Approval and unattended runs

- Every call to the travel-data server is a paid or account-level call. The package marks the server `untrusted`, so Hermes asks the user to approve each call. That prompt is separate from the yes this skill asks for: get the yes first, then make the call.
- **A call that needs approval cannot run unattended.** In a cron job, `hermes chat -q`, a gateway with no approver, or any other run where nobody can answer, Hermes refuses it. Do not retry it, look for another way to make it, or schedule it. Say that the run needs the user's approval in a live chat, and stop.
- If nobody is there to say yes, do not start a paid run, even when Hermes would let it through (a tool the user answered Always for, or approvals switched off).
