# Auction contracts

Exact inputs and outputs of the three car-auction Actors, read from their live Apify listings (input schema, dataset schema and full README) on 2026-12-17. Paths in this file are relative to the `car-auctions` skill folder. Prices are only in `../used-car-search/references/price-table.md`; the kinds of price and people rules are in `../used-car-search/references/market-rules.md`. Send only the fields listed here. Values marked "this plugin's choice" are the plugin's own defaults.

All three read public pages only. None can bid, register, watch a lot or sign in, and the plugin never tries.

## `cars-and-bids-scraper` (Cars & Bids)

Cars & Bids auctions, live and finished, by search, past-auctions or auction URL. The one source here with searchable finished results. Key-value record `SUMMARY`: counts, stop reason, warnings.

Input:

```json
{ "startUrls": [{ "url": "https://carsandbids.com/search?q=porsche%20911" }], "maxResults": 20, "maxPages": 1, "includeDetails": true }
```

| Field | Notes |
|---|---|
| `startUrls` | Cars & Bids URLs: a keyword search `https://carsandbids.com/search?q=<make>%20<model>` (this plugin's default; it returned matching auctions in the live test on 2026-12-17), a make `https://carsandbids.com/search/<make>`, a make and model `https://carsandbids.com/search/<make>/<model>` only with the site's own model slug (in the test the Actor rejected `/search/porsche/911` with "model slug does not exist" and returned nothing), the past-auctions page `https://carsandbids.com/past-auctions/` (filters chosen on the site are kept in the URL), the live-auctions page, or one auction `https://carsandbids.com/auctions/<id>/<slug>`. A separate field `searchUrls` takes the same kinds of URL as plain strings; use `startUrls` only. Omitted, the Actor bills a Honda search of 50 auctions. |
| `maxResults` | 1 to 500 across all URLs, Actor default 50. This plugin's choice: 20. |
| `maxPages` | 1 to 50 for the whole run, Actor default 5. A search page holds about 30 auctions and a past-auctions page about 50, so send 1 for 20 auctions. |
| `includeDetails` | Actor default `true`; keep it. With `false` the rows are not charged but carry no price, mileage or VIN. |

Output fields: `auctionId`, `title`, `subtitle`, `url`, `status` (live or ended, as the site shows it), `price` (the current bid while live; the final amount when ended), `priceText` (with `$`; there is no currency field, and the README treats it as USD), `year`, `make`, `model` (the site's model name, for example `G Series/930 911`), `mileage` (miles), `vin`, `location` (city, state and ZIP of the car: show city and state only), `engine`, `drivetrain`, `transmission`, `bodyStyle`, `exteriorColor`, `interiorColor`, `seller` (the seller's username: never show it), `bidCount`, `viewCount`, `watchingCount`, `reserveStatus` ("No Reserve" or empty), `description` (the seller's text: summarize, never copy), `imageUrls`, `sourceUrl`, `scrapedAt` (UTC), `warning`.

What the contract does not say: the auction end date (there is no end-date field); whether an ended auction that missed its reserve is told apart from a sale. So a finished row's `price` is labelled "final bid (sale not confirmed)" unless `status` or `title` says sold. Search pages mix live and finished auctions: separate them by `status` before any summary.

## `bring-a-trailer-auctions-scraper` (Bring a Trailer)

Bring a Trailer's live auctions, and any BaT listing page the user pastes (live or finished). It cannot search BaT's finished-auction archive.

Input for live auctions:

```json
{ "searchQuery": "porsche 911", "maxResults": 10, "includeDetails": false, "sortBy": "endingSoonest" }
```

Input for pasted listings:

```json
{ "listingUrls": [{ "url": "https://bringatrailer.com/listing/<slug>/" }], "maxResults": 1 }
```

| Field | Notes |
|---|---|
| `listingUrls` | up to 100 BaT listing pages as objects `{ "url": "https://bringatrailer.com/listing/<slug>/" }`, live or finished. One row each; pasted listings are always read in detail. Send `maxResults` equal to the number of URLs. Whether the live page is also read when this field is filled is not documented: leave out `searchQuery`, and drop rows whose `url` is not one of the pasted links. |
| `searchQuery` | words matched against the live-auction page only (title and excerpt). It does not search finished auctions. |
| `maxResults` | 1 to 100, shared by the live page and pasted listings, Actor default 10. This plugin's choice: 10 for the live page; the number of URLs for pasted listings. |
| `includeDetails` | Actor default `false`. `true` opens each live-page listing for `make`, `model`, origin, bid count, status and product data; not needed for pasted listings. This plugin's choice: `false`. |
| `noReserveOnly` | `true` keeps only no-reserve auctions. |
| `sortBy` | `endingSoonest` (Actor default), `endingLatest`, `bidHighest`, `bidLowest`. |

Output fields: `listingId`, `url`, `title`, `auctionStatus` (`live`, `sold`, `unsold`, `ended` or `unknown`; in the live test a pasted finished listing came back `ended`, so a finished row is often neither `sold` nor `unsold`), `isLive`, `currentBid` (the current bid while live; the final bid once ended: for `unsold` it is the high bid, not a sale), `currentBidFormatted`, `currency`, `endsAt` (UTC), `year` (text, for example `"1967"`), `make` and `model` (with details only), `origin`, `categories`, `country`, `countryCode`, `location` (the seller's approximate coordinates: never show them), `locationLabel` (the seller's location as shown: show only the city or region and country), `noReserve`, `premium`, `repeatListing`, `bidCount`, `thumbnailUrl`, `excerpt` (seller-written: summarize, never copy), `vehicle`, `scrapedAt` (UTC), `warnings`. There is no mileage or VIN field; mileage may appear in `title` or `excerpt`, and is then quoted as "per the listing title".

## `copart-public-search-scraper` (Copart)

Copart lots by keyword: salvage, clean-title and other vehicles in current auctions, with damage, Copart's estimated retail value, yard and sale date. No sold prices.

Input:

```json
{ "startUrls": [{ "url": "https://www.copart.com/lotSearchResults?free=true&query=toyota%20camry" }], "maxResults": 20 }
```

| Field | Notes |
|---|---|
| `startUrls` | Copart search URLs `https://www.copart.com/lotSearchResults?free=true&query=<keywords>` (URL-encoded), the featured vehicle finder, or a lot page `https://www.copart.com/lot/<lotNumber>`. Only the keyword of a search URL is applied: year, damage, location and other filters chosen on the site are ignored, so filter the rows after the run. The keyword match is loose: in the live test a `toyota camry` search returned a 1995 Toyota Chase with make `OTHER` first, so drop rows whose make and model do not match before counting or summarizing. Omitted, the Actor bills the featured vehicle finder. |
| `maxResults` | 1 to 200 across all URLs, Actor default 25. This plugin's choice: 20. |
| `maxRequestRetries` | leave it out. |

Output fields: `lotNumber`, `lotUrl`, `year`, `make`, `model`, `vin` (masked by Copart), `currentBid` (USD per the README; `0` means no bid yet: say "no bid yet", never a price of 0), `estimatedRetailValue` (Copart's estimate, not a sale price), `primaryDamage`, `saleDate`, `location` (yard), `imageUrls`, `searchUrl`, `scrapedAt` (zone not documented). There is no mileage, title type, secondary damage, run-and-drive status or final sale price.

The plugin never says a lot can be bought by the user. Link to the lot and let the user check Copart's bidding conditions on Copart.
