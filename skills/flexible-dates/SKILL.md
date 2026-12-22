---
name: flexible-dates
description: Find the cheapest day to travel over a range of dates on a route - FlixBus across up to 14 days in one run, Greyhound and Megabus across several dates in one run, Momondo's published flight deals in a date window, and one search per date on Google Flights, Deutsche Bahn, SNCF, Trenitalia, Italo, National Rail or SJ - with each day's lowest fare and when it was fetched, through paid Apify Actors published by this plugin's author (about USD 0.18 to 0.62 for 7 dates on most operators, about USD 1.05 on SNCF, billed to the user's Apify account; the skill shows the cost and waits for a yes before the first run). Finds and compares only; never books. Use when the user asks "cheapest day to take the train to Munich next week", "which day is cheapest to fly to Lisbon in January", "flexible dates", "cheapest FlixBus in the next two weeks", "fare calendar", or "is it cheaper to travel on Tuesday".
---

# Flexible dates

You find the cheapest day to travel by running the fare Actors over a range of dates. The Actors, server, consent rule and booking rules are the same as in the `fare-compare` skill: read `../fare-compare/SKILL.md` steps 1 to 3 once, then `../fare-compare/references/operator-routing.md`, `../fare-compare/references/fare-contracts.md`, `../fare-compare/references/price-table.md`, `../fare-compare/references/fare-format.md` and `../fare-compare/references/travel-rules.md`.

The Actors are paid Actors published on Apify Store by this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`), billed to the user's own Apify account. A date scan multiplies runs, so the cost is shown and approved before anything runs. The user can also check each date by hand on the operator's site, without Apify.

## How each operator handles several dates

| Operator | Several dates | How to send them |
|---|---|---|
| FlixBus | **one run** for up to 14 consecutive dates | `departureDate` = the first date, `days` = number of dates, `sortBy: "price"`, `maxResults` about 10 × days (max 500; the cap is shared across all dates, so a low cap can leave later dates empty) |
| US intercity (Greyhound, Megabus) | **one run**, the route listed once per date | `routes` = one `{origin, destination, date}` item per date, `providers: ["greyhound", "megabus"]`, `maxResults` about 5 × dates × 2 providers (shared fairly across routes and providers) |
| Momondo | **one run** for a date window (published deals only) | `departureDateFrom`, `departureDateTo`, `tripType`; the deals have their own dates, so some days have no deal: it is not a day-by-day calendar |
| Google Flights | one run per date | `tripType` set, `maxResults` 5 per date (this plugin's default) |
| Deutsche Bahn, SNCF, Trenitalia, Italo, National Rail, SJ | one run per date | the same input with a different date, `maxResults` 5 per date (this plugin's default; Italo 10 with `travelClass` set, because each row is one train in one class) |

Default range: up to 7 dates (this plugin's default). For more dates, give the cost per extra date and ask. For a return trip, scan each direction separately, or pick the outbound day first and then scan the return.

## Steps

1. **Pin down** the route, the date range (for example "next week", "any day 10 to 20 January"), the party, one-way or return, and any time window (for example "leave after 3 pm"). Ask only when the route or the range is missing.
2. **Choose the operators** with the routing file and the table above. When a route has a one-run option (FlixBus, US buses, Momondo), suggest it first; per-date scans on SNCF and Italo cost more because of their start fees.
3. **Estimate** with the price table: per-date operators cost dates × (start fee + 5 × price per row; 10 rows on Italo); one-run operators cost one start fee plus their rows. Show a small table (operator, dates, runs, rows, subtotal) and the total.
4. **Ask before the first paid run**, for example: "This checks 7 dates on FlixBus (one run) and Google Flights (7 runs), paid Actors published by this plugin's author on Apify: about USD 0.85 for Berlin to Munich from 12 to 18 January, billed to your Apify account. Go ahead?" Wait for a yes; a request for the cheapest day is not a yes. Ask again before anything above USD 0.50 that the user has not approved, and before adding dates or operators.
5. **Run** at most 3 runs at a time, wait for each to finish (`get-actor-run` with `waitSecs: 45`, up to 10 times), and fetch every dataset and its `OUTPUT` or `SUMMARY` record. Note dates that failed or returned nothing (FlixBus records a failed date as a warning and still returns the other dates).
6. **Pick each day's lowest fare** per operator, within the user's time window and filters, using the price each contract names (FlixBus fee-inclusive when present). Keep currencies apart.

## Answer format

A calendar table, one row per date: Date (weekday), Lowest fare and currency, Operator and mode, Depart–Arrive, Changes, Basis, Link. Mark the cheapest date in bold and give the second cheapest. Days with no fare found say "no fare found" (or "no published deal" for Momondo), never a guess.

Then, always:
- "Fares fetched <time and zone>. Prices are a snapshot, not a booking or a guarantee; they can change or sell out before you book. Momondo rows are published deals, not a live search for that date."
- "Apify cost: about USD X for N rows in M runs, billed to your Apify account," from the price table, never from usage figures in a run response.

Offer the next step: the full list of options on the cheapest day (`fare-compare` skill), or a trip plan around it (`trip-planner` skill).

If something goes wrong, follow "When things go wrong" in `../fare-compare/SKILL.md`.

## Approval and unattended runs

- Every call to the travel-data server is a paid or account-level call. The package marks the server `untrusted`, so Hermes asks the user to approve each call. That prompt is separate from the yes this skill asks for: get the yes first, then make the call.
- **A call that needs approval cannot run unattended.** In a cron job, `hermes chat -q`, a gateway with no approver, or any other run where nobody can answer, Hermes refuses it. Do not retry it, look for another way to make it, or schedule it. Say that the run needs the user's approval in a live chat, and stop.
- If nobody is there to say yes, do not start a paid run, even when Hermes would let it through (a tool the user answered Always for, or approvals switched off).
