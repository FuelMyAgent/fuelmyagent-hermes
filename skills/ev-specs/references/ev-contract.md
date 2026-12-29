# EV Database contract

Exact inputs and outputs of `ev-database-scraper`, read from its live Apify listing (input schema, dataset schema and full README) on 2026-12-17. Paths in this file are relative to the `ev-specs` skill folder. Prices are only in `../used-car-search/references/price-table.md`; the people and price rules are in `../used-car-search/references/market-rules.md`. Send only the fields listed here. Values marked "this plugin's choice" are the plugin's own defaults.

## `ev-database-scraper` (EV Database)

Electric car specifications, EV Database's real-world range and consumption estimates, and new-car list prices, from ev-database.org's regional indexes. It covers cars sold in Europe and the UK; there are no US EPA figures and no US prices.

Input:

```json
{ "query": "Tesla Model 3", "market": "eu", "maxResults": 10, "includeDetails": false }
```

| Field | Notes |
|---|---|
| `query` | keeps vehicles whose make or model contains the text (for example `Tesla Model 3`, `Kia EV3`). **Always send it**: blank, the Actor bills the whole index up to the cap. It is a text match, not a relevance search: a short query such as `Tesla` returns every variant up to the cap, in index order. One query per run. |
| `market` | `eu` (Actor default), `uk`, `nl`, `de`, `fr`, `it`, `es`: which regional index to read; other indexes can show different availability and prices. Use `uk` for the UK, `nl` or `de` for those countries, otherwise `eu`. |
| `maxResults` | 1 to 5,000, Actor default 25. This plugin's choice: 10 per model searched (variants of one model rarely pass 10). |
| `includeDetails` | Actor default `false`. `true` opens each vehicle page for the sectioned `specifications` tables (battery, charging, range, performance, efficiency, pricing and more). Same price per row, slower (the README timed one detail record at about 7 seconds). This plugin's choice: `false` unless the user asks for a detail the index row does not have, and then with 10 rows at most. |
| `requestDelayMs` | leave it out. |

Output fields: `vehicleId`, `make`, `model` (model and trim text), `name` (full make and model name), `vehicleUrl`, `imageUrl`, `availability` (availability or discontinuation text as the index shows it), `drive` (for example Front Wheel Drive, All Wheel Drive), `marketSegment`, `seats`, `heatPump`, `towingPossible`, `safetyRating` (Euro NCAP stars; null when none shown), `realRangeKm` (EV Database's estimated real range), `efficiencyWhPerKm`, `weightKg` (lowest curb weight), `acceleration0To100Sec`, `oneStopRangeKm` (highway range with one 15-minute charging stop), `usableBatteryKwh`, `fastChargePowerKw` (average 10 to 80 percent fast-charging power), `towingCapacityKg`, `cargoVolumeLitres` (seats up), `priceRangeEurPerKm` (EV Database's euros-per-km-of-range indicator), `prices` (list prices as text with the currency symbol, for Germany, the Netherlands and the UK when shown, for example `{"de": "€37,970", "nl": "€36,990", "uk": "£37,990"}`; which keys appear for `fr`, `it` and `es` is not documented), `specifications` (with details only), `sourceUrl` (the regional index read), `scrapedAt` (UTC). Key-value record `SUMMARY`: counts, market, detail mode, warnings, stop reason.

There are no sellers, locations, VINs or used prices: this is a specification database, not listings.

How to read the figures:

- `realRangeKm` and `efficiencyWhPerKm` are EV Database's own estimates of real-world driving under its standard conditions, not the official homologation (WLTP) figure and not a guarantee. Say "EV Database estimate".
- `prices` are new-car list prices as EV Database shows them for that country; they are not dealer quotes and not used-car prices. Keep each country's price in its own currency.
- `availability` matters: an older variant that is no longer sold still has specs, but its list price is historical.
- Miles are not given: convert km to miles (divide by 1.609) only when the user asks, and say so.
