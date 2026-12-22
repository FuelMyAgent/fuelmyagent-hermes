---
name: travel-cost-estimate
description: Estimate what a fare comparison, cheapest-day scan, stay, restaurant or events search, EV charging check, travel alert check or full trip plan will cost on Apify with the Travel Fare Finder plugin, before running anything. Use when the user asks "how much will it cost", "is it free", "how is this billed", "price per fare", "cost of a trip plan", "cheapest way to scan a week of dates", "what does SNCF cost", or wants to compare the prices of Deutsche Bahn, SNCF, Trenitalia, Italo, National Rail, SJ, FlixBus, US intercity, Google Flights, Momondo, OurAirports, Hostelz, Tripadvisor, OpenTable, Tabelog, Eventbrite, Google Events, AllTrails, Open Charge Map or GDACS sources, or asks about Apify credits, plans or charges for this plugin. This is about the Apify cost of the plugin's searches, not the price of a trip.
---

# Travel cost estimate

Prices are in `../fare-compare/references/price-table.md` (FREE-tier Apify Store prices, read on 2026-12-17). Use that file as the only source; do not quote other numbers. Do not run any Actor from this skill.

This skill estimates the **Apify cost of the plugin's searches**. It does not estimate the cost of a trip; for fares, use the `fare-compare` skill (which asks for a yes before it runs anything).

## How billing works (two or three sentences when asked)

The plugin is free. Each source is a pay-per-event Actor that this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`) publishes on Apify Store, billed to the user's own Apify account: one event per row written to the dataset (a connection, a trip, a flight, a hostel, a restaurant, an event, a trail, a charging station, an alert), plus a small start fee per run (none for Open Charge Map). Rows are charged only when written, so a search that finds nothing usually charges only the start fee. Free Apify accounts include monthly usage credit; paid Apify plans pay the same or less per row (see the price table). Every operator and site can also be searched by hand on its own pages, without Apify.

## Estimate

1. Decide the Actors: route fares with `../fare-compare/references/operator-routing.md`; stays, restaurants, things to do, charging and alerts with their skills' source tables.
2. Count rows per Actor: the cap you will send (10 rows per rail operator, 5 on SNCF, 10 FlixBus trips, 20 US intercity trips, 10 Google Flights fares, 10 Momondo deals (20 for a date window), 10 hostels, hotels, restaurants or attractions, 20 events, 5 trails, 20 charging stations per stop, 5 GDACS alerts per country). Italo rows are train × class, so 10 rows cover only a few trains.
3. Count runs: one per operator per direction and date for most fare Actors. Trenitalia and National Rail take the return date in the same run, and Google Flights a round trip; FlixBus covers up to 14 dates in one run, the US intercity Actor Greyhound and Megabus in one run, and Momondo a whole date window. A cheapest-day scan on any other operator is one run per date. Charging is one run per stop; alerts one run per trip.
4. Cost per Actor = runs × start fee + rows × price per row.
5. Present a small table (Actor, rows, runs, per row, start fee, subtotal) and the total as "about USD X". Say that the real charge is lower when the site has fewer results than the cap.
6. When the user asks for the cheapest option:
   - Open Charge Map at USD 0.001 a station with no start fee is the cheapest; OurAirports at USD 0.002, Eventbrite at about USD 0.003 and US intercity at USD 0.003 a row are next, though US intercity has a USD 0.10 start fee per run.
   - The rail Actors cost USD 0.004 to 0.005 a row (SNCF USD 0.012 with a USD 0.09 start fee, so keep SNCF at 5 rows), FlixBus USD 0.0065, Google Flights, Momondo, Tabelog, GDACS and OpenTable about USD 0.01, AllTrails USD 0.015 and Hostelz about USD 0.018.
   - For a cheapest-day check, FlixBus (14 dates in one run), the US intercity Actor and Momondo's deal window are the cheapest; per-date scans on SNCF cost the most (about USD 1.05 for 7 dates).
   - Send the smallest cap that answers the question; turn on OpenTable reviews (USD 0.003 each) only when asked.
   Examples from the price table: one operator for one route and date about USD 0.05 to 0.11; a route on three modes about USD 0.22; a 7-date scan USD 0.18 to 0.62 on most operators; 10 hostels about USD 0.18; 20 events about USD 0.06; a three-stop charging check about USD 0.06; a full trip plan about USD 0.90.
7. Add the rough time when asked: run times are documented for only some Actors. AllTrails takes about a minute for 10 trails, Open Charge Map under 30 seconds for 25 stations, GDACS a few seconds. Per-date scans take longer because each date is a run (at most 3 at a time).

If the user then says to go ahead, hand over to `fare-compare`, `flexible-dates`, `stay-finder`, `restaurant-finder`, `activity-finder`, `ev-charging-check` or `trip-planner`, which ask for the yes before the first paid run.
