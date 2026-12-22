# Charging contract: Open Charge Map

Exact inputs and outputs, read from the live Apify schema and README on 2026-12-17. Paths in this file are relative to the `ev-charging-check` skill folder; the other skills read it as `../ev-charging-check/references/charging-contract.md`. Prices are only in `../fare-compare/references/price-table.md`. The Actor reads a public registry: it does not reserve or start a charge, pay, or sign in.

## `openchargemap-ev-station-scraper`

EV charging station records from Open Charge Map, the open crowd-sourced registry of public chargers, by coordinates and radius, map box or country. **No live availability, no session prices, no route input.** Charged per station returned; **no start fee**. Little used (2 public runs in the 30 days before 2026-12-17, both succeeded).

Input (radius around a stop):
```json
{"latitude": 39.7392, "longitude": -104.9903, "distance": 10, "distanceUnit": "miles", "maxResults": 20}
```
- One geography per run:
  - `latitude`, `longitude` (decimal degrees) with `distance` 0.1-500 (default 25, used only with coordinates) and `distanceUnit` `km` (default) or `miles`. There is no city or address search: work out the coordinates of each stop yourself (state them in the answer as approximate) or ask the user.
  - or `boundingBox` `{"north": …, "south": …, "east": …, "west": …}` (all four; never combined with a radius).
  - or `countryCode` (ISO 3166-1 alpha-2 such as `US`, `GB`, `DE`; returns the first `maxResults` stations in an undocumented order, so it is not useful for a trip on its own; it can be combined with a box).
  - What happens with no geography is not documented: always send one.
- `maxResults` 1-10,000 (**default 100, billed**; this plugin's default 20 per stop).
- Filters by Open Charge Map reference ID: `operatorIds`, `connectionTypeIds`, `statusTypeIds` (integer arrays; the ID lists are not in the schema, so this plugin leaves them empty and filters the rows afterwards). `openDataOnly` (default false).
- `accessMode` `auto` (default), `web` or `api`; `apiKey` (a secret): **this plugin never asks for or sends an API key** and leaves `accessMode` at `auto`. The README asks large or recurring exports to use the user's own key: this plugin keeps runs small instead.

Output row: `stationId`, `name` (site or business name), `latitude`, `longitude`, `address`, `town`, `stateOrProvince`, `postcode`, `countryCode`, `country`, `operator` (network or owner), `usageType` (for example `Public`), `status` (for example `Operational`), `numberOfPoints`, `connections[]` (`type` such as "CCS (Type 2)", `level`, `powerKw`, `amps`, `voltage`, `quantity`), `accessComments`, `accessDaysTime` (only when contributors added hours), `dateLastVerified` (when the record was last confirmed in Open Charge Map; **not** the fetch time), `dataProvider`, `dataQuality`, `sourceUrl` (the Open Charge Map page: the link to give the user). Optional fields such as `powerKw`, `numberOfPoints` and `accessDaysTime` are null when nobody recorded them.

**No fetched-at field in the rows**: use the run's `finishedAt` from `get-actor-run` as the fetched time. Key-value record `OUTPUT` (status, stop reason, delivered and charged counts, the query, warnings; an area with no stations ends `empty` and costs nothing). Stations without an ID or coordinates are skipped and not charged.

Filtering after the run: fast charging means any connection with `powerKw` 50 or more (this plugin's rule of thumb; say so); connector type by matching `connections[].type` text ("CCS", "CHAdeMO", "Type 2", "Tesla", "NACS"); public access by `usageType`; working by `status` "Operational". Rows with a null `powerKw` are "power not recorded", not slow.
