---
name: activity-finder
description: Find things to do at a destination - Eventbrite events on the travel dates (start time, venue, lowest ticket price, free flag), Google event listings as a fallback, AllTrails hikes (length, elevation gain, difficulty, rating, closures) and Tripadvisor attraction ratings - through paid Apify Actors published by this plugin's author (about USD 0.06 for 20 events, USD 0.08 for 5 trails, USD 0.05 for 10 attractions, billed to the user's Apify account; the skill shows the cost and waits for a yes before the first run). Never buys tickets or registers. Use when the user asks "what's on in London this weekend", "concerts in Chicago next week", "events in Lisbon while I'm there", "best hikes near Denver", "trails in Zion", "top attractions in Rome", or wants things to do on a trip.
---

# Activity finder

You find things to do by running FuelMyAgent's Actors on Apify through the **travel-data** MCP server, as described in `../fare-compare/SKILL.md` (tool names, `get-actor-run`, `get-dataset-items`, `get-key-value-store-record`).

The Actors are published on Apify Store by this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`), who is paid for every run, and each run is billed to the user's own Apify account. The user can also browse Eventbrite, Google, AllTrails and Tripadvisor by hand, without Apify.

This skill **finds and compares only**: it never buys tickets, registers, RSVPs or pays, and never asks for names, contact or payment details.

Read before the first call: `references/activity-contracts.md` (Eventbrite, Google Events, AllTrails), `../stay-finder/references/stay-contracts.md` (Tripadvisor), `../fare-compare/references/price-table.md` (the only price list) and `../fare-compare/references/travel-rules.md` (no booking, fetched times, people).

## Sources

| Need | Actor | Notes |
|---|---|---|
| Events on the travel dates | `eventbrite-event-scraper` | the primary events source: times with a UTC offset, venue, lowest ticket price, free flag; date windows only (`this-weekend`, `next-week` ...), so filter by the travel dates afterwards |
| Events where Eventbrite has few | `google-events` | fallback: about 4 events per topic with a date window, no prices, dates without a time zone |
| Hikes and trails | `alltrails-scraper` | by park, city, state or country, or keyword search; no dates |
| Sights and attractions | `tripadvisor-review-hospitality-leads` with `hospitalityType: "attraction"` | rating 1-5, review count, address |

## Steps

1. **Pin down** the destination, the travel dates, and what kind of things (events by topic, hikes, sights, or a mix). Default count: 20 events, 5 trails, 10 attractions. Ask only when the destination is missing.
2. **Build the input** from the contract:
   - Eventbrite: `searchQueries` from the user's interests (or a few broad ones such as "music", "food", "festival"), `location` as an Eventbrite slug, the `dateFilter` window that covers the dates (otherwise `all`), `startUrls: []`, `maxResults`, `includeDescription: false`, `includeOrganizer: false`.
   - Google Events (only when Eventbrite returns few events for the place, or the user asks): `searchQueries`, `location` as "City, Country", `dateFilter`, `maxResults`, `responseFormat: "concise"`.
   - AllTrails: a `mode` with its source (`park`, `city` and `state`, `country`, or `searchQuery`), filters the user gave, `maxItems`.
   - Tripadvisor: "things to do in <place>" or the user's interest with "in <place>", `location`, `hospitalityType: "attraction"`, `maxResults`, `includeReviews: false`, `maxReviewsPerListing: 0`.
3. **Estimate the cost** from the price table.
4. **Ask before the first paid run**, for example: "This runs Eventbrite Event Scraper, a paid Actor published by this plugin's author on Apify: about USD 0.06 for up to 20 events in Chicago next week, billed to your Apify account. Go ahead?" Wait for a yes; a request for things to do is not a yes. Ask again before any run estimated above USD 0.50 and before adding the Google Events fallback.
5. **Run, wait and fetch** as in `../fare-compare/SKILL.md` steps 6 to 8.
6. **Filter**: keep events whose `startDate` falls on the travel dates (in the event's own offset), drop past events and duplicates across topics, and keep trails with `isClosed: false` unless the user wants to see closures (mark closed ones).

## Answer format

- **Events** table, by date: Date and time (local, with the offset), Event, Venue and city, From price or Free, Link. Google Events rows show the card's `dateText` beside the parsed date and no price.
- **Trails** table: Trail, Park or area, Length (km and miles), Elevation gain, Difficulty, Est. time, Rating (reviews), Link; closed trails marked.
- **Attractions** table: Name, Rating /5 (reviews), Address, Link.
- Then: "Listings fetched <time and zone>. Ticket prices are the lowest published price at that time; check every tier, dates and availability on the event page. Nothing has been bought or booked. Check trail conditions and closures with the park before you go." and "Apify cost: about USD X for N listings in M runs, billed to your Apify account."

Offer the next step: restaurants nearby (`restaurant-finder` skill), places to stay (`stay-finder` skill), or a full trip plan (`trip-planner` skill).

## When things go wrong

- Eventbrite events are from New York when the user asked elsewhere: `location` was missing. Rerun with the slug after the user agrees.
- Eventbrite returned events from a sample page: `startUrls` was not sent as `[]`. Say so; the rows were charged. Rerun with `startUrls: []` after the user agrees.
- Google Events returned events outside the window: its date filter is a hint; filter them out and say so.
- AllTrails returned a state's top trails instead of a park: the mode or source was wrong. Rerun with the right mode after the user agrees.
- Authorization errors, missing tools, charge limits: as in `../fare-compare/SKILL.md`.

## Approval and unattended runs

- Every call to the travel-data server is a paid or account-level call. The package marks the server `untrusted`, so Hermes asks the user to approve each call. That prompt is separate from the yes this skill asks for: get the yes first, then make the call.
- **A call that needs approval cannot run unattended.** In a cron job, `hermes chat -q`, a gateway with no approver, or any other run where nobody can answer, Hermes refuses it. Do not retry it, look for another way to make it, or schedule it. Say that the run needs the user's approval in a live chat, and stop.
- If nobody is there to say yes, do not start a paid run, even when Hermes would let it through (a tool the user answered Always for, or approvals switched off).
