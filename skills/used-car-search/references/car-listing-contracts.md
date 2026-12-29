# Car listing contracts

Exact inputs and outputs of the six car-listing Actors, read from their live Apify listings (input schema, dataset schema and full README) on 2026-12-17. Paths in this file are relative to the `used-car-search` skill folder; the other skills read it as `../used-car-search/references/car-listing-contracts.md`. Prices are only in `references/price-table.md`. Send only the fields listed here. Values marked "this plugin's choice" are the plugin's own defaults, not the Actor's.

Every Actor below reads public pages only: no login, no bidding or buying, no contact forms.

## `carfax-used-cars-scraper` (CARFAX, US)

Used-car listings near a US ZIP code, with trim, VIN, dealer, distance and the history signals CARFAX shows on the listing. US only.

Input (search by ZIP code, make and model):

```json
{ "zipCode": "10001", "make": "Toyota", "model": "RAV4", "maxResults": 20, "maxPages": 1 }
```

| Field | Notes |
|---|---|
| `zipCode` | 5-digit US ZIP code. Always send it (or `startUrls`): the behavior with neither is not documented. |
| `make`, `model` | free text (for example `Toyota`, `RAV4`); `model` is optional. How a misspelled name behaves is not documented. |
| `startUrls` | instead of the filters: CARFAX search URLs such as `https://www.carfax.com/Used-Toyota-Camry_w630` or vehicle pages `https://www.carfax.com/vehicle/<VIN>`. Only from the user or a CARFAX page they open. |
| `maxResults` | 1 to 500, Actor default 20. This plugin's choice: 20; 40 for a price check. |
| `maxPages` | 1 to 25, Actor default 1. A page holds up to 24 listings, so send 2 for 40 listings. |

There are no year, price, mileage, radius or sort inputs: filter the rows after the run. The radius CARFAX applies around the ZIP code is not documented; each row has `distanceMiles`.

Output fields: `listingId`, `vin`, `title`, `year`, `make`, `model`, `trim`, `price` (title "Price (USD)"; asking price in USD per the README; no currency field), `mileage` (miles), `exteriorColor`, `interiorColor`, `drivetrain`, `transmission`, `fuelType`, `engine`, `bodyStyle`, `oneOwner`, `accidentReported` (text such as `No Accident or Damage Reported`), `serviceHistoryCount`, `personalUse`, `dealerName`, `dealerCity`, `dealerState`, `dealerZip`, `distanceMiles`, `badge` (CARFAX value badge such as `GOOD` or `GREAT`), `imageUrl`, `listingUrl`, `sourceUrl`, `scrapedAt` (zone not documented; README examples end in `Z`). Every field can be null. `oneOwner` and `personalUse` are null, not false, when CARFAX shows no signal. Key-value record `OUTPUT`: status, counts, pages, blocked pages, stop reason, warnings.

Listings are dealer listings as far as documented; there is no private-seller flag. The history signals are listing signals, not a CARFAX history report.

## `carmax-scraper` (CarMax stores, US)

CarMax store inventory by URL. US only.

Input:

```json
{ "startUrls": [{ "url": "https://www.carmax.com/cars/honda/civic" }], "maxResults": 20, "maxPages": 1, "includeDetails": false }
```

| Field | Notes |
|---|---|
| `startUrls` | CarMax search or vehicle URLs: all cars `https://www.carmax.com/cars`, a make `https://www.carmax.com/cars/toyota`, a make and model `https://www.carmax.com/cars/honda/civic`, a vehicle `https://www.carmax.com/car/<stockNumber>`. Omitted, the Actor bills the nationwide all-cars page. Which query parameters (ZIP, price, year) CarMax URLs honor is not documented. |
| `maxResults` | 1 to 200, Actor default 25. This plugin's choice: 20. One cap for all URLs. |
| `maxPages` | 1 to 10, Actor default 3. Searches past the first 48 results did not load in the Actor's tests: split large searches by model. |
| `includeDetails` | always `false`. The default `true` opens every vehicle page (the README says 30 to 60 seconds each and no added field in tests). |

Output fields: `recordType` (`vehicle`), `url`, `stockNumber`, `vin`, `year`, `make`, `model` (model and trim text, for example `Civic Sport`), `price` ("Advertised numeric vehicle price in US dollars"), `mileage` (odometer miles), `location` (CarMax store, for example `CarMax Dulles (Sterling), VA`), `bodyType`, `fuelType` (usually null), `transmission`, `color`, `description`, `imageUrls`, `features`, `sourceUrl`, `scrapedAt` (UTC), `warnings`. Key-value record `OUTPUT`: outcome (including `BLOCKED`), counts, pages, warnings.

The make and model path segments are lowercase in every documented example; how multi-word or hyphenated models are written is not documented. If unsure, ask the user to open carmax.com, filter, and paste the URL.

## `cars-for-sale-scraper` (CarsForSale.com, US)

Dealer listings on CarsForSale.com, by URL only. Run it only with a CarsForSale.com URL the user gives: the codes in its search URLs (for example `C648118`, `B100024`) are not documented, so the plugin cannot build them.

Input:

```json
{ "startUrls": [{ "url": "https://www.carsforsale.com/honda-minivans-for-sale-C462615-B100024" }], "maxResults": 10, "maxPages": 1, "includeDetails": false }
```

| Field | Notes |
|---|---|
| `startUrls` | CarsForSale.com search or vehicle URLs (`https://www.carsforsale.com/vehicle/details/<listingId>`). Omitted, the Actor bills a Toyota search. |
| `maxResults` | 1 to 500, Actor default 25. This plugin's choice: 10. |
| `maxPages` | 1 to 20 per run, Actor default 3. |
| `includeDetails` | `false` (same price, much slower when true: at most ten pages a minute). |

Output fields: `url`, `listingId`, `title`, `year`, `make`, `model`, `trim`, `price`, `currency`, `mileage` (miles), `vin`, `stockNumber`, `bodyType`, `fuelType`, `transmission`, `engine`, `drivetrain`, `exteriorColor`, `interiorColor`, `description`, `dealerName`, `dealerPhone` (do not show), `location` (city and state), `imageUrls`, `features`, `sourceUrl`, `scrapedAt` (zone not documented). Key-value record `OUTPUT`.

## `autoscout24-scraper` (AutoScout24, Europe)

AutoScout24 listings by search URL, on the European AutoScout24 domains. The README names autoscout24.com, .de, .it, .fr, .be, .nl, .at, .es and .pl "and more"; Switzerland is not named (autoscout24.ch blocked a read-only check on 2026-12-17 and looks like a separate platform).

Input:

```json
{ "searchUrls": ["https://www.autoscout24.com/lst/volkswagen/golf?cy=D&fregfrom=2020&priceto=25000&kmto=100000"], "maxListings": 20, "scrapeDetailPages": true }
```

| Field | Notes |
|---|---|
| `searchUrls` | AutoScout24 search URLs (a list of strings, not objects). Omitted, the Actor bills BMW 3 Series on autoscout24.com. URL forms below. |
| `maxListings` | 1 to 500 across all URLs, Actor default 50. This plugin's choice: 20; 50 for a price check. |
| `scrapeDetailPages` | Actor default `true`: opens each listing for equipment, full description, all photos and exact location (the Actor's description also names VIN and seller contact, which the dataset schema does not list; never show any contact field). `false` returns only search-result data (price, title, year, mileage, location) and does not promise `sellerType`. This plugin's choice: `true` (same price per row), so dealer and private sellers can be told apart. |
| `maxRequestRetries` | 0 to 10, Actor default 3; leave it out. |

Search URL forms. The path and parameters below were checked on the AutoScout24 site itself with read-only requests on 2026-12-17 (the server applied each one and the result count changed). **Use autoscout24.com with `cy=` for every country**: it is the form in the Actor's own README, and the site check confirmed it. In the plugin's live test on 2026-12-17, a search on autoscout24.de (`/lst/volkswagen/golf?fregfrom=2020&priceto=25000&kmto=100000`) returned no listings from the Actor ("No listings found on page 1"), although the same search shows thousands on the site; the .com form has not yet been confirmed in a run either, so if a search returns nothing, say so and offer the AutoScout24 link for the user to open.

- Path: `https://www.autoscout24.com/lst/<make>/<model>`, lowercase with hyphens (for example `/lst/volkswagen/golf`, `/lst/bmw/3-series` as in the Actor's own default). If the user pastes a national-domain URL, it may return nothing (see above); on autoscout24.be the path also needs a language prefix (`/fr/lst/...` or `/nl/lst/...`).
- Country: autoscout24.com searches eight countries at once (`cy=D,A,B,E,F,I,L,NL`); always add one code to keep one country: `cy=D` (Germany), `A` (Austria), `B` (Belgium), `E` (Spain), `F` (France), `I` (Italy), `L` (Luxembourg) or `NL` (Netherlands). Never mix countries in one price check. (The national domains .de, .it, .fr, .nl, .at, .es and .be each search their own country, and .pl searches the same eight as .com.)
- `fregfrom`, `fregto`: first registration year from and to.
- `pricefrom`, `priceto`: price in EUR.
- `kmfrom`, `kmto`: mileage in km.
- `fuel`: `E` electric, `B` gasoline, `D` diesel, `2` electric/gasoline hybrid, `3` electric/diesel hybrid. **Use `fuel=E`**: the Actor's README shows `fueltype=E`, but the site ignored `fueltype` in the check.
- `zip` and `zipr`: postcode and radius in km (offered radii 10, 20, 50, 100, 150, 200, 250, 300, 400).
- `custtype`: `D` dealers only, `P` private sellers only.
- `sort` and `desc`: `sort=price&desc=0` returned the cheapest first in the check; `sort=age&desc=1` was accepted by the server, and reading it as "newest listings first" is inferred from the name, not confirmed. For a price check leave sort out, so the sample is not only the cheapest listings.
- `page`: the results page (`page=2` was accepted). A results page holds 20 listings, and the Actor does not document reading past the first page: for more than 20 listings, send the same search URL again with `&page=2`, `&page=3` and so on as extra entries in `searchUrls` (one run, one start fee, one shared cap).

Other filters (body type, transmission, condition) are chosen on the AutoScout24 site and the URL pasted; their parameter names were not confirmed.

Output fields: `listingId`, `title`, `make`, `model`, `price`, `currency` (EUR, GBP, CHF, USD or the site's value), `mileageKm`, `firstRegistration` (text: documented as `YYYY-MM` or `YYYY`, while the README example shows `03/2022`; a registration date, not the model year), `powerKw`, `powerHp`, `fuelType`, `transmission`, `bodyType`, `engineSizeCc`, `doors`, `seats`, `color`, `co2Emissions`, `fuelConsumptionCombined`, `previousOwners`, `equipment`, `description`, `location`, `sellerType` (Dealer, Private or the site's value), `dealerName`, `imageUrls`, `listingUrl`, `scrapedAt` (zone not stated), `searchQuery`. There is no VIN field and no trim field (trim is inside `title` or `model`). No key-value summary record is documented.

The default memory is 4 GB, so each run pays four start events; put several search URLs (or pages of one search) into one run rather than several runs.

## `trade-me-motors-scraper` (Trade Me Motors, New Zealand)

New Zealand cars on Trade Me, with built-in filters. Prices in NZD.

Input:

```json
{ "searchQueries": ["Toyota Corolla"], "make": "Toyota", "model": "Corolla", "minYear": 2018, "maxYear": 2021, "maxOdometer": 120000, "userRegionId": 100, "listedAs": "classifieds", "condition": "used", "sortOrder": "default", "includeDetails": true, "responseFormat": "concise", "maxResults": 20 }
```

| Field | Notes |
|---|---|
| `searchQueries` | free-text searches, one per line; they share one cap. Send at least one (or `listingIds`): with neither, the Actor bills a "Toyota Corolla" search. A make filter combined with a search for another brand returns nothing. |
| `listingIds` | Trade Me listing IDs or URLs such as `https://www.trademe.co.nz/a/motors/cars/listing/<id>`. |
| `make`, `model`, `bodyStyle`, `transmission` | text filters as Trade Me spells them. |
| `fuel` | keeps rows whose fuel value contains the text (for example `electric`, `hybrid`). |
| `minPrice`, `maxPrice` | NZD. |
| `minYear`, `maxYear` | model years. |
| `minOdometer`, `maxOdometer` | kilometers. |
| `userRegionId` | `100` is all of New Zealand; other region IDs are not documented, so use 100 and filter on `region`. |
| `sellerType` | `all` (default), `dealer`, `private`. |
| `listedAs` | `all` (default), `classifieds`, `auctions`. This plugin's choice: `classifieds` for asking prices. |
| `condition` | `all` (default), `new`, `used`. |
| `sortOrder` | `default`, `latest` (Actor default), `expiry`, `price-asc`, `price-desc`, `year-desc`, `odometer-asc`. The cap takes rows in this order; for a price check send `default` so the sample is not only the newest or cheapest listings. |
| `includeDetails` | Actor default `true`. |
| `responseFormat` | `concise` or `detailed` (Actor default). This plugin's choice: `concise` (smaller rows; `description` is null). |
| `maxResults` | 1 to 5,000 across all queries and IDs, Actor default 20. This plugin's choice: 20; 50 for a price check. |
| `environment` | never send it; `sandbox` returns test listings. |

Output fields used: `listingId`, `title`, `url`, `price` (buy-now price if any, otherwise start price), `priceDisplay`, `currency` (always NZD), `startPrice`, `buyNowPrice`, `maxBidAmount`, `year`, `make`, `model`, `modelDetail` (trim or variant), `bodyStyle`, `odometerKm`, `transmission`, `fuelType`, `engineSizeCc`, `exteriorColour`, `importHistory`, `isDealer`, `dealerName`, `sellerType` (`dealer` or `private`), `region`, `suburb`, `location`, `listingFormat`, `bidCount`, `hasReserve`, `isReserveMet`, `onRoadCostsIncluded`, `listedAt`, `endsAt`, `imageUrl`, `scrapedAt` (UTC), `warnings`. Never show `sellerName` (private sellers' member names) or `numberPlate`. The README says `wofExpires`, `registrationExpires`, `driveType`, `condition`, `cylinders` and `owners` carried no usable values in the runs it read. Key-value record `OUTPUT`: status, counts, estimated charge, warnings.

## `yallamotor-gcc-car-scraper` (YallaMotor, Gulf and Egypt)

Used and new car listings on YallaMotor's seven market sites, by URL.

| Market | Site | Currency |
|---|---|---|
| UAE | `uae.yallamotor.com` | AED |
| Saudi Arabia | `ksa.yallamotor.com` | SAR |
| Qatar | `qatar.yallamotor.com` | QAR |
| Kuwait | `kuwait.yallamotor.com` | KWD |
| Oman | `oman.yallamotor.com` | OMR |
| Bahrain | `bahrain.yallamotor.com` | BHD |
| Egypt | `egypt.yallamotor.com` | EGP |

Input:

```json
{ "startUrls": [{ "url": "https://uae.yallamotor.com/used-cars/dubai/toyota/land-cruiser" }], "maxResults": 20, "maxPages": 1, "includeDetails": false }
```

| Field | Notes |
|---|---|
| `startUrls` | YallaMotor URLs on a market subdomain. Documented forms: `/used-cars`, `/used-cars/<city>`, `/used-cars/<make>`, `/used-cars/<city>/<make>`, `/used-cars/<city>/<make>/<model>` (for example `https://uae.yallamotor.com/used-cars/dubai/toyota/land-cruiser`); new cars `/used-cars/cn_new`; single listings. `/en/` and `/ar/` pages are accepted. Body type can be in the path, but its form is not documented. Omitted, the Actor bills UAE used cars. |
| `maxResults` | 1 to 500 across all URLs, Actor default 20. This plugin's choice: 20; 50 for a price check. |
| `maxPages` | 1 to 25 per URL, Actor default 3; about 22 listings a page. Send 1 for 20 listings, 3 for 50. |
| `includeDetails` | Actor default `false`; search results already have price, mileage, year, make, model, trim, specs, city and seller type. Leave it `false`. |

There are no year, price or mileage filters: filter the rows after the run.

Output fields: `listingId`, `title`, `url`, `market`, `condition` (`used`, `new` or `certified`), `price` (null when the seller hides it), `priceText`, `currency`, `year`, `make`, `model`, `trim`, `mileageKm`, `transmission`, `bodyType`, `fuelType`, `exteriorColor`, `cylinders`, `engineCc`, `doors`, `seats`, `regionalSpec` (for example GCC Specs, American Specs), `location` (city), `sellerType` (`dealer` or `private`), `sellerName` (dealership name; null for private sellers), `description`, `imageUrls`, `isFeatured`, `isCertified`, `listedDate`, `dataSource`, `sourceUrl`, `scrapedAt` (zone not documented), `warning`. No VIN. Key-value record `OUTPUT`: status (`DATA`, `EMPTY`, `BLOCKED`, `REJECTED`, `FAILED`), counts, stop reason, warnings. The README notes that prices are asking prices, not sale prices or valuations, and that the default timeout is 300 seconds.

`regionalSpec` matters for comparisons: keep GCC-spec and imported-spec cars apart when the rows show it.
