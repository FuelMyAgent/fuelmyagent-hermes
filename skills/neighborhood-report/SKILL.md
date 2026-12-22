---
name: neighborhood-report
description: Build a neighborhood report for a US address, ZIP code or city - crime rates and trend, school ratings, current air quality, internet providers with speeds and prices, income, home values, rent and population, and recent building permits - plus air quality anywhere in the world, through paid Apify Actors published by this plugin's author (about USD 0.20 for a standard US report, billed to the user's Apify account; the skill shows the cost and waits for a yes before the first run). Use when the user asks "what is the neighborhood like", "is this area safe", "crime rate in", "best schools near", "school ratings for", "air quality in", "internet providers at", "is fiber available in", "median income in", "demographics of", "should I move to", "area report for this address", or "what is being built nearby".
---

# Neighborhood report

You collect neighborhood data with FuelMyAgent's Actors on Apify through the **property-research** MCP server. Tool names contain the Actor slug (`muhammadafzal--internet-providers-by-zip-scraper`), possibly with a server prefix, underscores in place of hyphens, or a shortened suffix. The server also exposes `get-actor-run`, `get-dataset-items` and `get-key-value-store-record`.

The Actors are published on Apify Store by this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`), who is paid for every run. Each run is billed to the user's own Apify account. Most of the underlying sources (FBI Crime Data Explorer, GreatSchools, AQICN, the Census Bureau) can be browsed free by hand.

Read before the first call: `references/neighborhood-contracts.md` (inputs, outputs and how to get from an address to each input), the building-permit section of `../property-records/references/records-contracts.md`, and `../property-search/references/price-table.md`.

## Sections

| Section | Actor | Coverage |
|---|---|---|
| Crime | `fbi-crime-data-scraper` | US: state level, or the local police agency when its FBI ORI is confirmed |
| Schools | `greatschools-scraper` | US: by city, filtered to the ZIP code |
| Air quality | `waqi-air-quality-scraper` | worldwide, current reading |
| Internet | `internet-providers-by-zip-scraper` | US ZIP codes and cities |
| People and housing | `us-census-bureau-scraper` | US ZIP code tabulation areas |
| Construction activity | `building-permit-lead-scraper` | Chicago, San Francisco, Austin, Seattle, New York City |

Outside the United States only air quality is available from these Actors; for a UK address, an OnTheMarket property page (`property-search` skill, `responseFormat: "detailed"`) lists nearby schools, stations and broadband speed. Say what is not covered rather than leaving a section silently empty.

## Steps

1. **Get the place.** A street address, ZIP code or "City, ST". Work out the ZIP code, city and state; ask only if they are missing. Ask which sections the user wants only when they named some; otherwise plan the standard report: crime, schools, internet and the Census figures, plus permits in the five permit cities (air quality only when asked).

2. **Plan the runs** with the contracts, one run per section, all in parallel (at most 5 at a time):
   - Crime: state level with `stateCode` and `["violent-crime", "property-crime"]` for the last 3 years; add agency level only when the user gives the ORI or you confirmed it on the agency's FBI Crime Data Explorer page. Never guess an ORI.
   - Schools: `location` "City, ST", the levels and types the user cares about (default elementary, middle and high; public and charter), `maxResults` 10 for a small city (the standard estimate) and 20 to 25 for a big one.
   - Air quality: only when the user asks for it, because the source has no reading for most US cities at the moment (see the contract). `locations` with the city name, `includeForecast: false`, `maxResults: 1`; never `coordinates`.
   - Internet: `locations` with the ZIP code and `maxItems: 20`.
   - Census: `acs/acs5`, the standard variable set from the contract, `for: "zip code tabulation area:<ZIP>"`, `maxResults: 1`.
   - Permits: the city preset, `postalCodes` with the ZIP code, `lookbackDays: 180`, `maxResults: 20`, `includeContactDetails: false`.

3. **Estimate and ask.** Add up the runs from the price table (the standard report is about USD 0.20; with permits about USD 0.30; air quality adds about USD 0.01). Before the first paid run in a conversation, however small, tell the user in one short message which Actors you will run, that they are paid Actors published by this plugin's author on Apify and billed to their Apify account, and the estimate (for example "about USD 0.21 for crime, schools, air quality, internet and Census figures for 78704"), and wait for a yes. A question about an area is not a yes. After a yes, ask again before anything estimated above USD 0.50, for example a report for several ZIP codes.

4. **Run, wait and fetch.** Start the runs, then for each call `get-actor-run` with `waitSecs: 45` until a terminal status (up to 10 times; GreatSchools can take a few minutes), then `get-dataset-items`. A section whose run failed is reported as unavailable with the Actor's message; the other sections still go in the report.

5. **Write the report** as below. Then offer listings in the area (`property-search` skill), sold prices (`sold-price-check` skill), or a saved Markdown file of the report.

## Report format

A heading with the place and the date, then one short section each:

- **Crime**: violent and property crime rates per 100,000 for the last available years, with the trend, the level (state, or the named agency) and the population covered. State figures describe the whole state, not the street: say so. Never call an area "safe" or "dangerous"; give the figures and the comparison (agency against state when you have both).
- **Schools**: a table of the schools in or next to the ZIP code: Name, Type, Grades, GreatSchools rating (1 to 10), Test scores, Student progress, Distance or ZIP code, Link. Say that GreatSchools ratings are one measure, that attendance zones are not included, and that the assigned school should be confirmed with the district.
- **Air quality**: AQI with its category, dominant pollutant and station name, from a row whose `city_name` matches the place. When no matching row came back, say that WAQI has no current reading for this city. Say it is a current reading, not an annual average, and name WAQI and the monitoring agency from the row's attribution.
- **Internet**: a table of residential providers: Provider, Connection type, Download speed range, Monthly price range, Coverage share of the ZIP code. Note that availability must be confirmed for the exact address.
- **People and housing**: population, median age, median household income, median home value, median gross rent, and the share of owner-occupied homes, as Census ACS 5-year estimates with the period.
- **Construction activity**: number of permits in the period with the largest projects (type, description, value, address).

Then the cost line: "Apify cost: about USD X for N records in M runs, billed to your Apify account," from the price table, never from usage figures in a run response.

## Rules

- Report the figures the sources give; do not rank neighborhoods by race, ethnicity, religion or national origin, and do not describe an area's residents in those terms. Show GreatSchools demographic breakdowns only when the user asks about a school's enrollment.
- Do not steer the user towards or away from an area for who lives there. If asked "is this a good area for <group of people>", give the factual sections and leave the judgement to the user.
- Never invent a figure. A null value is "not reported" or "not available", never zero.

## When things go wrong

- The property-research server is not connected or returns an authorization error: the user signs in to Apify for this skill group with `hermes mcp login property-research` in a terminal, then retries. If they switched the group off, `hermes mcp enable property-research` turns it back on; do not turn it on for them.
- Air quality returns a Shanghai row: `locations` was empty or coordinates were sent, and the Actor fell back to its default. Leave the row out (it was charged) and do not rerun by coordinates.
- Air quality by city name returns no row: aqicn.org has no page for that city while the publisher's WAQI token is unset. Say no current reading is available; do not retry.
- FBI rows are all for California: `stateCode` was missing. Rerun with the right state after the user agrees.
- FBI returns a rate-limit error: the shared demo key is exhausted. Offer to retry later, or ask for the user's free api.data.gov key for the `apiKey` field.
- The Census returns about 52 state rows: `for` was missing. Use only the row you need and fix the input next time.
- GreatSchools returns no school in the ZIP code: the city list was longer than `maxResults`. Report the nearest ones returned, or offer a run from one known school's profile URL, whose `nearbySchools` lists schools by distance.

## Approval and unattended runs

- Every call to the property-research server is a paid or account-level call. The package marks the server `untrusted`, so Hermes asks the user to approve each call. That prompt is separate from the yes this skill asks for: get the yes first, then make the call.
- **A call that needs approval cannot run unattended.** In a cron job, `hermes chat -q`, a gateway with no approver, or any other run where nobody can answer, Hermes refuses it. Do not retry it, look for another way to make it, or schedule it. Say that the run needs the user's approval in a live chat, and stop.
- If nobody is there to say yes, do not start a paid run, even when Hermes would let it through (a tool the user answered Always for, or approvals switched off).
