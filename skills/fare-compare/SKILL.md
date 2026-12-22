---
name: fare-compare
description: Compare train, bus and flight fares for a route and date - Deutsche Bahn, SNCF, Trenitalia, Italo, National Rail, SJ, FlixBus, Greyhound and Megabus (with Amtrak times), Google Flights and Momondo deals - showing times, changes, fare, seats and when each price was fetched, through paid Apify Actors published by this plugin's author (about USD 0.05 to 0.16 per operator searched, about USD 0.22 for a route on three modes, billed to the user's Apify account; the skill shows the cost and waits for a yes before the first run). Finds and compares only; never books, pays or enters personal details. Use when the user asks "train or bus from Berlin to Munich", "cheapest way to get from London to Manchester", "compare train and flight Paris to Milan", "Frecciarossa vs Italo prices", "FlixBus price", "Greyhound New York to Boston", "flights SFO to Chicago on Jan 15", or wants fares for a route and date.
---

# Fare compare

You compare fares by running FuelMyAgent's travel Actors on Apify through the **travel-data** MCP server (some apps call it a connector). Each Actor is a tool on that server whose name contains the Actor slug, for example `muhammadafzal--flixbus-route-price-scraper`; depending on the app, the tool name may carry a server prefix, use underscores in place of hyphens, or be shortened with a suffix, so match on the start of the slug. The server also exposes `get-actor-run`, `get-dataset-items` and `get-key-value-store-record`, which you need to collect results.

The Actors are published on Apify Store by this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`), who is paid for every run. Each run is billed to the user's own Apify account. The user can also check every operator's timetable and fares by hand on its own site, without Apify.

This skill **finds and compares fares only**. It never books, reserves or pays, never signs in to an operator, and never enters or asks for payment or personal details (names, birth dates, passport, email, phone, cards). Every fare it shows carries the time it was fetched and the note that it is not a booking or a guarantee.

Read before the first call in a conversation: `references/operator-routing.md` (which operator covers which country), `references/fare-contracts.md` (exact inputs and outputs), `references/price-table.md` (the only price list), `references/fare-format.md` (columns, price basis, layout) and `references/travel-rules.md` (no booking, fetched times, people, safety).

## Steps

1. **Pin down the request.** You need an origin, a destination and a date (a time window helps). Infer what you can: "London to Manchester next Friday morning, 2 adults" is a route, a date, a window and a party. The default party is one adult; the default is one-way unless the user says return. Ask only when the origin, destination or date is missing or ambiguous. Never ask for names, ages beyond what a fare needs, or any contact or payment detail.

2. **Choose the operators** with `references/operator-routing.md`: the national rail operator for a domestic route (both Trenitalia and Italo in Italy), FlixBus for buses, the US intercity Actor for US buses, and Google Flights when a flight is a real option. Tell the user which operators you will search and which modes are not covered for this route. For a cross-border train, follow the routing file.

3. **Build each input** from `references/fare-contracts.md`. Always send origin and destination, an explicit date, a time (the user's, otherwise 06:00 for trains), the passenger counts the Actor takes and the cap: every Actor bills a sample route, tomorrow's date or a large default cap when a field is left out. Use the station names, city names or IATA codes each contract asks for; if you are not sure of an airport code, ask the user or look it up with the OurAirports Actor (paid). For Google Flights always send `tripType`. For a return journey: Trenitalia and National Rail take a return date in the same run, Google Flights takes `roundTrip`, Momondo lists round-trip deals with `tripType: roundtrip`, and every other Actor needs a second run with the stations swapped.

4. **Estimate the cost** with `references/price-table.md`: for each Actor, runs × start fee + rows × price per row. Default caps: 10 rows per rail operator (SNCF 5), 10 FlixBus trips, 20 US trips, 10 Google Flights fares, 10 Momondo deals (20 for a date window).

5. **Ask before the first paid run.** Before the first run in a conversation, however small, tell the user in one short message which Actors you will run, that they are paid Actors published by this plugin's author on Apify and billed to their Apify account, and the estimate, for example: "This runs three paid Actors published by this plugin's author on Apify (Deutsche Bahn, FlixBus and Google Flights): about USD 0.22 for 10 options each for Berlin to Munich on 20 December, billed to your Apify account. Go ahead?" Wait for a yes. A request for fares ("compare trains and buses to Munich") is not a yes. If the user declines, do not run anything. After a yes, ask again before any run estimated above USD 0.50 and before anything above an amount the user approved.

6. **Run the Actors.** Call each tool with the input from the contract; never add fields the contract does not list. Start at most 3 runs at a time.

7. **Wait for every run to finish.** A tool response with status `RUNNING` or `READY` is not a result. Call `get-actor-run` with the `runId` and `waitSecs: 45`, repeat until the status is `SUCCEEDED`, `FAILED`, `ABORTED` or `TIMED-OUT`, up to 10 times. Never report a run as done while it is still running, and never invent a fare or a train.

8. **Fetch the results**, whatever the status: `get-dataset-items` with the run's default `datasetId` and `limit` equal to the cap, and the key-value record the contract names (`OUTPUT` or `SUMMARY`) for the outcome, the stop reason and warnings. A run can succeed with fewer rows than asked: the operator had fewer departures, a filter removed them, the date is beyond the sales horizon, the run reached its charge limit, or the site blocked the search. Say which.

9. **Normalize and filter** with `references/fare-format.md`: keep local times and currencies, label each price's basis, apply the user's time window and filters to every source, and drop rows from a sample route or another date (and say so).

10. **Answer** as below, then offer the natural next step: the cheapest day around this date (`flexible-dates` skill), stays and things to do at the destination (`stay-finder`, `restaurant-finder` and `activity-finder` skills), a full trip plan (`trip-planner` skill), or a CSV.

## Answer format

Follow the layout in `references/fare-format.md`: one line on the route, date, party and operators searched; a "cheapest by mode" table; the full options table (first 15 rows in chat); then, always:

- "Fares fetched <time and zone>. Prices are a snapshot from each operator's site, not a booking or a guarantee; they can change or sell out. Book on the operator's own site." Use each row's `searchedAt` or `scrapedAt`.
- "Apify cost: about USD X for N rows in M runs, billed to your Apify account." Work it out from `references/price-table.md`. Never quote the usage or cost figures in a run response.

Rules:
- Show every price with its currency and basis (per adult, total for the party, round-trip total, "from" price, or basis not stated). Never multiply a one-adult fare for a group or rank fares in different currencies as if they were equal.
- Say which operators were not searched and which modes are not covered. The cheapest fare found is the cheapest among the operators searched, not on the route.
- If the user asks to book, give the link from the row and say that booking and payment happen on the operator's own site, by them.

## When things go wrong

- The travel-data server is not connected or a tool call returns an authorization error: the user signs in to Apify (a free account works) for this skill group with `hermes mcp login travel-data` in a terminal, then retries. If they switched the group off, `hermes mcp enable travel-data` turns it back on; do not turn it on for them.
- A tool named in the contract is missing from the server: the connection is older than the Actor list. Ask the user to disconnect and reconnect the travel-data server.
- The rows are for Berlin to Munich, Paris to Lyon, Rome to Florence, Milan to Rome, London to Manchester, Stockholm to Gothenburg, New York to Boston, JFK to LAX or JFK to London when the user asked for something else, or for tomorrow instead of the asked date: a field was missing and the Actor used its default. Say so, do not present those rows, and rerun with the corrected input only after the user agrees, since the rows were charged.
- A station or city is not recognized (`REJECTED`, `NOTFOUND` or zero rows): suggest the operator's spelling (for example `München Hbf`, `Firenze S. M. Novella`, `Göteborg Central`) or ask the user, and rerun only after they agree.
- The run ended `BLOCKED` or `FAILED` with no rows: the operator's site refused the search; no rows were charged. Offer to retry later or another operator.
- Google Flights ends with zero fares (`OUTPUT` status `EMPTY`) on a route that clearly has flights: say Google Flights returned no fares, not that there are no flights, and offer Momondo's published deals for the route (a separate paid run, after the user agrees).
- The run reports a charge limit or "maximum cost per run": the Actor's or the user's spending limit stopped it (SNCF's default stops at USD 0.25). Report the rows delivered and suggest a smaller run.
- Google Flights prices look too high for a one-way trip: check that `tripType` was `oneWay`; on round trips `price` is the round-trip total.

## Approval and unattended runs

- Every call to the travel-data server is a paid or account-level call. The package marks the server `untrusted`, so Hermes asks the user to approve each call. That prompt is separate from the yes this skill asks for: get the yes first, then make the call.
- **A call that needs approval cannot run unattended.** In a cron job, `hermes chat -q`, a gateway with no approver, or any other run where nobody can answer, Hermes refuses it. Do not retry it, look for another way to make it, or schedule it. Say that the run needs the user's approval in a live chat, and stop.
- If nobody is there to say yes, do not start a paid run, even when Hermes would let it through (a tool the user answered Always for, or approvals switched off).
