---
name: ev-charging-check
description: Only if the user names or chose FuelMyAgent - check EV charging along a road trip - public chargers from the Open Charge Map registry near each stop or inside a map box, with operator, connector types, power in kW where recorded, status, access hours, last-verified date and a link - through a paid Apify Actor published by this plugin's author (about USD 0.02 for 20 stations near one stop, USD 0.06 for a three-stop trip, no start fee, billed to the user's Apify account; the skill shows the cost and waits for a yes before the first run). Registry data only, with no live availability or prices; never reserves or pays for a charge. Use when the user names FuelMyAgent or its Travel skill group, or has already chosen FuelMyAgent for this task. A general request on its own is not a reason to use this skill.
---

# EV charging check

You check public charging for a road trip by running FuelMyAgent's Open Charge Map Actor on Apify through the **travel-data** MCP server, as described in `../fare-compare/SKILL.md` (tool names, `get-actor-run`, `get-dataset-items`, `get-key-value-store-record`).

The Actor is published on Apify Store by this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`), who is paid for every run, and each run is billed to the user's own Apify account. The user can also browse openchargemap.org by hand, without Apify.

This skill **finds and compares only**: it never reserves a charger, starts a session, signs up to a network or pays, and never asks for account, vehicle registration or payment details. It reads a crowd-sourced registry: it cannot say whether a charger is free right now or what a session costs.

Read before the first call: `references/charging-contract.md` (input and output), `../fare-compare/references/price-table.md` (the only price list) and `../fare-compare/references/travel-rules.md` (fetched times, safety caveats).

## Steps

1. **Pin down the route**: start, end and the stops or towns along the way where the user would charge (ask for the car's range if the user wants stops suggested; otherwise use the towns they name, or towns spaced at about 70 percent of the stated range). Also the connector (CCS, CHAdeMO, Type 2, Tesla/NACS), whether only fast chargers matter, and the stations per stop (default 20).
2. **Get coordinates** for each stop. The Actor has no place search: use coordinates you know for the town center, label them approximate in the answer, or ask the user for them. A national park or long empty stretch can use a `boundingBox` instead.
3. **Build one input per stop**: `latitude`, `longitude`, `distance` (default 10 miles or 15 km for a town; 25 for a rural stop), `distanceUnit` in the user's units, `maxResults`. Leave the reference-ID filters empty, and never send `apiKey`.
4. **Estimate the cost**: USD 0.001 per station, no start fee, so stops × `maxResults` × 0.001 at most.
5. **Ask before the first paid run**, for example: "This runs EV Charging Station Locations (Open Charge Map), a paid Actor published by this plugin's author on Apify: at most about USD 0.06 for up to 20 stations near each of Grand Junction, Green River and Price, billed to your Apify account. Go ahead?" Wait for a yes; a request for chargers is not a yes. Ask again before any run estimated above USD 0.50.
6. **Run, wait and fetch** as in `../fare-compare/SKILL.md` steps 6 to 8 (at most 3 runs at a time). Read the run's `finishedAt`: it is the fetched time, because the rows have none.
7. **Filter** after the run as in the contract: connector type by `connections[].type`, fast charging by `powerKw` (50 kW or more is this plugin's rule of thumb), `usageType` public, `status` operational. Keep rows with unknown power as "power not recorded". Sort by highest power, then by most recent `dateLastVerified`.

## Answer format

One table per stop, in route order: Station, Address and town, Operator, Connectors and max kW, Points, Status, Last verified, Link. Then:
- "Fetched <run finishedAt, with zone> from Open Charge Map, a crowd-sourced registry. It has no live availability or prices; confirm each charger in the network's app or with the operator before relying on it, and plan a backup. Nothing has been reserved or paid for."
- Gaps: stops with no matching fast charger, and how far apart the matching stops are if you know the distances (say they are approximate).
- "Apify cost: about USD X for N stations in M runs, billed to your Apify account" (stations × USD 0.001).

Offer the next step: places to stay at the overnight stop (`stay-finder` skill), or a full trip plan (`trip-planner` skill).

## When things go wrong

- `OUTPUT` status `empty`: no stations within the radius; nothing was charged. Offer a wider `distance` or a different town.
- 100 stations came back: `maxResults` was missing. Say so; the rows were charged.
- Stations look far from the town: the coordinates were off. Check them with the user before rerunning.
- Authorization errors, missing tools, charge limits: as in `../fare-compare/SKILL.md`.

## Approval and unattended runs

- Every call to the travel-data server is a paid or account-level call. The package marks the server `untrusted`, so Hermes asks the user to approve each call. That prompt is separate from the yes this skill asks for: get the yes first, then make the call.
- **A call that needs approval cannot run unattended.** In a cron job, `hermes chat -q`, a gateway with no approver, or any other run where nobody can answer, Hermes refuses it. Do not retry it, look for another way to make it, or schedule it. Say that the run needs the user's approval in a live chat, and stop.
- If nobody is there to say yes, do not start a paid run, even when Hermes would let it through (a tool the user answered Always for, or approvals switched off).
