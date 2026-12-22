# Operator routing

Which Actor to run for which country, route and need. Paths in this file are relative to the `fare-compare` skill folder; the other skills read it as `../fare-compare/references/operator-routing.md`. Inputs and outputs are in `references/fare-contracts.md`; prices in `references/price-table.md`.

## Which operators cover which countries

| Country or route | Trains | Buses | Flights |
|---|---|---|---|
| Germany | Deutsche Bahn (`deutsche-bahn-train-tickets-connections-scraper`) | FlixBus | Google Flights, Momondo |
| France | SNCF Connect (`sncf-train-ticket-connection-scraper`): TGV INOUI, OUIGO, Intercités, TER; a Eurostar filter value exists | FlixBus | Google Flights, Momondo |
| Italy | Trenitalia (`trenitalia-train-ticket-connection-scraper`) **and** Italo (`italo-scraper`): two separate operators, run both for a full picture | FlixBus | Google Flights, Momondo |
| Great Britain | National Rail (`national-rail-train-ticket-connection-scraper`): every operator on the National Rail Journey Planner | FlixBus | Google Flights, Momondo |
| Sweden, and SJ routes abroad such as Oslo | SJ (`sj-train-tickets-connections-scraper`), including partner operators SJ sells | FlixBus | Google Flights, Momondo |
| United States | Amtrak **timetable only, no fares** (through `us-intercity-rail-bus-scraper`) | Greyhound and Megabus fares (`us-intercity-rail-bus-scraper`); FlixBus with `fromCountry`/`toCountry` `US` | Google Flights, Momondo |
| Other countries | not covered | FlixBus where its network serves both cities | Google Flights, Momondo |

Notes:
- **FlixBus** (`flixbus-route-price-scraper`) searches any pair of cities in the FlixBus network; the Actor gives no country list (its examples are European cities and Portland, US). A city FlixBus does not know ends the run as rejected with no trip charged, so a test costs only the USD 0.0005 start fee.
- **Google Flights** (`google-flights-scraper-api`) is a live search for a chosen date between any two IATA airport or metro codes, one-way, round trip or multi-city.
- **Momondo** (`momondo-flight-prices-scraper`) is not a live search: it lists the deals Momondo already publishes on each route page (usually 15 to 40), with their own dates. Use it for "cheapest time to fly" and date windows, and as a second view next to Google Flights; never as the answer for one exact date.
- **Airport codes**: Google Flights needs three-letter IATA codes. Use the code the user gives, or one you are certain of; otherwise look it up with `ourairports-global-airport-database-scraper` (paid, about USD 0.02) or ask the user.

## Cross-border trains

The contracts document cross-border coverage only for SJ (routes such as Stockholm to Oslo). SNCF has a `eurostar` train-type filter value, but its cross-border coverage is not documented, so treat Eurostar routes like any other cross-border train. For any other cross-border train (for example Munich to Vienna, Paris to Milan), say that rail coverage for that route is not documented. If the user still wants to try, offer one small test run on the departure country's operator (3 rows, with its cost) and report the result as found or not found. Compare the buses and flights in any case.

## Not covered

No dedicated source for trains in Spain, Portugal, the Netherlands, Belgium, Switzerland, Austria, Poland, Czechia, Norway (except SJ routes), Denmark, Japan, India or elsewhere; no Amtrak fares; no ferries, car rental, taxis or ride hailing; no hotel room prices for dates; no low-cost airline sites searched directly. Say so instead of guessing, and offer what is covered (FlixBus, flights).

## Choosing the operators for a fare comparison

1. Find the countries of the origin and destination.
2. Trains: the national operator from the table for a domestic route (both Trenitalia and Italo in Italy). For a cross-border route, follow "Cross-border trains" above.
3. Buses: FlixBus for every route where both cities could be in its network; the US intercity Actor for a US route (with `providers: ["greyhound", "megabus"]` when only fares matter).
4. Flights: Google Flights when both places have an airport and the trip is long enough that a flight is a real option (the user decides; this plugin's rule of thumb is to offer it for trips over about 300 km, or whenever the user asks). Add Momondo only for date windows or when the user asks for a second view.
5. Tell the user which operators you will search and which modes are not covered for the route, before the cost question.
