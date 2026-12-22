# Activity contracts: Eventbrite, Google Events and AllTrails

Exact inputs and outputs, read from the live Apify schemas and READMEs on 2026-12-17. Paths in this file are relative to the `activity-finder` skill folder; the other skills read it as `../activity-finder/references/activity-contracts.md`. Tripadvisor attractions use the contract in `../stay-finder/references/stay-contracts.md` with `hospitalityType: "attraction"`. Prices are only in `../fare-compare/references/price-table.md`. None of these Actors buys tickets, RSVPs or signs in.

## Eventbrite: `eventbrite-event-scraper`

Public Eventbrite events by keyword in a location, or by event URL. The primary events source: real start and end times with a UTC offset, venue and address, lowest ticket price and a free flag.

Input:
```json
{"searchQueries": ["food festival", "live music"], "location": "chicago", "dateFilter": "this-weekend", "startUrls": [], "maxResults": 20, "includeDescription": false, "includeOrganizer": false}
```
- `searchQueries` (up to 20; each reads the first Eventbrite results page, about 20 to 30 events): keywords such as "jazz", "food festival", "startup networking".
- `location` (**default `new-york`, billed when missing**): an Eventbrite city, region or country slug such as `new-york`, `london`, `chicago`, `san-francisco`, `toronto`; one per run.
- `startUrls`: **always send `[]`** with keyword searches (the README says a sample URL is read otherwise); or up to 50 event pages `https://www.eventbrite.com/e/<slug>-tickets-<id>` on eventbrite.com, .co.uk, .ca, .com.au or .ie.
- `dateFilter` `all` (default), `today`, `tomorrow`, `this-weekend`, `this-week`, `next-week` or `this-month`, as Eventbrite defines them for the location. **There is no exact date range**: use the window that covers the trip when one does, otherwise `all`, and filter `startDate` against the travel dates afterwards.
- `category` (an extra keyword Eventbrite may apply), `maxResults` 1-200 across all keywords and URLs (**default 25**; this plugin's default 20), `includeDescription` (default true; this plugin sends false unless the user wants descriptions), `includeOrganizer` (default true; **this plugin always sends false**, because organizers can be individuals).

Output row: `title`, `url` (the event page, where the user sees every ticket tier and buys themselves), `startDate`, `endDate` (ISO with the UTC offset; `timezone` is often null), `isOnline`, `venueName`, `venueAddress`, `city`, `region`, `postalCode`, `country`, `category` (sometimes a schema.org attendance-mode URL instead), `price` (lowest published ticket price; null when sales have ended), `currency`, `isFree`, `imageUrl`, **`scraped_at`** (UTC; snake_case), `source_url`. No coordinates. A recurring series can show the series' first date in `startDate`. Key-value record `SUMMARY` (counts, warnings, stop reason).

## Google Events: `google-events`

Event cards from Google Search for topics in a place. A fallback for places Eventbrite does not cover well: few rows (about 4 per results page), **no price**, and dates without a time zone.

Input:
```json
{"searchQueries": ["live music", "festivals"], "location": "Lisbon, Portugal", "dateFilter": "this_weekend", "maxResults": 10, "responseFormat": "concise"}
```
- `searchQueries` (1-5 topics; **default `["concerts"]`, billed when missing**); `location` (free text such as "Lisbon, Portugal" or "Austin, TX"; **default "New York, NY", billed when missing**; an unrecognized place may return events near the requester).
- `dateFilter` `any` (default), `today`, `tomorrow`, `this_weekend`, `this_week`, `next_week` or `this_month`: **a hint, not a constraint**; events outside the window are still returned and charged. With `any` the Actor reads up to 6 pages per topic (about 20 to 25 events); a specific window returns about 4 per topic.
- `maxResults` 1-100 across all topics (**default 25**; this plugin's default 10); `responseFormat` `concise` or `detailed` (default); `requestDelayMs` (leave 0).

Output row: `title`, `startDate` (venue-local `YYYY-MM-DDTHH:mm:ss` with **no offset and the year inferred**, because Google omits it; null when no day is shown), `dateText` (the card's date text, for example "Sat, Aug 15 · 7–10 PM": show it beside the parsed date), `eventType`, `venue`, `address` (usually only the city), `description`, `ticketUrl` and `organizer` (null on every record of the README's test run), `sourceUrl` (the Google search used: the link to give when `ticketUrl` is null), **`scrapedAt`**, `warnings`. Key-value record `OUTPUT` (outcome `DATA`, `EMPTY`, `BLOCKED` or `FAILED`; counts; warnings). A blocked search makes no event charges. Counts vary from run to run, because Google shows its event cards on some requests and not others.

## AllTrails: `alltrails-scraper`

Hiking and outdoor trails from AllTrails' public search results: length, elevation gain, difficulty, estimated time, rating, review count, park and closure flag. Trails have no dates. No coordinates, GPX tracks, review text, photos or trail conditions.

Input:
```json
{"mode": "byPark", "park": "yosemite-national-park", "maxItems": 5}
```
- `mode`: `search` (free-text `searchQuery`, for example "waterfall hike"), `byPark` (`park` slug such as `yosemite-national-park`, `zion-national-park`), `byCity` (`city` slug such as `denver` with `state`; or a state's top trails, about 100, when `city` is empty), `byCountry` (`country` slug such as `us`, `canada`, `england`, `italy`, `new-zealand`; about 100 top trails), `byTrail` (`trailSlug` with `state`), or `byUrl` with `startUrls` (trail, park, city, state or country pages, for example `https://www.alltrails.com/us/colorado`; not explore or list pages). Always send a mode and its source: an input without a source has nothing to read, and a stray `state` alone can switch to a state's top trails.
- `country` (default `us`; with keyword search `us` searches every country, any other value keeps the search inside that country), `state` (region slug; outside the US also set `country`, for example `italy` with `south-tyrol`).
- Filters: `difficulty` (`easy`, `moderate`, `hard`, `strenuous`, `expert`), `routeType` (`loop`, `out-and-back`, `point-to-point`; most summaries do not state it, so it returns far fewer trails), `activity` (added as a keyword only), `minRating` 0-5, `minLengthKm`, `maxLengthKm`. Difficulty and length filters drop trails without the value.
- `maxItems` (**default 10; 0 means every trail found**, up to about 100 per source; this plugin's default 5).

Output row: `name` (a trailing "…" means the name was cut short), `url`, `difficulty`, `routeType` (empty in the runs the README shows), `lengthKm`, `lengthMiles`, `elevationGainMeters`, `elevationGainFt`, `estimatedDuration` (text) and `estimatedDurationMinutes`, `avgRating` (0-5), `numReviews`, `state`, `country`, `areaName` (park or area), `isClosed` (true when AllTrails marks the trail [CLOSED]), `description` (often cut short), `searchRank`, **`scrapedAt`**. Key-value record `OUTPUT` (status `DATA`, `EMPTY`, `BLOCKED`, `REJECTED`, `FAILED`; `chargedTrailEvents`; warnings). A trail that appears only as a link without its data is not charged. Runs take about a minute for 10 trails.
