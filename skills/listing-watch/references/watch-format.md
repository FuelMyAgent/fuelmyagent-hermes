# Watch format

The saved-watch file and the watch report layout. Paths in this file are relative to the `listing-watch` skill folder. Inputs come from `../used-car-search/references/car-listing-contracts.md`, `../car-auctions/references/auction-contracts.md`, `../equipment-prices/references/equipment-contracts.md` and `../salvage-yard-search/references/row52-contract.md`; costs from `../used-car-search/references/price-table.md`.

## Saved watch file

One JSON file per watch, in the user's working folder: `vehicle-watch-<name>.json` (`<name>` lowercase with hyphens, for example `rav4-hybrid-nyc`). In a chat app without a working folder, give the user the file to download and ask them to attach it next time.

```json
{
  "name": "rav4-hybrid-nyc",
  "description": "2020-2022 Toyota RAV4 Hybrid under USD 30,000 and 60,000 miles near 10001",
  "createdOn": "2026-12-17",
  "runs": [
    {"actor": "carfax-used-cars-scraper", "input": {"zipCode": "10001", "make": "Toyota", "model": "RAV4 Hybrid", "maxResults": 20, "maxPages": 1}},
    {"actor": "carmax-scraper", "input": {"startUrls": [{"url": "https://www.carmax.com/cars/toyota/rav4-hybrid"}], "maxResults": 20, "maxPages": 1, "includeDetails": false}}
  ],
  "filters": {"yearFrom": 2020, "yearTo": 2022, "maxPrice": 30000, "currency": "USD", "maxMileage": 60000, "mileageUnit": "mi"},
  "approvedBudgetPerRunUsd": 0.51,
  "lastRunOn": "2026-12-17",
  "lastRunCounts": {"carfax-used-cars-scraper": 20, "carmax-scraper": 14},
  "seen": {
    "carfax-used-cars-scraper:12345678": {"firstSeen": "2026-12-17", "lastSeen": "2026-12-17", "car": "2021 Toyota RAV4 Hybrid XLE", "price": 28995, "currency": "USD", "mileage": 31250, "status": null, "dealer": "Example Toyota", "url": "https://www.carfax.com/vehicle/..."}
  },
  "history": [{"date": "2026-12-17", "returned": 34, "matching": 21, "new": 21, "estimatedCostUsd": 0.45}]
}
```

- `runs`: the exact Actor inputs, so every re-run asks the same question. Always include the search field and the cap. Where the source can sort by newest, use it, so new listings come first and are not cut off by the cap: Trade Me `sortOrder: "latest"`, AutoScout24 `sort=age&desc=1` in the URL, Row52 `sort: "dateadded"` with `sortDirection: "desc"`, Bring a Trailer `sortBy: "endingSoonest"` for live auctions. CARFAX, CarMax, YallaMotor, Cars & Bids, Copart and the equipment sites have no documented sort input: the cap applies in the site's own order.
- `filters`: applied to the rows after each run, the same way every time (year, price with its currency, mileage with its unit, hours, condition).
- `lastRunCounts`: rows returned per Actor on the last run, to know whether a search was complete (fewer rows than the cap) or cut off by the cap.
- `seen`: key `<actor>:<id>`, where the id is `listingId` (CARFAX, Cars For Sale, AutoScout24, Trade Me, YallaMotor, Rock & Dirt, Machinery Trader, MachineryZone, Machineseeker, IronPlanet, AuctionTime), `stockNumber` (CarMax), `auctionId` (Cars & Bids), `listingId` or `url` (Bring a Trailer), `lotNumber` (Copart), `id` (Row52), or the listing URL when a row has none. Keep only the fields shown: no seller names other than a dealer's business name, no phones, emails, number plates or descriptions. Drop entries not seen for 90 days.
- `status`: for auctions, the row's status (Cars & Bids `status`, Bring a Trailer `auctionStatus`) and current bid in `price`; null for listings.
- `approvedBudgetPerRunUsd`: the amount the user approved for one re-run. Re-runs above it need a new yes.

## What counts as a change

- **New**: a key not in `seen` that passes the filters.
- **Price change**: a key in `seen` whose price differs (same currency). Show old and new and the difference.
- **Mileage or hours change**: show it; a large jump can mean a different car relisted under the same ID.
- **Auction update**: status changed (for example live to sold or unsold) or the bid changed. Label kinds as `../used-car-search/references/market-rules.md` says: "sold for", "high bid, not sold", "final bid (sale not confirmed)".
- **Not in this run's results**: only when **both** this run and the last run of that Actor returned fewer rows than the cap (so both searches were complete) and the Actor did not fail. Say "not in this run's results", never "sold": a listing can disappear because it sold, was withdrawn, or moved outside the search. When either run hit the cap, do not report missing listings.

## Watch report layout

```
## Watch: <description> (<date>)

<n> new · <p> price changes · <a> auction updates since <lastRunOn> · searched <sources>

### New
| Source | Vehicle or machine | Price | Kind | Mileage or hours | Seller | Location | Link |

### Price changes
<vehicle, source: was X, now Y (difference), first seen <date>>

### Auction updates
<vehicle, source: status and bid or result, with its label>

### Not in this run's results
<only when both runs were complete; vehicle, last price, first seen>

Fetched <time and zone>. Prices are listing snapshots, not offers or valuations.
Apify cost: about USD X for this run, billed to your Apify account. Saved watch: vehicle-watch-<name>.json
```

When the report is saved as a file, name it `vehicle-watch-<name>-<YYYY-MM-DD>.md` in the same folder.
