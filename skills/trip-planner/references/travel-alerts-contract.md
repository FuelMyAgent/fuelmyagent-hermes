# Travel alerts contract: GDACS

Exact inputs and outputs, read from the live Apify schema and README on 2026-12-17. Paths in this file are relative to the `trip-planner` skill folder; the other skills read it as `../trip-planner/references/travel-alerts-contract.md`. Prices are only in `../fare-compare/references/price-table.md`.

## `gdacs-disaster-alerts-scraper`

Official alerts from GDACS (the Global Disaster Alert and Coordination System, gdacs.org) for earthquakes, tropical cyclones, floods, volcanoes, droughts and wildfires, worldwide. **Not a public warning service**: no forecasts, local weather warnings, evacuation orders or travel advisories. GDACS updates its feeds about every six minutes; a run reads the state at that moment. Public data, no login, no people in the rows. 28 of 28 public runs succeeded in the 30 days before 2026-12-17.

Input (destination check):
```json
{"countries": ["JPN"], "alertLevels": ["orange", "red"], "daysBack": 14, "onlyCurrent": true, "maxResults": 5}
```
- `countries`: GDACS country names or **ISO-3 codes** (`JPN`, `PHL`, `USA`, `ITA`); not cities and not ISO-2 codes. **Default `[]` means worldwide (50 alerts, billed)**: always send the destination country, one entry per country on the trip.
- `boundingBox` `[west, south, east, north]` (antimeridian boxes supported): add it for coastal or island trips, because events at sea have `country` null and a country filter misses offshore cyclones.
- `alertLevels` `green`, `orange`, `red` (default all three; GDACS impact levels, not magnitudes): this plugin sends `["orange", "red"]` by default and adds `green` only when the user asks for every alert.
- `eventTypes` `EQ`, `TC`, `FL`, `VO`, `DR`, `WF` (default all six).
- `daysBack` 1-3650 (default 7) or `dateFrom` / `dateTo` (`YYYY-MM-DD`, inclusive; `dateFrom` overrides `daysBack`). This plugin's default: `daysBack` 14 with `onlyCurrent: true`.
- `onlyCurrent` (default true: events GDACS marks active).
- `maxResults` 1-5,000 (**default 50, billed**; this plugin's default 5 per destination, 10 for a multi-country trip).
- `skipSeen` (default false) and `watchlistName`: leave them alone; `skipSeen: true` hides alerts already returned in earlier runs.

Output row: `eventKey`, `eventId`, `episodeId`, `eventType` and `eventTypeName`, `name` (for example "Earthquake in United States"), `description`, `country`, `iso3`, `affectedCountries`, `alertLevel` (`green`, `orange`, `red`), `alertScore`, `severity` with `severityUnit` and `severityText` (for example "Magnitude 4.6M, Depth:36.925km"; units differ by hazard, and floods may show 0 with no unit), `isCurrent`, `isTemporary`, `startAt`, `endAt`, `modifiedAt` (UTC; GDACS's own update time), `latitude`, `longitude` (a point or the center of the event's box), `source` (for example "NEIC"), `reportUrl` (the GDACS report page: the link to give the user), `geometryUrl`, `detailsUrl`, `iconUrl`, **`scrapedAt`** (UTC). Key-value records `OUTPUT` (outcome, the query, counts, why the run stopped, warnings) and `STATE`. A query with no matching alerts pays the start fee only.

Presenting alerts: "GDACS-published alerts for <country> at <scrapedAt>; not official warnings. Check the destination's local authorities and your government's travel advice before you go." Credit GDACS as the source. No alerts means GDACS had no active orange or red alert for that country at that moment, not that the destination is safe.
