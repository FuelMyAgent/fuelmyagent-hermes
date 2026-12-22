# Price table

This is the only price list for the plugin. Every skill works out costs from this file. Paths in this file are relative to the `fare-compare` skill folder; the other skills read it as `../fare-compare/references/price-table.md`. The prices are Apify Store pay-per-event prices on the FREE tier, read from each Actor's live listing on 2026-12-17. All Actors belong to Apify user `muhammadafzal`.

Paid Apify plans pay the same or less per row. On the top tiers (GOLD and above) that is about 20 to 30 percent less for most Actors, 25 percent less for SNCF, half for Deutsche Bahn, 60 percent less for Trenitalia and SJ, two thirds less for the US intercity Actor, and 80 percent less for National Rail. OpenTable reviews are two thirds less on the top tiers. Start fees are the same on every tier for Deutsche Bahn, SNCF, Trenitalia, National Rail, SJ, FlixBus, US intercity, OpenTable and AllTrails; for the others they are about 20 percent lower on the top tiers.

A row is charged when it is written to the dataset. Every run also charges a start event for each started GB of the Actor's memory. Every Actor here runs at one start event at its default memory, and the start fee column is the total per run at that memory. Open Charge Map has no start event at all. Rows are charged only when written, so a search that finds nothing usually charges only the start fee.

Always estimate as **runs × start fee + rows × price per row**. A run response can include usage or cost fields (for example `usageTotalUsd`). Those are Apify's internal platform usage, not what the run is billed at, so never report them as the cost.

## Trains

| Actor (tool slug) | Source | Charged per | Price per row | Start fee per run | Result cap field (default, maximum) | Example |
|---|---|---|---|---|---|---|
| `deutsche-bahn-train-tickets-connections-scraper` | Deutsche Bahn (Germany) | connection | USD 0.004 | USD 0.005 | `maxResults` (5, max 20) | 10 connections: about USD 0.05 |
| `sncf-train-ticket-connection-scraper` | SNCF Connect (France) | connection | **USD 0.012** | **USD 0.09** | `maxResults` (5, max 50) | 5 connections: about USD 0.15 |
| `trenitalia-train-ticket-connection-scraper` | Trenitalia (Italy) | connection | USD 0.005 | USD 0.005 | `maxResults` (20, max 100) | 10 connections: about USD 0.06 |
| `italo-scraper` | Italo (Italy) | fare row (one train in one class) | USD 0.004001 | **USD 0.049215** | `maxResults` (5, max 20) | 10 fare rows: about USD 0.09 |
| `national-rail-train-ticket-connection-scraper` | National Rail (Great Britain) | connection | USD 0.005 | USD 0.005 | `maxResults` (10, max 20, outbound and return together) | 10 connections: about USD 0.06 |
| `sj-train-tickets-connections-scraper` | SJ (Sweden, some cross-border routes) | connection | USD 0.005 | USD 0.005 | `maxResults` (5, max 20) | 10 connections: about USD 0.06 |

## Buses

| Actor (tool slug) | Source | Charged per | Price per row | Start fee per run | Result cap field (default, maximum) | Example |
|---|---|---|---|---|---|---|
| `flixbus-route-price-scraper` | FlixBus network | trip | USD 0.0065 | USD 0.0005 | `maxResults` (50, max 500, across all dates of the run) | 10 trips: about USD 0.07; 7 days × 10 trips: about USD 0.46 |
| `us-intercity-rail-bus-scraper` | Greyhound and Megabus fares, Amtrak timetable (US) | trip, including Amtrak timetable rows without a fare | USD 0.003 | **USD 0.10** | `maxResults` (50, max 500, shared across routes and providers) | 20 trips: about USD 0.16 |

## Flights and airports

| Actor (tool slug) | Source | Charged per | Price per row | Start fee per run | Result cap field (default, maximum) | Example |
|---|---|---|---|---|---|---|
| `google-flights-scraper-api` | Google Flights search | fare | USD 0.010001 | USD 0.006251 | `maxResults` (20, max 100) | 10 fares: about USD 0.11 |
| `momondo-flight-prices-scraper` | Momondo published route deals | deal | USD 0.010001 | USD 0.007977 | `maxResults` (20, max 200, across all routes) | 10 deals: about USD 0.11 |
| `ourairports-global-airport-database-scraper` | OurAirports airport database | record | USD 0.002001 | USD 0.006251 | `maxResults` (100, max 10,000) | 5 airports: about USD 0.02 |

## Stays, restaurants and things to do

| Actor (tool slug) | Source | Charged per | Price per row | Start fee per run | Result cap field (default, maximum) | Example |
|---|---|---|---|---|---|---|
| `hostelz-hostel-listings-scraper` | Hostelz hostel listings | hostel | **USD 0.017538** | USD 0.006251 | `maxResults` (1, max 500) | 10 hostels: about USD 0.18 |
| `tripadvisor-review-hospitality-leads` | Tripadvisor hotels, restaurants and attractions (ratings; up to 10 newest reviews inside each row at no extra charge) | listing (the event is named "Hospitality lead returned") | USD 0.004001 | USD 0.014518 | `maxResults` (20, max 100) | 10 listings: about USD 0.05 |
| `opentable-scraper` | OpenTable restaurants | restaurant; each review USD 0.003 more | USD 0.01 | USD 0.00005 | `maxResults` (20); `maxReviewsPerRestaurant` (20, only with reviews on) | 10 restaurants: about USD 0.10 |
| `tabelog-japan-restaurant-scraper` | Tabelog (Japan) | restaurant | USD 0.010001 | USD 0.006251 | `maxResults` (25, max 1,000) | 10 restaurants: about USD 0.11 |
| `eventbrite-event-scraper` | Eventbrite events | event | USD 0.002783 | USD 0.006251 | `maxResults` (25, max 200) | 20 events: about USD 0.06 |
| `google-events` | Google Search event cards | event | USD 0.005001 | USD 0.006251 | `maxResults` (25, max 100) | 10 events: about USD 0.06 |
| `alltrails-scraper` | AllTrails trails | trail | **USD 0.015** | USD 0.005 | `maxItems` (10, max 1,000; 0 means every trail found) | 5 trails: about USD 0.08 |

## Road trips and travel alerts

| Actor (tool slug) | Source | Charged per | Price per row | Start fee per run | Result cap field (default, maximum) | Example |
|---|---|---|---|---|---|---|
| `openchargemap-ev-station-scraper` | Open Charge Map registry of EV chargers | station | USD 0.001 | none | `maxResults` (100, max 10,000) | 20 stations: about USD 0.02 |
| `gdacs-disaster-alerts-scraper` | GDACS disaster alerts | alert | USD 0.010001 | USD 0.006251 | `maxResults` (50, max 5,000) | up to 10 alerts: at most about USD 0.11 |

## Typical jobs

- One operator for one route and date: about USD 0.05 to 0.11 for most operators at 10 rows; SNCF about USD 0.15 for 5 connections; US buses about USD 0.16 for 20 trips.
- A route compared across rail, bus and flights (for example Deutsche Bahn, FlixBus and Google Flights at 10 rows each): about USD 0.22. Add the return journey for the same again.
- A cheapest-day check over 7 dates at 5 rows a date: Deutsche Bahn about USD 0.18, National Rail, Trenitalia or SJ about USD 0.21, Google Flights about USD 0.39, SNCF about USD 1.05; Italo at 10 rows a date (each row is one train in one class) about USD 0.62. FlixBus covers 7 dates in one run (70 trips, about USD 0.46), the US intercity Actor in one run for Greyhound and Megabus (70 trips, about USD 0.31), and Momondo lists its published deals for a whole date window in one run (20 deals, about USD 0.21).
- Stays: 10 hostels about USD 0.18; 10 Tripadvisor hotel ratings about USD 0.05.
- Restaurants: 10 OpenTable or Tabelog restaurants about USD 0.10 to 0.11; 10 OpenTable restaurants with 3 reviews each about USD 0.19.
- Things to do: 20 Eventbrite events about USD 0.06; 10 Google event cards about USD 0.06; 5 AllTrails trails about USD 0.08.
- An EV charging check of 3 stops at 20 stations each: about USD 0.06.
- Travel alerts for one country (up to 5 alerts): at most about USD 0.06.
- A trip plan (fares there and back on three modes, 10 hostels, 10 restaurants, 20 events, 5 trails and the alerts): about USD 0.90.

## Defaults that cost money or hide results

Almost every Actor here runs a sample search when its place or date field is missing, and that search is billed. Always send the origin and destination (or place), the date, the time where the Actor takes one, and the cap:

- **Sample routes billed when the field is missing**: Deutsche Bahn Berlin Hbf → München Hbf; SNCF Paris Gare de Lyon → Lyon Part-Dieu; Trenitalia Roma Termini → Firenze S. M. Novella; Italo Milano Centrale → Roma Termini; National Rail London Euston → Manchester Piccadilly; SJ Stockholm Central → Göteborg Central; FlixBus Berlin → Munich; US intercity New York, NY → Boston, MA (with all three providers); Google Flights JFK → LAX; Momondo JFK → LHR (when origin, destination and `startUrls` are all empty).
- **Sample places billed when the field is missing**: Tabelog a Shibuya ramen search (25 restaurants, about USD 0.26); Tripadvisor hotels, restaurants and attractions in New York (20 listings; also any search query without "in <place>"); Eventbrite events in `new-york` (25); Google Events "concerts" in "New York, NY" (25); GDACS alerts worldwide (`countries` empty, 50 alerts, about USD 0.51); OurAirports 100 airports worldwide.
- **Dates billed when the field is missing**: every rail Actor and FlixBus search **tomorrow**; Google Flights searches **today + 14 days** and, unless `tripType` is `oneWay`, a **round trip** returning 7 days later; the US intercity Actor searches **run day + 7** (`dateOffsetDays`).
- **Times that cut the day short**: Deutsche Bahn, SNCF, Trenitalia and SJ start at 08:00 and National Rail at 09:00 unless a time is sent; Italo starts at 00:00.
- **Caps that bill more than expected**: FlixBus, US intercity and Momondo default to 50, 50 and 20 rows; Trenitalia to 20; OpenTable to 20 restaurants and, with reviews on, 20 reviews per restaurant (up to about USD 1.40); Tabelog to 25; Eventbrite and Google Events to 25; GDACS to 50; Open Charge Map and OurAirports to 100. AllTrails `maxItems: 0` means every trail found (up to about 100 per source, about USD 1.50), not none.
- **Low caps that return too little**: Hostelz returns 1 hostel unless `maxResults` is sent; SNCF reads about 6 connections per page unless `maxLoadMoreClicks` is raised; Italo returns one row per train and class, so 5 rows may cover only one or two trains.
- **Run limits set by the Actor**: SNCF's default run options cap a run at USD 0.25 (enough for the start fee and about 13 connections) and set `maxItems` 5 (whether that also caps rows at 5 is not documented, so a 10-row request may return only 5); National Rail's cap of USD 0.105 fits its 20-row maximum; US intercity's cap of USD 0.255 fits about 50 trips. A run that reaches the cap stops early and says so.
- **Rows billed without a price**: US intercity Amtrak rows (timetable only) are billed like fare rows; leave `amtrak` out of `providers` when only fares matter. Deutsche Bahn bills a connection whose fare lookup failed; SNCF bills schedule-only rows the same as priced rows.
- **Extra searches that run alongside URLs**: Eventbrite may read a sample URL unless `startUrls: []` is sent with keyword searches.
- **Reviews on by default**: Tripadvisor returns 3 reviews per listing with reviewer names unless `includeReviews: false` or `maxReviewsPerListing: 0` is sent (no extra charge, but names this plugin does not show).
- **Filters that hide results**: `directOnly` on every rail Actor; Italo `travelClass` and National Rail `fareClass`; SNCF and Trenitalia `trainType`; SJ `requirePrice`; National Rail `includeOvertaken: false`; Google Flights `nonStop`; Momondo `tripType`, `dealCategory`, `nonstopOnly`, the date window and `maxPrice` (all applied after reading); AllTrails `difficulty`, `minLengthKm` and `maxLengthKm` drop trails without that value; GDACS `onlyCurrent: true` and `daysBack` 7.
