# Row52 contract

Exact inputs and outputs of `row52-scraper`, read from its live Apify listing (input schema, dataset schema and full README) on 2026-12-17. Paths in this file are relative to the `salvage-yard-search` skill folder. Prices are only in `../used-car-search/references/price-table.md`; the people rules are in `../used-car-search/references/market-rules.md`. Send only the fields listed here. Values marked "this plugin's choice" are the plugin's own defaults.

## `row52-scraper` (Row52, Pick-n-Pull yards)

Vehicles set out at Pick-n-Pull self-service salvage yards in the US and Canada that list on Row52, by make, model, year, yard or ZIP code. The yard puts cars out for customers to pull their own parts; Row52 shows when each car arrived and its row in the yard. There are no part prices: each yard's price list is a link (`partsPricingUrl`).

Input for vehicles near a ZIP code:

```json
{ "searchMode": "vehicles", "make": "Honda", "model": "Civic", "year": "2012-2015", "zipCode": "95814", "distance": 50, "sort": "dateadded", "sortDirection": "desc", "includeVehicleDetails": true, "maxResults": 25 }
```

Input for the list of yards (every Pick-n-Pull yard on Row52; each yard row is billed like a vehicle row):

```json
{ "searchMode": "yards", "maxResults": 20 }
```

| Field | Notes |
|---|---|
| `searchMode` | `vehicles` (Actor default: cars in yards), `yards` (the yard locations; whether `zipCode` narrows this list is not documented), `vin` (a direct VIN lookup; in the input schema only, not in the README). |
| `make` | make name as Row52 spells it (for example `Honda`, `Chevrolet`). |
| `model` | model name. **A name that does not match Row52's list is dropped without warning** and every model of the make is searched: check the returned `model` values and say so when they do not match. |
| `year` | one year (`"2012"`) or a range (`"2010-2015"`), as text. |
| `vin` | full or partial VIN, with `searchMode: "vin"`. |
| `zipCode`, `distance` | ZIP or postal code and a radius in miles (Actor default 50; for example 20, 50, 100, 250, 500). Leave `make` and `model` out to see every car near the ZIP code. |
| `locationName`, `locationId` | one yard by name or city (for example `Rancho Cordova`), resolved to its ID, or the Row52 yard ID; `locationId: 0` is all yards. How these combine with `zipCode` is not documented: send only one way of choosing the place. |
| `sort` | `dateadded` (newest arrivals), `year`, `make`, `model`, `yard`. This plugin's choice: `dateadded`. |
| `sortDirection` | `asc` or `desc`. This plugin's choice: `desc`. |
| `hasImage` | `true` keeps only cars with photos. |
| `includeVehicleDetails` | Actor default `true` (trim, engine, transmission, color). Keep it. |
| `maxResults` | 1 to 5,000, Actor default 50. This plugin's choice: 25. Duplicate VINs in a run are removed. |
| `startUrls` | Row52 URLs (for example `https://row52.com/Search?MakeId=67&ModelId=960`); the schema does not document the item shape, so this plugin does not use it: use `make`, `model`, `year` and `zipCode` instead. |

Always send `make` or `zipCode` (or `locationName`): with neither, the Actor bills every make at every yard up to the cap.

Output fields for vehicles: `id`, `recordType` (`vehicle`), `vin`, `year`, `make`, `makeId`, `model`, `modelId`, `trim`, `engine`, `transmission`, `color`, `row` (the row in the yard where the car stands), `dateAdded` (when it was set out; ISO date with details on, text such as `Dec 08, 2026` without), `barCodeNumber`, `locationId`, `yardName`, `yardCity`, `yardState`, `yardZip`, `yardAddress`, `yardPhone`, `yardHours`, `yardMapUrl`, `partsPricingUrl`, `imageUrl`, `images`, `url`, `partsPullersCount` (the schema says pullers registered for the yard, the README says the count shown for the vehicle: do not use it), `scrapedAt` (ISO 8601; the schema example ends in `Z`, UTC). Yard rows carry the yard fields. Cars from before 1981 can carry a Row52 placeholder instead of a VIN. There is no mileage, price, damage or removal date.

How to read the rows:

- Row52 is read live, and yards remove cars without notice: a car listed may already be crushed or picked over. The yard's own site or a call before driving out is the check. Say so.
- Yard address, phone and hours belong to the business, not a person: they may be shown.
- Part availability is not in the data: a car being in the yard does not mean a given part is still on it.
