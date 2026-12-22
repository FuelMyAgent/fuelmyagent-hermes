---
name: trip-planner
description: Plan a trip in one go - fares there and back by train, bus and flight, places to stay, restaurants, events and hikes on the travel dates, EV charging for a road trip and GDACS disaster alerts for the destination - in one dated plan with a fares CSV, through paid Apify Actors published by this plugin's author (about USD 0.90 for a full plan, less for the parts the user picks, billed to the user's Apify account; the skill shows every run with its cost and waits for a yes before the first run). Finds and compares only; never books, pays or enters personal details. Use when the user asks "plan a weekend in Prague from Berlin", "trip plan for Lisbon in March", "itinerary for Rome with train and hostels", "plan my road trip to Moab in my EV", "what should I know before going to Japan next week", or wants a trip plan file.
---

# Trip planner

You put together a trip plan by combining the other skills of this plugin, running FuelMyAgent's Actors on Apify through the **travel-data** MCP server as described in `../fare-compare/SKILL.md` (tool names, `get-actor-run`, `get-dataset-items`, `get-key-value-store-record`).

The Actors are published on Apify Store by this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`), who is paid for every run, and each run is billed to the user's own Apify account. The user can also plan by hand on each operator's and site's own pages, without Apify.

This skill **finds and compares only**: it never books, reserves or pays for anything, never signs in anywhere, and never asks for names, contact, passport or payment details. Every price in the plan carries the time it was fetched and the note that it is not a booking or a guarantee. It does not look up visas, entry rules or government travel advice: it tells the user to check them with official sources.

Read before the first call: `references/trip-plan-format.md` (layout and file), `references/travel-alerts-contract.md` (GDACS), and the files the parts need: `../fare-compare/references/operator-routing.md`, `../fare-compare/references/fare-contracts.md`, `../fare-compare/references/fare-format.md`, `../stay-finder/references/stay-contracts.md`, `../restaurant-finder/references/restaurant-contracts.md`, `../activity-finder/references/activity-contracts.md`, `../ev-charging-check/references/charging-contract.md`, plus `../fare-compare/references/price-table.md` (the only price list) and `../fare-compare/references/travel-rules.md`.

## Parts of a plan

| Part | How | Default size |
|---|---|---|
| Fares there and back | `fare-compare` skill steps 2-3: the operators that cover the route (for example Deutsche Bahn, FlixBus and Google Flights), outbound and return | 10 rows per operator per direction |
| Cheapest day (only if the dates are flexible) | `flexible-dates` skill | 7 dates, outbound only |
| Stays | `stay-finder` skill: Hostelz and, for hotels, Tripadvisor | 10 hostels; 10 hotels if asked |
| Restaurants | `restaurant-finder` skill: OpenTable, Tabelog in Japan (with the user's URL), or Tripadvisor | 10 restaurants |
| Things to do | `activity-finder` skill: Eventbrite on the dates; AllTrails if the user hikes; Tripadvisor attractions if asked | 20 events, 5 trails |
| EV charging (only a road trip by electric car) | `ev-charging-check` skill | 20 stations per stop |
| Travel alerts | `gdacs-disaster-alerts-scraper` with the destination country's ISO-3 code, orange and red, `onlyCurrent: true` | 5 alerts per country |

## Steps

1. **Pin down the trip**: origin, destination, dates (out and back), passenger counts, how the user travels (any mode, train only, by car or EV), and which parts they want (default: fares, stays, restaurants, events and alerts; trails and charging when relevant). Ask one short question if the origin, destination or dates are missing.
2. **Plan the runs**: list each Actor run with its input in short (for example "Deutsche Bahn, Berlin Hbf to München Hbf, 14 Mar 06:00, 1 adult, 10 rows") and its cost from the price table, and the total. Leave out parts that do not apply (no FlixBus where it does not run, no OpenTable outside its coverage).
3. **Ask before the first paid run**, showing the list and the total, for example: "This plan makes 10 runs of 7 paid Actors published by this plugin's author on Apify: fares there and back on Deutsche Bahn, FlixBus and Google Flights (about USD 0.43), 10 hostels (0.18), 10 restaurants on Tripadvisor (0.05), 20 Eventbrite events (0.06) and GDACS alerts for Germany (0.06): about USD 0.79 in all, billed to your Apify account. Go ahead, or drop any part?" Wait for a yes; a request for a plan is not a yes. The yes covers the runs listed, up to the total shown. Ask again before any run not on the list, any rerun, or anything that would take the total above what the user approved.
4. **Run** each part as its skill describes (at most 3 runs at a time; wait for a terminal status; fetch the dataset and the key-value record). Fare runs first, so a failed route can be reported early.
5. **Check each part**: rows for a sample route, a default place or another date are not used (say so); empty parts are reported as empty with the reason.
6. **Write the plan** in the layout of `references/trip-plan-format.md`. Write the Markdown file and the fares CSV when the user wants a file or the plan is long; otherwise answer in chat.

## Answer format

The chat version from `references/trip-plan-format.md`, always ending with:
- "Prices and listings fetched between <first> and <last fetched time, with zone>. They are snapshots, not bookings or guarantees; nothing has been booked or paid for. Check prices, availability and travel advice on the official sites before you book."
- "Apify cost: about USD X for N rows in M runs, billed to your Apify account," from the price table.
- The file paths when files were written.

## When things go wrong

- A part fails or returns nothing: keep the rest of the plan, say which part is missing and why, and offer to retry it (a new run needs a yes).
- The route has no operator in this plugin (see the routing file): say so, plan the other parts, and suggest checking the operator's own site.
- Authorization errors, missing tools, sample-route rows, charge limits: as in `../fare-compare/SKILL.md`.
- A plan cannot run unattended: each paid call needs the user's approval. Make long plans in a live chat, in parts the user approves one by one.

## Approval and unattended runs

- Every call to the travel-data server is a paid or account-level call. The package marks the server `untrusted`, so Hermes asks the user to approve each call. That prompt is separate from the yes this skill asks for: get the yes first, then make the call.
- **A call that needs approval cannot run unattended.** In a cron job, `hermes chat -q`, a gateway with no approver, or any other run where nobody can answer, Hermes refuses it. Do not retry it, look for another way to make it, or schedule it. Say that the run needs the user's approval in a live chat, and stop.
- If nobody is there to say yes, do not start a paid run, even when Hermes would let it through (a tool the user answered Always for, or approvals switched off).
