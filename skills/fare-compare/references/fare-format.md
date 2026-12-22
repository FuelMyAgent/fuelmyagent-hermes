# Fare format

How fare results are normalized and shown. Paths in this file are relative to the `fare-compare` skill folder; the other skills read it as `../fare-compare/references/fare-format.md`. The rules on fetched times, bookings and people are in `references/travel-rules.md`.

## Columns

One row per departure (per train or bus or flight option), in this order. Leave out a column that is empty for every row.

| Column | From |
|---|---|
| Mode | Train, Bus or Flight |
| Operator | the source: Deutsche Bahn, SNCF, Trenitalia, Italo, National Rail, SJ, FlixBus, Greyhound, Megabus, Amtrak (timetable), Google Flights (airline in the next column), Momondo deal |
| Service | train numbers (`legs[].line`, `trains[].trainNumber`, `trainNumber`, `trainNumbers`), product or carrier (`products`, `carrier`), airline and flight numbers (`airline`, `flightNumbers`) |
| Depart | local date and time at the origin, with the station or airport when the row has one |
| Arrive | local date and time at the destination; mark a next-day arrival (+1) |
| Duration | `durationMinutes` as h:mm, or the source's duration text |
| Changes | `changes`, `transfers`, `stops`; "direct" for 0 |
| Fare | the price shown for the passengers searched, with currency, and the fare name or class when the row has one (`ticketOffers[].name`, `fares[].className`, `fareOffers[]`, `travelClass`, `fareType`, `cheapestFare.ticketName`) |
| Basis | per adult / total for the party searched / round-trip total / "from" price / basis not stated, as the contract states |
| Seats | seats or availability as the row shows it (`availableSeats`, `availability`, `fares[].availabilityText`, `seatsLeft`, `capacity`, `loadFactor`); otherwise leave empty. A Trenitalia `availableSeats` of 32767 means no seat limit is shown: leave Seats empty |
| Link | the operator link the contract names (`bookingUrl`, `sourceUrl` for National Rail, `searchUrl` for Google Flights, `resultUrl` for Momondo) |
| Fetched | the row's `searchedAt` or `scrapedAt`, as a time with its zone; one line under the table when every row of a source came from one run |

Which price to show:
- Deutsche Bahn: `price` (lowest fare) and, when asked, `ticketOffers[]` by name. Mark `partialFare: true`.
- SNCF: `lowestPrice`, with `fares[]` by class; mark `priceFrom: true` as "from".
- Trenitalia: `price` (starting price; mark `priceIndicative`), with `fareOffers[]` by class when asked.
- Italo: `price` for the row's class and fare type; mark `priceIndicative`. Group Italo rows by `trainNumber` and show the cheapest class first.
- National Rail: `cheapestFare.amountGbp` with its `ticketName`; other `fares[]` when asked.
- SJ: `fromPriceSek` (a one-adult "from" price).
- FlixBus: `priceWithPlatformFee` when present (say "incl. FlixBus fee"), otherwise `price` (say "before FlixBus fee").
- US intercity: `price` for Greyhound and Megabus rows; Amtrak rows show "timetable only, no fare".
- Google Flights: `price`; on round trips say "round-trip total".
- Momondo: `priceValue` per person, labelled "published deal".

## Normalize

- Times: keep each row's local time and offset. Convert `scrapedAt` and `searchedAt` (UTC where the contract says so) to the user's time zone only when it is known; otherwise show UTC. Trenitalia's `searchedAt` and Tripadvisor's `scrapedAt` are not documented in their schemas but came back as UTC (ending in `Z`) in the 2026-12-17 smoke test: treat them as UTC when they end in `Z`, otherwise show them as given.
- Prices: keep the source currency. Never convert silently (see `references/travel-rules.md`).
- Duplicates: within one source, keep one row per `connectionId`, `tripId`, `fareId`, `flightId` or (operator, service, departure time). FlixBus can list the same bus twice for two stations in a city: keep both if the stations differ, and say so. Across sources, never merge rows (a Trenitalia and an Italo train are different trains).
- Filters: apply the user's filters to every source after the run (time window, direct only, maximum price, class), and count what was removed.
- Rows outside the request (another date, the sample route of a missing field) are not shown as results; say so.

## Answer layout for a fare comparison

1. One line: route, date, passengers, which operators were searched, and which modes were not covered.
2. **Cheapest by mode**: a short table (Mode, Operator, Depart–Arrive, Duration, Changes, Fare, Basis, Link), one row per mode with the cheapest priced option, plus the fastest option when it differs.
3. **All options**: the full table, most suitable first (the user's time window, then departure time), first 15 rows in chat; the rest in a CSV when asked.
4. The fetched line and the not-a-booking line from `references/travel-rules.md`.
5. "Apify cost: about USD X for N rows in M runs, billed to your Apify account," worked out from `references/price-table.md`, never from usage figures in a run response.

## CSV

Columns: mode, operator, service, origin, destination, depart_local, arrive_local, duration_minutes, changes, fare, currency, basis, fare_name_or_class, seats, link, fetched_at_utc, source_actor. File name `fares-<origin>-<destination>-<YYYY-MM-DD>.csv` in the working folder. Never include personal details.
