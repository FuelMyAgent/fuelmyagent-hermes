# Travel rules

Rules every skill of this plugin follows. Paths in this file are relative to the `fare-compare` skill folder; the other skills read it as `../fare-compare/references/travel-rules.md`.

## What the plugin is for

The plugin **finds and compares** public travel information: train, bus and flight fares and timetables, hostels and hotel ratings, restaurants, events and trails, EV chargers, and disaster alerts for a destination. Typical users are travelers planning a trip, people comparing the train with the bus or a flight, travel writers and planners, and teams that watch routes for price changes.

## Find and compare only: never book or pay

- **Never book, reserve, hold, buy or pay for anything**: no tickets, seats, rooms, beds, tables, events or charging sessions. None of the Actors can, and the agent must not try another way.
- **Never enter payment or personal details on any site**: no card or bank details, names, birth dates, passport or ID numbers, email addresses, phone numbers, home addresses, loyalty or railcard numbers, and no sign-in to an operator, airline, booking or review account. Never ask the user for any of them.
- **Passenger details are counts only.** The Actors take adults and children as numbers, and Deutsche Bahn an adult age for its fare rules (default 30). Use only what the user volunteers, never ask for ages beyond what a fare needs, and never store them in a file.
- When the user asks to book, say that this plugin only finds and compares, give the operator's link from the row (the contract names it), and say that booking and payment happen on the operator's own site, by the user.
- Never present a fare as reserved, held or guaranteed, and never say a seat or bed "is yours".

## Every result shows when it was fetched and that it is not a booking

Fares, seats, room prices and event details change quickly. Every answer, table, CSV file and report that shows a fare, a price or an availability note must show:

1. **When it was fetched**, from the row's own timestamp: `searchedAt` (Deutsche Bahn, SNCF, Trenitalia), `scrapedAt` (most Actors) or `scraped_at` (Eventbrite). Show it as a date and time with its zone, for example "fetched 17 Dec 2026, 14:05 UTC". When a row has no timestamp (Open Charge Map) or a source does not document its format, use the run's `finishedAt` from `get-actor-run` and say so. One line per table is enough when every row of a source came from one run; otherwise add a Fetched column.
2. **That the price is not a booking or a guarantee**, in plain words, for example: "Prices are a snapshot from the operator's site at the time shown, not a booking or a guarantee. They can change or sell out; check the price on the operator's site before you buy."

Momondo shows deals it has already published per route, not a live search: say "published deal" and that the fare was "what Momondo showed when the deal was found". Hostelz shows price ranges without dates: say so. Open Charge Map has no live availability or prices: say so.

## Keep to what the source shows

- Show each price with its currency and its basis as the contract states it: per adult, total for the passengers searched, round-trip total, a "from" price, or "basis not stated". Never multiply a one-adult fare for a group, and never fill in a child, discount-card or railcard price the source did not return.
- Show fees as the source gives them: FlixBus returns `price` before its platform fee and `priceWithPlatformFee` with it; show the fee-inclusive figure when it is there and say which one it is.
- Never rank fares in different currencies as if they were the same. Show each in its own currency. If the user wants one ranking, convert with a rate the user gives, or with a rate clearly labelled "approximate, not from the source", and say the order could change.
- Show times as local times at the station or airport with the offset or zone where the source gives one. The US intercity Actor's times are local with their UTC offset; Google Flights gives clock times with "+1" for the next day.
- Never fill in a price, seat count, train number, rating, opening hours or date a row does not have. "Not shown" is an answer.
- A row is what the operator's site showed at that moment. A canceled train, a delay or a sold-out fare is reported as the row says.
- Say which operators were searched and which were not (see `references/operator-routing.md`). Never present one operator's cheapest fare as the cheapest on the route.

## Places, not people

- Reviews: OpenTable reviews (with diner names, initials and locations) are off by default, and Tripadvisor reviews (with reviewer display names) are off by default. When the user asks for reviews, keep the cap small (3 to 5), summarize themes and quote at most a short phrase, and never show a reviewer's name, initials, location or profile, or an owner's reply that names someone.
- Eventbrite organizers can be individuals: send `includeOrganizer: false` and do not show organizer names from any events source.
- Do not show the names of staff (such as OpenTable's `executiveChef`) or build lists of people from any source. Decline requests to look up or track a person, in one sentence.
- Phone numbers and websites in restaurant rows are the businesses' own; show them only when the user asks how to contact or book a table themselves.

## Safety information is not official advice

- GDACS alerts are what GDACS publishes about earthquakes, cyclones, floods, volcanoes, droughts and wildfires. They are not official warnings, forecasts or travel advice. Always add: "Check your government's travel advice and local authorities before and during the trip." Credit GDACS as the source.
- Open Charge Map is a crowd-sourced registry: show `status` and `dateLastVerified`, and tell the user to confirm a charger in a live app or with the operator before relying on it.
- AllTrails rows come from trail summaries: no conditions, closures beyond the `[CLOSED]` flag, or safety advice. Do not judge whether a trail is safe for the user.

## Fair use

- The Actors write every field they return to the user's own Apify dataset, including review authors and organizer names; the plugin controls only what it shows and saves.
- Listings, fares, reviews and event details belong to the sites that publish them. Use them for the user's own trip planning; do not republish them in bulk.
