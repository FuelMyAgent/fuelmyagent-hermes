# Neighborhood Actor contracts

Crime, schools, air quality, internet providers and Census figures, read on 2026-12-17 from the Actors' live schemas; none was run through the plugin before release. Building permits are in `../property-records/references/records-contracts.md`; prices in `../property-search/references/price-table.md`. Paths in this file are relative to the `neighborhood-report` skill folder. Tool names are `muhammadafzal--<slug>`, possibly with a server prefix, underscores or a shortened suffix.

## From an address to each input

| Section | Input the Actor needs | How to get it |
|---|---|---|
| Crime | US state code, or the FBI ORI of the local police agency | state from the address; ORI only from the user or the agency's page on the FBI Crime Data Explorer (cde.ucr.cjis.gov). Never guess an ORI: a wrong one returns another agency's figures |
| Schools | "City, ST" | city and state from the address; filter the returned schools by `zipCode` |
| Air quality | city name, or latitude and longitude | city from the address; coordinates only when the user, a listing row or a reliable lookup gives them |
| Internet providers | 5-digit ZIP code or "City, ST" | ZIP from the address |
| Census | ZIP code tabulation area (ZCTA) | the ZIP code; PO-box-only ZIP codes have no ZCTA |
| Permits | city preset and ZIP code | Chicago, San Francisco, Austin, Seattle and New York City only |

---

## FBI crime statistics: `fbi-crime-data-scraper`

Yearly offense counts and rates from the FBI Crime Data Explorer for the nation, a state or one law-enforcement agency, 1960 to the latest published year; the data lags about a year (the Actor's default `toYear` is 2024), so if the last year returns no rows, end one year earlier. No city, county, ZIP or street level.

Input, state level:
```json
{"dataMode": "summary", "locationLevel": "state", "stateCode": "TX", "offenses": ["violent-crime", "property-crime"], "fromYear": 2021, "toYear": 2023, "maxResults": 6}
```
Agency level (only with a confirmed ORI): `{"dataMode": "summary", "locationLevel": "agency", "ori": "<9-character ORI>", "offenses": ["violent-crime", "property-crime"], "fromYear": 2021, "toYear": 2023, "maxResults": 6}`.
- `dataMode`: `summary` (default; nation, state or agency) or `nibrs` (state-level NIBRS offense counts only).
- `locationLevel`: `national`, `state` (default) or `agency`.
- `stateCode`: 2 letters, **default `CA`**; always send it for state queries.
- `ori`: FBI Originating Agency Identifier (9 characters, for example `CA0194200` is the Los Angeles Police Department in the Actor's own example); used only with `agency`.
- `offenses`: up to 10 summary slugs. Documented by the Actor: `violent-crime` and `property-crime` (the defaults), `homicide`, `robbery`, `burglary`, `arson`. The FBI API also names `aggravated-assault`, `larceny`, `motor-vehicle-theft` and `rape`, which the Actor does not list: if one returns no rows, say so and keep the two totals. NIBRS mode takes offense codes (`120` robbery, `220` burglary, `240` motor vehicle theft, `13A` aggravated assault).
- `fromYear`, `toYear`: inclusive (defaults 2020 and 2024). Ask for the last 3 years; the latest year may not be published yet, and that just returns fewer rows.
- `maxResults`: 1 to 1,000 (default 100): set it to offenses × years.
- `apiKey`: optional; the Actor uses the public `DEMO_KEY`, which is rate-limited. Ask the user for their free api.data.gov key only if a run fails with a rate-limit message.
- `requestDelayMs`: leave at the default.

Dataset row: `recordType`, `dataYear`, `locationLevel`, `stateCode`, `ori`, `offense`, `count`, `actual` (offenses reported), `cleared` (clearances), `rate` (per 100,000 residents of the area the reporting agencies cover; check `warnings`), `population` (population covered), `sourceUrl`, `retrievedAt`, `raw`, `warnings[]`. Agencies that did not report in a year (common in 2021, the first year of NIBRS-only reporting) give null rates: say "not reported", never zero.

---

## GreatSchools ratings: `greatschools-scraper`

School profiles from greatschools.org for a US city: the GreatSchools summary rating (1 to 10), test-score and student-progress ratings, community reviews, enrollment, student-teacher ratio, demographics and nearby schools.

Input:
```json
{"location": "Austin, TX", "schoolLevels": ["elementary", "middle", "high"], "schoolTypes": ["public", "charter"], "maxResults": 10}
```
- `location`: "City, ST" or "City, State Name"; no ZIP code or address. Send it or `startUrls`; there is no default.
- `startUrls`: GreatSchools school profile, city or best-schools list URLs. A single school's profile URL returns that school with its `nearbySchools` (name, rating, distance in miles): the cheapest way to cover the schools near one address when the user names a school.
- `schoolLevels`: `preschool`, `elementary`, `middle`, `high`. `schoolTypes`: `public`, `charter`, `private`. Empty means all.
- `maxResults`: 1 to 10,000 (**default 10**). The city list is not ordered by distance, so in a big city the first schools may not be near the address; keep the rows whose `zipCode` matches the address or a neighboring ZIP code. The standard report estimate assumes 10 schools; in a large city send 20 to 25 instead and add USD 0.012 a school to the estimate you show the user.
- `maxConcurrency`: leave at the default. Unknown fields are rejected.

Timing: one page per school; pass `callOptions.timeout: 600` for up to 50 schools.

Dataset row: `schoolId`, `gsid`, `name`, `url`, `state`, `city`, `county`, `address`, `zipCode`, `districtName`, `districtUrl`, `schoolType`, `grades` (can be shortened, for example "PK, K"), `gradeLevels` (the full span, for example "PK,KG,1,2,3,4,5": use it for the Grades column), `greatSchoolsRating` (1 to 10), `testScoreRating`, `studentProgressRating` (1 to 10), `reviewRating` (1 to 5 community average), `reviewCount`, `enrollment`, `studentTeacherRatio`, `lowIncomePercent`, `regularAttendancePercent`, `titleI`, `ethnicity[]`, `genderBreakdown[]`, `collegeSuccessAwards[]`, `nearbySchools[]` {`name`, `url`, `rating`, `distanceMiles`, `type`, `grades`} (these four were empty in city-list rows), `reviews[]`, `phone`, `website`, `schoolLeader`, `schoolLeaderEmail`, `description`, `scrapedAt`. School attendance zones are not included: a nearby school is not necessarily the assigned school.

---

## Air quality: `waqi-air-quality-scraper`

Current air quality from the World Air Quality Index: AQI, category, dominant pollutant, per-pollutant index values, weather, station location and an optional daily forecast, for cities that have a page on aqicn.org.

Input (by city name; the only form to use):
```json
{"locations": ["Austin"], "includeForecast": false, "maxResults": 1}
```
- `locations`: city names, station names, station IDs (`@12345`) or `geo:LAT;LNG` strings. **Default `["Shanghai"]`**: always send a city name.
- `coordinates`: do not send. While the publisher's WAQI token is unset, the Actor ignores them and bills a Shanghai row instead (seen on 2026-12-17).
- `searchQueries`, `bounds`, `startUrls`: not needed for a report.
- `includeForecast` (default true): send `false`; without the token the forecast comes back empty.
- `maxResults`: 1 to 1,000 (default 10): send 1 per place.
- `requestDelayMs`: leave at the default.

The Actor reads a WAQI token from its publisher's settings (users cannot pass their own). In a test run on 2026-12-17 the token was not set, so the Actor read public aqicn.org city pages instead. That works only for cities with such a page: Shanghai and Beijing have one, but Austin and Los Angeles returned no row (the start fee was still charged). For a US place, expect no reading: run it only when the user asks for air quality and say it may come back empty. Check that the row's `city_name` is the place you asked for; a Shanghai row is the Actor's default, not the place, so leave it out and say so.

Dataset row: `mode`, `query`, `station_uid`, `station_name`, `city_name`, `city_url`, `latitude`, `longitude`, `aqi`, `aqi_category`, `dominant_pollutant`, `pm25`, `pm10`, `o3`, `no2`, `so2`, `co`, `temperature_c`, `humidity_pct`, `pressure_hpa`, `wind_speed_mps`, `observation_time`, `forecast_daily[]` {`date`, `pm25`, `pm10`, `o3`, `uvi`}, `attribution_names[]`, `attribution_urls[]`, `data_source`, `source_url`, `scraped_at`, `warnings[]`.

- `aqi` uses the US EPA scale: 0 to 50 Good, 51 to 100 Moderate, 101 to 150 Unhealthy for Sensitive Groups, 151 to 200 Unhealthy, 201 to 300 Very Unhealthy, over 300 Hazardous.
- The pollutant fields are AQI sub-index values, not concentrations in µg/m³: label them as index values.
- It is a snapshot at `observation_time`, not an annual average: say so, and give the distance to the station when you know the address coordinates.
- Name the data source with `attribution_names` (WAQI and the monitoring agency).

---

## Internet providers: `internet-providers-by-zip-scraper`

Internet providers serving a US ZIP code or city, from BroadbandNow: connection types, share of the area covered, download speed range, monthly price range, data cap and rating.

Input:
```json
{"locations": ["78704"], "maxItems": 20}
```
- `locations` (required): 1 to 100 entries, each a 5-digit ZIP code or "City, ST". No default.
- `maxItems`: 1 to 5,000 (default 50). The cap key is `maxItems`, not `maxResults`. A ZIP code usually lists 8 to 15 providers; send 20 per ZIP code.

Dataset row: `searchLocation`, `postalCode`, `city`, `state`, `rank`, `provider`, `providerId`, `serviceCategory` (Residential or Business), `connectionTypes[]` (Fiber, Cable, 5G Internet, Fixed Wireless, Satellite, IPBB), `primaryConnectionType`, `availabilityPercent`, `lowCoverage`, `speedRange`, `minDownloadMbps`, `maxDownloadMbps` (Mbps), `priceRange`, `startingPriceUsd`, `maxPriceUsd` (USD a month), `dataCap`, `rating` (out of 5), `ratingCount`, `providerUrl`, `sourceUrl`, `scrapedAt`. Show residential rows unless the user asks about business service. Coverage is an area estimate, not a check of one address: tell the user to confirm availability at the exact address with the provider. No upload speeds.

---

## US Census figures: `us-census-bureau-scraper`

US Census Bureau tables (American Community Survey and Decennial Census) for any Census geography, including ZIP code tabulation areas.

Input, one ZIP code:
```json
{"dataset": "acs/acs5", "year": 2023, "variables": ["NAME", "B01003_001E", "B19013_001E", "B25077_001E", "B25064_001E", "B25003_002E", "B25003_003E", "B01002_001E"], "for": "zip code tabulation area:78704", "maxResults": 1}
```
- `dataset`: `acs/acs5` (default; use it for ZIP codes), `acs/acs1`, the `subject` and `profile` variants, `acs/acsse`, `dec/pl`, `dec/dhc`, `dec/dp`, `dec/sf1`.
- `year`: vintage (default 2023). A newer 5-year release may exist; if a later year fails, fall back to 2023.
- `variables`: Census codes, up to 100 from up to 10 tables. The standard set for a report: `B01003_001E` total population, `B01002_001E` median age, `B19013_001E` median household income (USD), `B25077_001E` median value of owner-occupied homes (USD), `B25064_001E` median gross rent (USD a month), `B25003_002E` owner-occupied and `B25003_003E` renter-occupied housing units.
- `for`: geography. **Default `state:*`** (about 52 billed rows): always send it. ZIP code: `zip code tabulation area:<ZIP>` without `in`. County: `county:<fips>` with `in: ["state:<fips>"]`.
- `in`, `predicates`, `ucgid`: only for other geographies.
- `maxResults`: 1 to 50,000 (default 1,000): send the number of geographies.

Dataset row: `dataset`, `year`, `rowNumber`, `values` (object: each variable code to a string value, plus the geography columns), `geography`, `queryUrl`, `retrievedAt`. Values are text: cast them to numbers. Negative sentinel values such as `-666666666` mean "not available": show "not available". ACS figures are 5-year estimates with margins of error; say "estimate" and give the period (for example 2019 to 2023 for the 2023 5-year release).
