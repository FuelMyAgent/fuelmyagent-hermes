# Fare contracts: trains, buses, flights and airports

Exact inputs and outputs of the fare Actors, read from their live Apify schemas and READMEs on 2026-12-17. Paths in this file are relative to the `fare-compare` skill folder; the other skills read it as `../fare-compare/references/fare-contracts.md`. Prices are only in `references/price-table.md`.

Send only the fields listed here. Every Actor below is read-only: it never books, reserves, signs in or pays, and asks for no personal details beyond passenger counts. Dates are `YYYY-MM-DD` and times `HH:MM` (24-hour) in the station's local time unless a contract says otherwise. SNCF, Italo and National Rail document that they reject past dates; the other rail Actors do not say.

Where this file suggests a value that is not in the Actor's documentation (a default cap, a start time), it says "this plugin's default".

## Deutsche Bahn: `deutsche-bahn-train-tickets-connections-scraper`

Germany, Deutsche Bahn (int.bahn.de). One route, one date and time, one direction per run; up to 20 connections. Cross-border coverage is not documented.

Input:
```json
{"origin": "Berlin Hbf", "destination": "München Hbf", "travelDate": "2026-12-20", "travelTime": "06:00", "searchBy": "departure", "adults": 1, "travelClass": "second", "bahnCard": "none", "directOnly": false, "includeTicketOffers": true, "language": "en", "maxResults": 10}
```
- `origin`, `destination` (station name text, for example `Berlin Hbf`, `München Hbf`, `Frankfurt(Main)Hbf`, `Köln Hbf`; no codes or URLs). Always send both: the default route is billed.
- `travelDate` (Europe/Berlin; empty means tomorrow), `travelTime` (default 08:00; this plugin's default is 06:00 when the user gives no time), `searchBy` `departure` (depart at or after) or `arrival` (arrive by).
- `adults` 1-5; `adultAge` 18-99 (default 30, applied to every adult; send only if the user volunteers an age that matters for the fare). **No children field**: say child fares were not searched.
- `travelClass` `second` or `first`; `bahnCard` `none`, `bahncard25`, `bahncard50` or `bahncard100` (the card type the user says they hold, applied to every adult; never ask for a card number).
- `directOnly`, `includeLocalTransport` (default true), `bike` (default false), `includeTicketOffers` (default true; keep it on for fare names), `language` `en` or `de`, `maxResults` 1-20 (this plugin's default 10).

Output row: `origin`, `destination`, `departureTime` and `arrivalTime` (expected, with delay, ISO 8601 with the German offset), `plannedDepartureTime`, `plannedArrivalTime`, `durationMinutes`, `changes`, `direct`, `cancelled`, `price` (lowest fare, or null when none is published), `currency` (EUR), `partialFare` (true when the price covers only part of the journey), `products` (ICE, RE ...), `operators`, `ticketOffers[]` (`name` such as "Super Sparpreis", `price`, `currency`, `firstClass`, `partialFare`, `conditions`, a list of text lines), `legs[]` (with `line`, the train number such as "ICE 1005", platforms, delays, `loadFactor`), `remarks`, `adults`, `travelClass`, `bahnCard`, **`searchedAt`** (UTC, the fetched time), `sourceUrl` (the generic Deutsche Bahn booking start page, not a link to this train).

Price basis: the schema says `adults` is "Adult passengers the price is for"; whether `price` is per adult or the total is not stated, so label it "for N adults (basis not stated)" when N > 1. Flag `partialFare: true` rows; a null `price` is "no fare shown". A connection whose fare lookup failed is still saved and billed (warning in `OUTPUT`). Key-value record: `OUTPUT` (outcome such as `BLOCKED`, counts, resolved route, warnings).

## SNCF Connect: `sncf-train-ticket-connection-scraper`

France, SNCF Connect. One direction, one date per run; about 6 connections per page.

Input:
```json
{"from": "Paris Gare de Lyon", "to": "Lyon Part-Dieu", "departureDate": "2026-12-20", "departureTime": "06:00", "directOnly": false, "trainType": "all", "priceMode": "prices", "maxResults": 5, "maxLoadMoreClicks": 0}
```
- `from`, `to` (the SNCF Connect station or city label, for example `Paris Gare de Lyon`; not a street address). Always send both.
- `departureDate` (Europe/Paris; empty means tomorrow), `departureTime` (default 08:00; only the hour is used; this plugin's default is 06:00 when the user gives no time).
- `directOnly`; `trainType` `all`, `tgv-inoui`, `ouigo`, `intercites`, `ter` or `eurostar` (applied after reading, so it can shrink results); `priceMode` `prices` (default) or `schedules` (no prices, same charge per row).
- `maxResults` 1-50 (this plugin's default 5); `maxLoadMoreClicks` 0-8 (each loads about 6 more connections; this plugin's default 0, or 1 for 10 rows).
- **No passenger, class or discount-card input**: prices are for one adult without a discount card, as SNCF Connect displays them.

Output row: `origin`, `destination` (as SNCF Connect displays them; a nearby station such as Marne-la-Vallée - Chessy can appear), `departureTime`, `arrivalTime` (ISO with the Europe/Paris offset), `durationMinutes` and `changes` (can be null), `direct`, `carrier` (for example "TGV INOUI"), `trainType`, `services` (in French), `lowestPrice` (EUR, null in schedules mode), `currency`, `fares[]` (`className` such as "second" or "first", `price`, `currency`, `priceFrom` for "from" prices, `availabilityText` such as "1 place à ce prix"), **`searchedAt`** (UTC), `sourceUrl` (a generic SNCF Connect results page). No train numbers, fare names or refund conditions. Key-value record `OUTPUT`: `outcome` (`DATA`, `EMPTY`, `BLOCKED`, `REJECTED`, `FAILED`), `recordsDelivered`, `chargedResultEvents`, `warnings`.

Limits: the Actor's default run options cap a run at USD 0.25 (the start fee plus about 13 connections) and set `maxItems` 5; whether `maxItems` also caps rows at 5 is not documented, so a 10-row request may return only 5. A run asking for more may stop early with a charge-limit warning. Ask for 10 or fewer. A refused run ends `FAILED` with no connection charged. Apify refuses to start this Actor when the caller's own run charge limit (`maxTotalChargeUsd`) is below USD 0.25, so never set a lower one.

## Trenitalia: `trenitalia-train-ticket-connection-scraper`

Italy, Trenitalia (Frecciarossa, Intercity, Regionale, Regionale Veloce). No Italo trains. One route per run, with an optional return date.

Input:
```json
{"from": "Roma Termini", "to": "Firenze S. M. Novella", "departureDate": "2026-12-20", "departureTime": "06:00", "adults": 1, "children": 0, "trainType": "all", "directOnly": false, "sortBy": "DEPARTURE_DATE", "includeOffers": true, "maxResults": 10, "maxPages": 2}
```
- `from`, `to` (station name as trenitalia.com shows it, for example `Roma Termini`, `Milano Centrale`, `Firenze S. M. Novella`). Always send both.
- `departureDate` (Europe/Rome; empty means tomorrow), `departureTime` (earliest departure, default 08:00; this plugin's default is 06:00 when the user gives no time); optional `returnDate` and `returnTime` (rows then carry `searchDirection` `outbound` or `return`; whether the return rows count inside `maxResults` is not documented).
- `adults` 1-10, `children` 0-10 (counts; no ages, no discount cards).
- `trainType` `all`, `frecce`, `intercity` or `regional`; `directOnly`; `sortBy` `DEPARTURE_DATE`, `ARRIVAL_DATE` or `FASTEST`; `includeOffers` (default true; keep it on for class prices and seats left).
- `maxResults` 1-100 (**default 20**; this plugin's default 10); `maxPages` 1-10 (default 5; about 10 connections per page; this plugin's default 2 for 10 rows).

Output row: `searchDirection`, `origin`, `destination`, `departureTime`, `arrivalTime` (ISO with the Italian offset), `duration`, `durationMinutes`, `changes`, `direct`, `status` (sale status, for example `SALEABLE`), `price` ("starting price for the connection and passengers"; can be null), `currency` (EUR), `priceIndicative`, `trains[]` (`trainCategory` such as "Frecciarossa", `trainAcronym`, `trainNumber`, stations and times), `fareOffers[]` (`service`, the class: for example `STANDARD` on Frecce, `2ª CLASSE` on regional trains; `offer`, the fare: for example `BASE` or `ORDINARIA`; `price`, `currency`, `availableSeats`, `status`, `refundable` and `changeable`, which can be null; an `availableSeats` of 32767 means Trenitalia shows no seat limit, as on unreserved regional trains, so never show it as seats left), `adults`, `children`, **`searchedAt`** (UTC ISO 8601 ending in `Z` in the 2026-12-17 smoke test; the schema does not document it), `sourceUrl` (an API endpoint: **not a link to show the user**). No booking link: tell the user to book on Trenitalia's own site. Key-value record `OUTPUT` (outcome `DATA`, `EMPTY`, `PARTIAL`, `BLOCKED`, `REJECTED` or `FAILED`).

## Italo: `italo-scraper`

Italy, Italo (NTV) high-speed trains only. One direction, one date per run. **Each row is one train in one class**, so 5 rows may cover only one or two trains.

Input:
```json
{"from": "Milano Centrale", "to": "Roma Termini", "departureDate": "2026-12-20", "departureTime": "06:00", "adults": 1, "children": 0, "travelClass": "all", "directOnly": false, "maxResults": 10}
```
- `from`, `to` (Italo city or station name, for example `Milano Centrale`, `Roma Termini` or `Rome`). Always send both.
- `departureDate` (Europe/Rome; empty means tomorrow), `departureTime` (departures at or after; default 00:00; this plugin's default is 06:00 when the user gives no time; applied only when Italo's response exposes a time).
- `adults` 1-9, `children` 0-9 (counts; no ages or names).
- `travelClass` `all`, `smart`, `prima` or `club` (Prima Business, Club Executive); filtering to one class shows more departures within the 20-row maximum. `directOnly`. `maxResults` 1-20 (this plugin's default 10).

Output row: `origin`, `destination`, `departureDate`, `departureTime`, `arrivalTime` (local clock times), `departureDateTime`, `arrivalDateTime` (ISO with the Europe/Rome offset), `durationMinutes`, `changes`, `direct`, `stops`, `trainNumber`, `service`, `travelClass` (Smart, Prima Business, Club Executive, sometimes Salotto), `fareType` (fare family such as Low Cost, Economy or Flex, when shown), `price` (EUR "for the passenger configuration"; the README's runs with 1 adult are per person), `currency`, `priceIndicative` ("from" prices), `availability` (for example "88 seats"; not a guarantee), `bookingUrl` (the anonymous Italo search page where the user continues by hand), **`scrapedAt`** (UTC). Key-value records `OUTPUT` and `SUMMARY` (`outcome` `DATA`, `EMPTY`, `BLOCKED`, `FAILED`, `REJECTED`, `PARTIAL`; `recordsDelivered`; `stopReason`; `warnings`).

## National Rail: `national-rail-train-ticket-connection-scraper`

Great Britain, the National Rail Journey Planner (every train operator on it). Outbound and an optional return in one run; up to 20 rows in total.

Input:
```json
{"from": "London Euston", "to": "Manchester Piccadilly", "departureDate": "2026-12-20", "departureTime": "06:00", "searchBy": "departure", "adults": 1, "children": 0, "fareClass": "any", "directOnly": false, "includeOvertaken": true, "maxResults": 10}
```
- `from`, `to` (a GB station name or three-letter CRS code, for example `London Euston` or `EUS`, `Manchester Piccadilly` or `MAN`; the Actor takes an exact match first, then the first station whose name starts with or contains the text). Always send both.
- `departureDate` (Europe/London; empty means tomorrow; words such as "tomorrow" are rejected), `departureTime` (default 09:00; this plugin's default is 06:00 when the user gives no time), `searchBy` `departure` or `arrival` (also applies to the return); optional `returnDate`, `returnTime` (defaults to the departure time).
- `adults` (aged 16 or older) 0-9, `children` (aged 5-15) 0-9; at least one passenger. Children under 5 are not represented in fares. **No Railcard discounts.**
- `fareClass` `any`, `standard` or `first`; `directOnly`; `includeOvertaken` (default true); `maxResults` 1-20 (default 10; outbound and return share it).

Output row: `direction` (`outbound` or `return`), `origin` and `destination` (`name`, `crsCode`), `departureScheduled`, `arrivalScheduled` (ISO with the UK offset; written with `Z` in winter, when UK time is UTC), `departureRealtime`, `arrivalRealtime`, `delayMinutes`, `status` (only when National Rail supplies live data), `durationMinutes`, `changes`, `direct`, `isOvertaken`, `operators[]` (`code`, `name`), `cheapestFare` and `fares[]` (`ticketName` such as "Off-Peak Single", `fareClass`, `amountGbp`, `undiscountedAdultGbp`, `restrictionCode`, `description`), `legs[]`, `serviceBulletins` (up to 10 disruption notices), `sourceUrl` (a reproducible National Rail planner search: the link to give the user), **`scrapedAt`** (UTC). Whether `amountGbp` is per person or the total for the party is not documented; with one adult it is that adult's fare. Key-value record `OUTPUT` (`outcome`, `recordsDelivered`, `chargedResultEvents`, `stopReason`, `warnings`).

## SJ: `sj-train-tickets-connections-scraper`

Sweden: any station in SJ's journey planner, including partner operators SJ sells and cross-border routes such as Oslo S. One route, one date per run; up to 20 connections; **one adult only**, prices in SEK.

Input:
```json
{"origin": "Stockholm Central", "destination": "Göteborg Central", "travelDate": "2026-12-20", "travelTime": "06:00", "searchBy": "departure", "directOnly": false, "requirePrice": false, "maxResults": 10}
```
- `origin`, `destination` (the full public SJ station name, for example `Stockholm Central`, `Göteborg Central`, `Malmö Central`, `Oslo S`; no codes or addresses). Always send both.
- `travelDate` (Sweden local; empty means tomorrow; at most 330 days ahead), `travelTime` (default 08:00; this plugin's default is 06:00 when the user gives no time), `searchBy` `departure` or `arrival` (arrival searches leave out overnight trains that leave the day before).
- `directOnly`; `requirePrice` (true keeps only rows with a displayed price); `maxResults` 1-20 (this plugin's default 10).

Output row: `origin`, `destination`, `travelDate`, `departureTime`, `arrivalTime` (local clock times), `departureDateTime`, `arrivalDateTime` (ISO with the Europe/Stockholm offset), `durationMinutes`, `changes`, `direct`, `fromPriceSek` (the one-adult "from" price, null when SJ shows none, for example sold out), `currency` (SEK), `serviceSummary`, `services`, `trainNumbers`, `travelClasses` (for example "2 class", "2 class Calm", "1 class"), `amenities`, `bookingUrl` (SJ's journey-selection page for the route and date, where the user continues by hand), **`scrapedAt`** (UTC). Key-value record `OUTPUT` (outcome `DATA`, an empty result or `BLOCKED`; counts; warnings).

## FlixBus: `flixbus-route-price-scraper`

Buses on the FlixBus network. One city pair, one direction per run, over 1 to 14 consecutive dates.

Input:
```json
{"fromCity": "Berlin", "toCity": "Munich", "departureDate": "2026-12-20", "days": 1, "adults": 1, "children": 0, "bikes": 0, "currency": "EUR", "locale": "en", "directOnly": false, "sortBy": "departure", "maxResults": 10}
```
- `fromCity`, `toCity` (FlixBus city names, not station names; exact public FlixBus names work best). Always send both. Add `fromCountry` / `toCountry` (ISO two-letter codes, for example `US` for Portland) when a city name exists in several countries.
- `departureDate` (first date; empty means tomorrow; not a return date), `days` 1-14 consecutive dates from it.
- `adults` 1-9, `children` 0-9 (counts only), `bikes` 0-9.
- `currency` (ISO code, default EUR; FlixBus may normalize an unsupported one), `locale` (for example `en`, `de`, `fr`).
- `directOnly`; `sortBy` `departure`, `price` or `duration`; `maxResults` 1-500 across all dates (**default 50**; this plugin's default 10 for one date, about 10 per date for several).

Output row: `searchDate`, `fromCity`, `toCity`, `departureTime`, `arrivalTime` (ISO with the local offset), `departureStation`, `arrivalStation` (when FlixBus supplies them), `durationMinutes`, `durationText`, `direct`, `transferType` (number of transfers is `legs` minus one), `status` (for example "available"), `price` ("total passenger price before the global platform fee"), `originalPrice`, `priceWithPlatformFee` (the total including FlixBus's booking fee, when supplied), `currency`, `availableSeats`, `availableBikeSlots`, `capacity` ("high", "low"), `amenities`, `operators`, `legs[]`, `bookingUrl` (FlixBus search page for the route and date; not a reservation), **`scrapedAt`** (UTC). Prices are totals for the passengers searched. The same bus can appear twice when it stops at two stations in one city (each row has its own `tripId`). Key-value record `SUMMARY` (`stopReason`: completed, result_limit, timeout, blocked, invalid_input or error; dates searched; counts; warnings). A date that fails is a warning while the other dates still return trips.

## US intercity: `us-intercity-rail-bus-scraper`

United States: live Greyhound and Megabus fares plus Amtrak's public timetable. **Amtrak rows have no fares or seats** (and no live delays). Several routes in one run.

Input:
```json
{"routes": [{"origin": "New York, NY", "destination": "Boston, MA", "date": "2026-12-20"}], "providers": ["greyhound", "megabus"], "adults": 1, "currency": "USD", "maxResults": 20}
```
- `routes` (array of `{origin, destination, date}`): city names for buses (format "New York, NY"), Amtrak station names or three-letter codes for rail. Always send `routes` with a `date` on every item: the default route is billed, and a route without a date uses run day + 7 (`dateOffsetDays`, 1-60). The same pair can be listed once per date for a date scan.
- `providers` (`amtrak`, `greyhound`, `megabus`; default all three). Leave out `amtrak` when only fares matter: its rows are billed and have no price. Add it only when the user wants train times.
- `adults` 1-9 (bus fares; no children field); `currency` `USD` or `CAD` (Greyhound only; Megabus prices are always USD); `maxResults` 1-500 (**default 50**, shared "fairly" across routes and providers); `requestTimeoutSecs` 5-120 (default 30).

Output row: `provider` (`amtrak`, `greyhound`, `megabus`), `mode` (`rail`, `bus`), `origin` and `destination` (`name`, `code`, `stopName`), `departureTime`, `arrivalTime` (local time **with the local UTC offset**, for example `2027-01-14T00:15:00-05:00`, as seen in the 2026-12-17 smoke test), `durationMinutes`, `transfers`, `serviceName`, `serviceNumber`, `carrier` (operator code; Greyhound can sell partner-operated trips), `price` and `currency` (fare for the requested adults; null on Amtrak rows), `availability` (`scheduled` on Amtrak rows), `seatsLeft` (only when Greyhound shows a low count), `amenities`, `segments[]`, `bookingUrl` (the carrier's booking page; generic for Amtrak), `sourceUrl` (an API endpoint: **not a link to show the user**), `queryDate`, **`scrapedAt`** (UTC). Key-value record `OUTPUT` (`status` `DATA`, `EMPTY`, `BLOCKED`, `REJECTED`, `FAILED`; `resultCount`; `stopReason`; `byProvider`; `warnings`). If one carrier fails the others still return rows and the failure is in `warnings`.

## Google Flights: `google-flights-scraper-api`

Live Google Flights search between two IATA airport or metro codes for a chosen date: one-way, round trip or multi-city (2-6 legs). One route or one multi-city itinerary per run; up to 100 fares.

Input:
```json
{"origin": "SFO", "destination": "ORD", "tripType": "oneWay", "departureDate": "2027-01-15", "adults": 1, "children": 0, "cabinClass": "economy", "currency": "USD", "nonStop": false, "maxResults": 10}
```
- `origin`, `destination` (three-letter IATA airport or metro codes; no city names). Always send both.
- `tripType` **default `roundTrip`**: always send it; `oneWay` for one-way fares. `departureDate` (empty means today + 14 days); `returnDate` for round trips (empty means 7 days after departure). `multiCityLegs` for `multiCity`: `[{"origin": "JFK", "destination": "LHR", "date": "2026-12-02"}, ...]`, 2-6 legs.
- `adults` 1-9, `children` 0-8 (counts only); `cabinClass` `economy`, `premiumEconomy`, `business` or `first`; `currency` (ISO code, default USD); `nonStop`; `maxResults` 1-100 (**default 20**; this plugin's default 10); `includeRawText` (leave false).

Output row: `tripType`, `origin`, `destination`, `departureDate`, `returnDate`, `itinerary`, `price` and `currency` (**on round trips the round-trip total**, while airline, times and stops describe the outbound flight; whether the price is per person or for all passengers is not documented), `airline`, `flightNumbers`, `departureTime` and `arrivalTime` (local clock text such as "7:05 PM" and "12:59 AM+1"), `duration` (text), `stops` (text: "Nonstop", "1 stop"), `cabinClass`, `bookingUrl` (**always null**), `searchUrl` (the Google Flights search to give the user), **`scrapedAt`** (UTC), `warnings`. No seats or baggage. Key-value record `OUTPUT` (status such as `INVALIDINPUT` for a past date, fare count, warnings). A rejected input pays only the start fee.

## Momondo: `momondo-flight-prices-scraper`

Momondo's **published route deals**, not a live search: each route page publishes a limited set of recent deals (usually 15 to 40) with their own dates. Date and price fields only filter those deals. Up to 25 routes per run.

Input:
```json
{"origin": "JFK", "destination": "LHR", "tripType": "oneway", "departureDateFrom": "2027-01-10", "departureDateTo": "2027-01-31", "currency": "USD", "maxResults": 10}
```
- `origin`, `destination` (IATA airport or metro code, or a city name or slug such as `New York` or `new-york-city`), or `startUrls` with up to 25 public route pages (`https://www.momondo.com/flights/<origin>/<destination>`; never `/flight-search/` URLs). Send one of the two: with both empty the JFK → LHR route is billed.
- `tripType` `all`, `roundtrip` or `oneway`; `dealCategory` `all`, `roundtrip`, `oneway`, `direct` or `lastminute` (must not conflict with `tripType`); `nonstopOnly`; `departureDateFrom`, `departureDateTo`; `maxPrice` (in the market currency). All filter after reading and can leave zero rows.
- `currency` `USD`, `EUR`, `GBP`, `CAD`, `AUD`, `INR` or `ZAR` (picks the Momondo country site); `maxResults` 1-200 across all routes (**default 20**); `maxRequestRetries` 0-4 (leave the default).
- **No passenger or cabin input**: prices are per person for the deal as published.

Output row: `price` (formatted) and `priceValue`, `currency`, `priceMode` (always per person), `airline`, `airlineCodes`, `departureAirport`, `arrivalAirport` (and names, cities), `departureDate`, `returnDate`, `departureTime`, `arrivalTime` (local; an arrival can be a clock time with no date), `duration`, `durationMinutes`, `stops`, `stopAirports`, `legs[]` (outbound first, then return), `bookingProvider`, `dealCategories`, `isDirect`, `isCheapest` (cheapest among the returned deals on its route), `tripType`, `cabinClass`, `site`, `routeUrl`, `resultUrl` (deep link that opens the deal's dates and route on Momondo: the link to give the user), **`scrapedAt`** (UTC time the route page was fetched; the fare is what Momondo showed when the deal was found). No seats, baggage or bookings. Key-value record `SUMMARY` (status `data`, `empty`, `rejected`, `blocked`, `failed`; warnings).

## OurAirports: `ourairports-global-airport-database-scraper`

Airport reference data (IATA and ICAO codes, city, type, coordinates) from the worldwide OurAirports files, downloaded at the start of each run. Not a fare source. Use it only to find an airport code you are not sure of.

Input:
```json
{"datasetType": "airports", "search": "Lisbon", "countryCode": "PT", "airportType": "large_airport", "maxResults": 5}
```
- `datasetType` `airports` (default; the only table this plugin uses); `search` (case-insensitive text matched against every column: a name, city or code); `countryCode` (ISO two-letter); `regionCode` (for example `US-CA`); `airportType` (free text: `large_airport`, `medium_airport`, `small_airport` ...; a typo filters out everything); `maxResults` 1-10,000 (**default 100**; this plugin's default 5).
- Never send an empty input: it bills 100 airports worldwide.

Output row: `name`, `type`, `municipality` (city), `countryCode`, `regionCode`, `iataCode`, `icaoCode` (where assigned), `latitude`, `longitude`, `elevationFt`, **`scrapedAt`**. Small airfields often have no IATA code. Community-maintained: good for finding codes, not for navigation.
