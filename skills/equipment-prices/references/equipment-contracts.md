# Equipment contracts

Exact inputs and outputs of the seven heavy-equipment and machinery Actors, read from their live Apify listings (input schema, dataset schema and full README) on 2026-12-17. Paths in this file are relative to the `equipment-prices` skill folder. Prices are only in `../used-car-search/references/price-table.md`; the kinds of price and people rules are in `../used-car-search/references/market-rules.md`. Send only the fields listed here. Values marked "this plugin's choice" are the plugin's own defaults.

None of these Actors has make, model, year, hours or price input fields except through the site's own URL (Machineseeker also takes keywords). When the plugin cannot build a URL from the forms below, ask the user to filter on the site in their browser and paste the result URL. All of them read public pages only: no login, bidding, contact forms or payment.

## `rock-and-dirt-scraper` (Rock & Dirt, US dealers)

Dealer listings of construction equipment, trucks, trailers, attachments, parts and dismantled machines in the United States, with price history.

Input:

```json
{ "startUrls": [{ "url": "https://www.rockanddirt.com/search/excavators?category=Excavators" }], "maxResults": 20, "maxPages": 1, "includeDetails": true, "includeSellerContact": false }
```

| Field | Notes |
|---|---|
| `startUrls` | 1 to 20 Rock & Dirt search URLs (`https://www.rockanddirt.com/search/<category>?category=<Category>`, as in the Actor's own example) or listing URLs (`https://www.rockanddirt.com/listings/<slug>-<id>`). Filters for make, model or state are applied on the site and the URL pasted; their parameter names are not documented, and the site blocked a read-only check on 2026-12-17. Omitted, the Actor bills an excavator search. |
| `maxResults` | 1 to 1,000 across all URLs, Actor default 20. This plugin's choice: 20; 40 for a price check. |
| `maxPages` | 1 to 100 per search URL, Actor default 3; listings per page are not documented. This plugin's choice: 1 for 20 listings, 3 for 40. |
| `includeDetails` | Actor default `true`: full description, specifications, price history, dealer website and exact location. Keep it. |
| `includeSellerContact` | **always `false`** (the Actor default). `true` adds dealer phone and email. |
| `maxConcurrency` | leave it out. |

Output fields: `listingId`, `title`, `listingUrl`, `sourceUrl`, `type` (Equipment, Trucks, Trailers, Attachments, Parts or Dismantled), `category`, `equipmentClass`, `year`, `make`, `model`, `price` (asking price; null for "call for price"), `currency` (ISO code), `priceDisclaimer`, `priceHistory` (earlier asking prices with change dates; empty when unchanged), `condition`, `hoursUsed` (operating hours), `mileage` (trucks; unit not documented), `stockNumber`, `serialNumber`, `vin`, `description`, `specifications`, `city`, `region` (state), `country`, `postalCode`, `location`, `latitude`, `longitude`, `sellerName` (dealership name), `sellerType`, `sellerWebsite`, `sellerUrl`, `sellerPhone` and `sellerEmail` (null with contact off), `imageUrls`, `thumbnailUrl`, `youtubeUrl`, `auctionUrl`, `isAuction`, `createdAt`, `updatedAt`, `scrapedAt` (ISO 8601; examples end in `Z`). Key-value records `SUMMARY` and `OUTPUT`: status (`SUCCEEDED`, `PARTIAL`, `EMPTY`, `BLOCKED`, `FAILED`, `REJECTED`), counts, warnings.

Notes: the default run timeout is 300 seconds (about 39 seconds for 10 listings with details). Rock & Dirt answers some requests with a verification page; the Actor retries and lists pages that stayed blocked in its warnings (4 of 29 public runs in the 30 days to 2026-12-17 failed). A fully blocked run pays the start fee only. `priceHistory` shows how an asking price moved, which is useful context, not a sale.

## `machinery-trader-scraper` (Machinery Trader, US dealers)

Equipment for sale from dealers on Machinery Trader, by category, search or listing URL.

Input:

```json
{ "startUrls": [{ "url": "https://www.machinerytrader.com/listings/for-sale/mini-excavators/1033" }], "maxResults": 20, "maxPages": 1, "includeDetails": false }
```

| Field | Notes |
|---|---|
| `startUrls` | Machinery Trader URLs: a category `https://www.machinerytrader.com/listings/for-sale/<category>/<id>` (the Actor documents `excavators/1031` and `mini-excavators/1033`), a search result URL the user filtered by brand or location on the site, or a listing `https://www.machinerytrader.com/listing/for-sale/<id>/<slug>`. Other category IDs are not documented; the site blocked a read-only check on 2026-12-17. Omitted, the Actor bills the excavators category. Off-site URLs are skipped with a warning. |
| `maxResults` | 1 to 1,000, Actor default 50. This plugin's choice: 20. Duplicates are not charged. |
| `maxPages` | 1 to 100 **in total across all URLs**, Actor default 5. |
| `includeDetails` | Actor default `false` (result pages already have price, hours, location, dealer, serial and stock numbers; details add specifications and photos, at about 20 pages a minute). Keep `false`. |
| `maxConcurrency` | leave it out. |

Output fields: `listingId`, `url`, `title`, `year`, `manufacturer`, `model`, `category`, `listingType` (the listing tier, such as Premium Listing; not a sale type), `condition` (often empty), `price` (asking price), `priceText` (for example `USD $49,000`), `currency`, `location` (city and state), `sellerName` (dealer), `sellerPhone` (dealer business phone, always returned: never show it), `stockNumber`, `serialNumber`, `hours` (meter hours), `description`, `specifications`, `imageUrls` (with details only), `sourcePageUrl`, `scrapedAt` (UTC). There is no country field. Key-value record `OUTPUT`: status, counts, blocked and failed requests, stop reason, warnings. For-sale listings only: no parts or auction results.

## `machineryzone-scraper` (MachineryZone, Europe)

Construction, agricultural and handling machines on MachineryZone, the European marketplace, with price in the listing's currency, hours, weight and country.

Input:

```json
{ "startUrls": [{ "url": "https://www.machineryzone.com/used/1/mini-excavator.html" }], "maxResults": 20, "maxPagesPerUrl": 2, "scrapeDetails": true, "includeImages": false }
```

| Field | Notes |
|---|---|
| `startUrls` | MachineryZone URLs: a category such as `https://www.machineryzone.com/used/1/mini-excavator.html`, brand or model pages, or a listing `https://www.machineryzone.com/used/<category>/<id>/<slug>.html`. Other URL forms are chosen on the site and pasted; the site blocked a read-only check on 2026-12-17. Omitted, the Actor bills the mini-excavator category. |
| `maxResults` | 1 to 1,000 across all URLs, **Actor default 5**. This plugin's choice: 20. |
| `maxPagesPerUrl` | 1 to 50, Actor default 5; listings per page are not documented. |
| `scrapeDetails` | Actor default `true`: model, condition, the price in its original currency, seller business details and photos. Keep it. |
| `includeImages` | Actor default `true`. This plugin's choice: `false` (smaller rows). |
| `maxConcurrency` | leave it out. |

Output fields: `listingId`, `title`, `listingUrl`, `condition` (`new` or `used`, inferred), `category`, `make`, `model`, `year`, `hours`, `weightTonnes`, `price` (null for "price on request"), `priceCurrency` (ISO code), `priceText` (as printed; **can be in another currency than `price`**), `adType` (`sale`, `auction`, `rental` or `wanted`), `availability`, `location`, `country`, `region`, `latitude`, `longitude` (approximate, usually null), `sellerName`, `sellerType`, `businessLicenseNumber`, `sellerProfileUrl`, `description` (in the seller's language), `imageUrls`, `sourceSearchUrl`, `scrapedAt` (UTC). No serial number and no phone numbers (the Actor never opens contact forms or reveals hidden numbers).

Notes: the default memory is 2 GB, so each run pays two start events (USD 0.10 in all); put several URLs in one run. Keep only `adType` `sale` for asking prices. Show `sellerName` only when the row has `sellerProfileUrl` or `businessLicenseNumber` (a professional seller).

## `machineseeker-scraper` (Machineseeker, industrial machinery)

Used and new industrial and workshop machinery (CNC machines, lathes, presses, forklifts and more) from sellers worldwide on Machineseeker. The only equipment Actor here with a keyword search.

Input:

```json
{ "searchQueries": ["Haas VF-2"], "maxResults": 20, "maxPages": 1, "includeDetails": true }
```

| Field | Notes |
|---|---|
| `searchQueries` | up to 20 keywords, one per entry: machine type, maker or model (for example `CNC lathe`, `Haas`, `forklift`). Send this or `startUrls`: with neither, the Actor bills a "CNC lathe" search. |
| `startUrls` | up to 50 Machineseeker URLs. Forms confirmed on the site on 2026-12-17: keyword search `https://www.machineseeker.com/main/search/index?search-word=<keywords>`, category `https://www.machineseeker.com/<Category-Slug>/ci-<id>` (for example `/Lathes/ci-43`), listing `https://www.machineseeker.com/<maker>-<model>/i-<id>`. Other domains are ignored with a warning. |
| `maxResults` | 1 to 1,000, Actor default 50. This plugin's choice: 20. |
| `maxPages` | 1 to 100 **in total across all inputs**, Actor default 5; about 25 listings a page. With several queries, raise it or later queries may get nothing. |
| `includeDetails` | Actor default `true` (manufacturer, model, year, specifications, description). Same price either way. Keep it. |
| `maxConcurrency` | leave it out. |

Output fields: `listingId`, `url`, `title`, `machineType`, `manufacturer`, `model` (as entered by the seller), `price`, `currency`, `priceText` (all three null when the listing shows no price, as in the live test: say "no price shown"), `listingType` (`Listing` or `Auction`), `condition`, `year`, `location`, `country`, `description`, `specifications`, `imageUrls`, `sourcePageUrl`, `scrapedAt` (zone not documented). No hours, serial number or seller fields. Auction rows show an auction price, not an asking price: keep them apart. The README was last verified on 2026-10-27, like IronPlanet's and AuctionTime's; the other equipment READMEs on 2026-12-11.

## `iron-planet-scraper` (IronPlanet auctions)

Items in IronPlanet's online equipment auctions, from search, category, auction or item pages on ironplanet.com, .ca, .co.uk and .com.au. Current listings with the price shown at the time; no sold or hammer prices.

Input:

```json
{ "startUrls": [{ "url": "https://www.ironplanet.com/jsp/s/auction.ips?fp=D&l2=USA&msg=0&sm=0&sort=ad%20asc&c=3" }], "maxResults": 10 }
```

| Field | Notes |
|---|---|
| `startUrls` | 1 to 10 IronPlanet URLs. **Only the listings on each page are read; later result pages are not opened**, so add URLs for more rows. Never login, bidding or account URLs. Omitted, the Actor bills the US auction search at 25 listings. |
| `maxResults` | 1 to 200 for the run, Actor default 25. This plugin's choice: 10. |
| `maxRequestRetries` | leave it out. |

URL forms seen on the site on 2026-12-17 (as links on the auction page, not run through the Actor): the auction search `https://www.ironplanet.com/jsp/s/auction.ips?fp=D&l2=USA&msg=0&sm=0&sort=ad%20asc` (the Actor's default; `l2` is the country), with `c=<category ID>` (for example `3` excavators, `4` wheel loaders, `1` crawler dozers, `29` skid steer loaders, `2269` compact track loaders, `1864` telehandlers, `4006` articulated dump trucks, `1924` agricultural tractors), `m=<manufacturer>` and `yr=<year from>`. There is no keyword parameter in a URL (IronPlanet's keyword search is a form). The check was redirected to ironplanet.com.au by location; whether the Actor's runs are redirected the same way is not documented.

Output fields: `listingId`, `listingUrl`, `title`, `category`, `auctionDate` (text as shown, for example `Sealed Auction`), `price` and `priceDisplay` (the price displayed when the page was read; the currency is only in `priceDisplay`; before bidding opens `price` is null and `priceDisplay` reads for example `Coming Soon`: say "no price shown yet"), `year`, `make`, `model` (usually null on search pages: use `title`), `seller` (usually null; content not documented: never show it), `hours`, `location`, `imageUrls`, `sourceUrl`, `scrapedAt` (UTC). No VIN, serial number, structured end time or currency field.

## `auctiontime-scraper` (AuctionTime auctions)

Upcoming online auctions of farm, construction, truck and trailer equipment on AuctionTime, with the current bid and sale end. No sold results.

Input:

```json
{ "searchUrls": [{ "url": "https://www.auctiontime.com/listings/upcoming-auctions/construction-equipment/4" }], "maxItems": 10, "enrichDetails": true, "maxDetailPages": 10 }
```

| Field | Notes |
|---|---|
| `searchUrls` | up to 10 AuctionTime search, category or listing URLs (documented: `https://www.auctiontime.com/listings/upcoming-auctions/construction-equipment/4`, `.../tractors/1100`). Keyword, manufacturer or state filters are applied on auctiontime.com and the URL pasted; older `searchQuery`, `category`, `manufacturer` and `state` inputs are ignored. **Each URL gives only its first results page** (about 25 to 30 listings). The site blocked a read-only check on 2026-12-17. Omitted, the Actor bills the tractors category at 25 listings. |
| `maxItems` | 1 to 500, Actor default 25. This plugin's choice: 10. |
| `enrichDetails` | Actor default `true`: opens each listing for the current bid, sale end, specifications and seller contact data. Keep it (bid and sale end come from it), and never show the seller fields. |
| `maxDetailPages` | 0 to 500, Actor default 10. Rows past this number have no bid or sale end; send the same number as `maxItems`. |

Output fields: `listingId`, `listingUrl`, `title`, `category`, `auctionDate` (sale end; format not documented), `price` (the current bid), `priceDisplay`, `year`, `make` and `model` (always null: use `title`), `hours`, `location` (as printed, for example `-Pipestone, Minnesota 56164` in the live test: show the city and state only), `seller` (content not documented: never show it), `imageUrls`, `sourceUrl`, `scrapedAt` (format not documented). In the live test `priceDisplay` read `Current Bid: USD $100.00`. Key-value record `SUMMARY` with warnings.

Notes: the start fee is about USD 0.087 a run, so one-row runs cost about USD 0.14. One failed and one timed-out public run in the 30 days to 2026-12-17.

## `caterpillar-catalog-scraper` (Cat.com specifications)

Specifications, standard and optional equipment, and brochure links for current new Caterpillar machines, from cat.com product pages. No prices, used machines, rentals or parts.

Input:

```json
{ "startUrls": [{ "url": "https://www.cat.com/en_US/products/new/equipment/dozers/medium-dozers/102647.html" }], "maxResults": 3, "includeSpecifications": true, "includeEquipment": false, "includeDownloads": false }
```

| Field | Notes |
|---|---|
| `startUrls` | **required**: cat.com product detail pages, `https://www.cat.com/en_US/products/new/equipment/<family>/<subfamily>/<productId>.html`. Category pages, the Parts Store, used, rental and login pages are rejected. The plugin cannot guess the product ID: ask the user to open the model page on cat.com and paste its URL. |
| `maxResults` | 1 to 500, Actor default 20 (the Actor's run options also set `maxItems` 20). This plugin's choice: the number of URLs sent. |
| `includeSpecifications` | Actor default `true`: key specifications and grouped specification tables. Keep it. |
| `includeEquipment` | Actor default `true`: standard and optional equipment lists. This plugin's choice: `false` unless asked. |
| `includeDownloads` | Actor default `true`: brochure and PDF links. This plugin's choice: `false` unless asked. |

Output fields: `productId`, `model`, `title`, `category`, `subcategory` (from the URL path), `description`, `keySpecifications` (list of `{name, value}`, values as text with units), `specificationGroups`, `standardEquipment`, `optionalEquipment` (each list starts with Cat's "may vary" note), `images`, `downloads`, `sourceUrl`, `scrapedAt` (UTC).

Notes: one page at a time in a browser, about 49 seconds a page; the default timeout fits about 12 pages. The start fee (USD 0.05) equals one product, so one model costs about USD 0.10. Specifications are Cat's published figures for current models in that region; older or used machines may differ.
