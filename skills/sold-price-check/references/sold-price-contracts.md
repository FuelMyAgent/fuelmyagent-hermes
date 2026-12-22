# Sold-price Actor contracts

The two register Actors below return recorded sales only. Sold rows from portals come from `compass-scraper` (`listingType: "sold"`), `rightmove-market-intelligence` (`dataTypes: ["SOLD"]`), `domain-scraper` (`listingMode: "sold"`) and `trulia-scraper` (sold search URL): their contracts are in `../property-search/references/listing-contracts.md`. The last recorded sale of a New Jersey parcel comes from `nj-property-tax-assessment-lookup` in `../property-records/references/records-contracts.md`. Prices for all of them are in `../property-search/references/price-table.md`. Paths in this file are relative to the `sold-price-check` skill folder.

Both Actors read official open data, read on 2026-12-17 from their live schemas; neither was run through the plugin before release. Tool names follow the same rule as the listing Actors: `muhammadafzal--<slug>`, possibly with a server prefix, underscores or a shortened suffix.

---

## HM Land Registry Price Paid, England and Wales: `uk-land-registry-prices-scraper`

Every registered residential sale in England and Wales since 1995, from the official yearly Price Paid files, or the latest monthly update. Full address including the house number. Scotland and Northern Ireland are not included.

Input:
```json
{"dataSource": "yearly", "year": 2025, "postcode": "M20 2", "propertyTypes": ["S", "T"], "maxResults": 100}
```
- `dataSource`: `yearly` (default; the corrected file for one transfer year) or `latestMonthlyUpdate` (the latest additions, changes and deletions, for any transfer date: a test run on 2026-12-17 returned rows dated 2007, 2023 and 2025, one of them a change). Use `yearly` for comparables. If you use the monthly file, send `recordStatuses: ["A"]` and a `dateFrom`, and never count `D` (deleted) rows as sales.
- `year`: 1995 to 2026 (default 2026, a partial year: recent months lag registration by weeks or months). **One year per run**: for a 3-year history start one run per year.
- `postcode`: exact postcode or prefix (`SW1A 1AA`, `M20 2`, `M20`, `CF10`); spaces and case ignored. **Default `NG8`**: always send it. The narrower the prefix, the more relevant the rows: a postcode district (`M20`) holds far more sales a year than a sector (`M20 2`) or a full postcode.
- `locationQuery`: case-insensitive text in the address fields (street, locality, town, district, county). Not geocoding; use it to narrow by street (`"WILMSLOW ROAD"`).
- `dateFrom`, `dateTo`: YYYY-MM-DD inside the chosen year.
- `minPrice`, `maxPrice`: GBP.
- `propertyTypes`: `D` detached, `S` semi-detached, `T` terraced, `F` flat or maisonette, `O` other. Empty means all.
- `newBuild`: `true` new builds only, `false` established only, omit for both.
- `tenures`: `F` freehold, `L` leasehold. `categoryTypes`: `A` standard sale, `B` additional (buy-to-let, repossession, non-private); send `["A"]` for market comparables.
- `recordStatuses`: `A`, `C`, `D`; meant mainly for the monthly file.
- `maxResults`: 1 to 10,000 (default 100). The Actor stops reading when it is reached. Unknown fields are rejected.

Dataset row: `transactionId`, `price` (GBP, deed price), `transferDate` (YYYY-MM-DD), `postcode`, `propertyType` (D, S, T, F, O), `propertyTypeLabel`, `newBuild`, `tenure`, `tenureLabel`, `paon` (house number or name), `saon` (flat or unit), `street`, `locality`, `townCity`, `district`, `county`, `categoryType`, `categoryTypeLabel`, `recordStatus`, `recordStatusLabel`, `fullAddress`, `sourceUrl` (the official file), `retrievedAt`. The Actor also writes a key-value record `SUMMARY`. No bedrooms, floor area or agent: for those use Rightmove `SOLD`.

Timing: not documented by the Actor. The yearly files are large and a narrow postcode search may still read much of one, so this plugin suggests `callOptions.timeout: 600`.

Attribution: show "Contains HM Land Registry data © Crown copyright and database right" under any table built from these rows.

---

## NYC rolling sales: `nyc-property-sales-scraper`

Every recorded sale in the five boroughs of New York City over roughly the last 12 months, from the Department of Finance rolling sales file on NYC Open Data. Sale prices paid, building class, units, square footage, year built. No buyer or seller names.

Input:
```json
{"borough": "brooklyn", "zipCode": "11215", "buildingClassCategory": "ONE FAMILY", "saleDateFrom": "2026-06-01", "minSalePrice": 100000, "sortBy": "newest", "maxResults": 50}
```
- `borough`: `all`, `manhattan` (**default**), `bronx`, `brooklyn`, `queens`, `staten-island`. Send the right borough, or `all`, whenever you filter by ZIP code or neighborhood outside Manhattan.
- `neighborhood`: partial Department of Finance neighborhood name (`PARK SLOPE`, `UPPER WEST SIDE`).
- `addressContains`: partial street address (`PARK AVENUE`, `100 BARROW STREET`); not a radius search.
- `zipCode`: one 5-digit ZIP code.
- `buildingClassCategory`: partial, case-insensitive category text, as in the rows' `buildingClassCategory` (the Actor's examples are `CONDO` and `ONE FAMILY`; `COOPS` matches the co-op categories). Not the 2-character class code.
- `saleDateFrom`, `saleDateTo`: YYYY-MM-DD.
- `minSalePrice`, `maxSalePrice`: USD. `includeZeroDollarSales` (default false): $0 and nominal transfers between related parties are left out unless the user asks; send `minSalePrice: 10000` for market comparables.
- `sortBy`: `newest` (default), `oldest`, `price-high`, `price-low`.
- `maxResults`: 1 to 10,000 (default 100). `maxRequestRetries`: leave at the default. Unknown fields are rejected.

Dataset row: `saleId`, `borough`, `boroughCode`, `neighborhood`, `buildingClassCategory` ("10 COOPS - ELEVATOR APARTMENTS"), `taxClassAtPresent`, `block`, `lot`, `easement`, `buildingClassAtPresent`, `address`, `apartmentNumber`, `zipCode`, `residentialUnits`, `commercialUnits`, `totalUnits`, `landSquareFeet`, `grossSquareFeet`, `yearBuilt`, `taxClassAtTimeOfSale`, `buildingClassAtTimeOfSale`, `salePrice` (USD paid), `currency`, `saleDate`, `sourceDataset`, `sourceUrl`, `fetchedAt`. `grossSquareFeet` is often 0 or null for condo and co-op units, so do not compute a price per square foot from those rows; a sale of several lots or a whole building shows one total price.
