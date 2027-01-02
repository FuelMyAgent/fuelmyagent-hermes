# Listing Actor contracts

Inputs and outputs of the listing Actors, read from each Actor's live input schema, dataset schema and listing on 2026-12-17. No run of these Actors went through the plugin before release, so treat the first run of each source in a conversation as a check: read its `warnings` and compare the rows with what was asked. Prices are in `references/price-table.md` (paths in this file are relative to the `property-search` skill folder).

All Actors belong to Apify user `muhammadafzal`. On the **property-research** MCP server the tool name is the Actor ID with `/` replaced by `--`, for example `muhammadafzal--compass-scraper`. Some apps add a server prefix, turn hyphens into underscores, or shorten a long name and add a suffix: match on the start of the slug. Each tool returns the run (`runId`, `status`, `storages.datasets.default.id`, `storages.keyValueStores.default.id`), not the rows. If a tool response already includes dataset items, use them; otherwise fetch them with `get-dataset-items`.

Run options (`memory`, `timeout`, `maxTotalChargeUsd`) go in the tool's `callOptions`, never inside `input`. Send only the input fields listed here. Every Actor handles its own network routing, so nothing else is needed.

## Shared rules

- Always send the result cap (`maxResults`, `maxItems`, `maxListings` or `maxResultsPerType`) set to what the user asked for, and always send the place. Defaults are billed (see "Defaults that cost money" in `references/price-table.md`).
- Prices in the rows are asking prices or rents unless the row says sold. Keep each row's currency and rent period; never mix them in one column without converting and saying so.
- Agent and agency contacts in listings are business contacts published by the agent. Show them as the listing gives them.
- Few of these Actors document a key-value summary record. When fewer rows come back than requested, read the rows' `warnings` arrays and the run's status message; where an Actor names a record, read it.

---

## Compass, United States: `compass-scraper`

Compass.com listings for sale (active, coming soon, under contract), for rent and sold (closing price), read from each listing's own page. Best in the metro areas where Compass operates; "New York, NY" covers the five boroughs.

Input:
```json
{"locations": ["Austin, TX"], "listingType": "for-sale", "maxResults": 20}
```
- `locations`: array of "City, ST" strings, split evenly with `maxResults` across them. Without `locations` and `startUrls` the Actor searches Boston, MA.
- `listingType`: `for-sale` (default), `for-rent` or `sold`. Applies to `locations` only.
- `startUrls`: optional Compass listing pages (`https://www.compass.com/homedetails/...`) or search pages (`/homes-for-sale/austin-tx/`, `/for-rent/miami-fl/`, `/homes-for-sale/boston-ma/sold/`), as `[{"url": "..."}]`. A search URL sets its own listing type; price, bedroom and other filters in the URL are not applied, so filter the rows afterwards.
- `maxResults`: 1 to 1,000, **default 1**. Always send it.

Timing: each listing page is rendered. The Actor documents about 12 to 15 for-sale listings a minute, slower for rentals and sold homes, and says to raise the run timeout above 300 seconds for more than about 50 listings. This plugin's rule of thumb, derived from that rate: `callOptions.timeout` of 120 plus 6 seconds per for-sale listing, 120 plus 10 seconds per rental or sold home (for example 240 for 20 for-sale listings, 620 for 50 sold homes).

Dataset row: `listingId`, `listingUrl`, `status` (New, Active, Price Changed, Under Agreement, Sold), `listingType`, `price` (asking price, monthly rent or closing price), `priceText`, `currency` (null when not published; Compass is USD), `bedrooms`, `bathrooms`, `livingAreaSqFt`, `lotSizeSqFt`, `propertyType`, `address`, `city`, `state`, `postalCode`, `neighborhood`, `latitude`, `longitude`, `description`, `imageUrls[]`, `agentName`, `agentPhone`, `brokerage`, `mlsId`, `listedAt` (YYYY-MM-DD), `sourceUrl`, `searchUrl`, `scrapedAt`, `warnings[]`. No agent email.

---

## HAR.com, Texas: `har-texas-real-estate-scraper`

HAR.com (Houston Association of Realtors) listings for sale in Texas, strongest in the Houston region: active and coming-soon homes with MLS number, tax, HOA fee and days on market. No rentals and no sold homes.

Input:
```json
{"city": "Houston", "zipCode": "77008", "minPrice": 250000, "maxPrice": 450000, "minBedrooms": 3, "propertyType": "Single-Family", "maxResults": 20}
```
- `city`: Texas city (Houston, Katy, Sugar Land, Boerne). `zipCode`: 5 digits; with `city` it narrows the search, alone it is a ZIP search. With neither (and no `startUrls`) the Actor searches Houston.
- `startUrls`: HAR search pages only, such as `https://www.har.com/houston/realestate/for_sale` or `https://www.har.com/zipcode_77002/realestate/for_sale` (up to 20; single-listing pages are refused). Takes precedence over `city`.
- `minPrice`, `maxPrice` (USD), `minBedrooms` (0 to 20), `propertyType`: `Any` (default), `Single-Family`, `Townhouse/Condo`, `Mid/Hi-Rise Condo`, `Multi-Family`, `Land`, `Country Homes/Acreage`. Filters are applied by the Actor.
- `maxResults`: 1 to 500 (default 20). One search page holds up to 120 listings.
- `enrichDetails` (default false) adds the description and listing photos for up to `maxDetailPages` (default 10, max 50) listings; slower, same price. Leave it off unless the user wants descriptions.

Dataset row: `listingId`, `harId`, `mlsNumber`, `listingUrl`, `address`, `streetAddress`, `city`, `state`, `zipCode`, `marketArea`, `subdivision`, `latitude`, `longitude`, `price`, `priceText`, `originalPrice`, `pricePerSqft`, `status` (Active, Coming Soon), `propertyType`, `bedrooms`, `bathrooms`, `fullBathrooms`, `halfBathrooms`, `squareFeet`, `lotSize`, `lotSizeSqft`, `acres`, `yearBuilt`, `stories`, `garageSpaces`, `hasPrivatePool`, `isForeclosure`, `hasOpenHouse`, `hoaFee`, `taxAmount` (annual USD), `daysOnMarket`, `imageUrls[]`, `description` (enriched only), `agentName`, `agentProfileUrl`, `brokerage`, `brokerageUrl`, `brokeragePhone` (office phone), `lastModifiedAt`, `detailsEnriched`, `scrapedAt`, `warnings[]`. A drop from `originalPrice` to `price` is a price cut.

---

## Trulia, United States: `trulia-scraper`

Trulia.com search and property pages across the US: for sale, for rent, sold and off-market homes with year built, days on market, MLS and HOA facts. About 11 times the Compass price per row and no agent contact, so it is the fallback: use it where Compass returns too few rows, for towns outside Compass markets, or when the user asks for Trulia.

Input (URLs only):
```json
{"startUrls": [{"url": "https://www.trulia.com/for_sale/Boise,ID/"}], "maxResults": 20, "maxPages": 1, "scrapeDetails": true}
```
- `startUrls`: Trulia search or `/home/` pages, up to 50. City forms documented by the Actor: `https://www.trulia.com/ID/Boise/` and `https://www.trulia.com/for_sale/Boise,ID/`. The Actor says rent and sold search pages work; the forms `https://www.trulia.com/for_rent/Boise,ID/` and `https://www.trulia.com/sold/Boise,ID/` follow Trulia's public pattern but were not confirmed, nor was the spelling of multi-word city names (Trulia appears to use `_` for spaces, as in `San_Antonio,TX`; if a run returns no rows, ask the user for the Trulia search URL). Without `startUrls` the Actor reads Atlanta, GA.
- `maxResults`: 1 to 500 (default 25). `maxPages`: 1 to 20 (default 1) per search URL; raise it only when one page did not reach `maxResults`.
- `scrapeDetails` (default true) opens each property page for richer fields; `false` is faster with fewer fields, same price.
- `requestDelaySecs` and `maxSessionRotations`: leave at their defaults.

Dataset row: `listingId`, `url`, `sourceUrl`, `status`, `listingType` (`for_sale`, `for_rent`, `sold`, `off_market`, `unknown`), `propertyType`, `address`, `streetAddress`, `city`, `state`, `zipCode`, `price` (sale price, monthly rent or sold price), `priceText`, `currency`, `bedrooms`, `bathrooms`, `livingAreaSqft`, `lotSize`, `lotSizeUnit`, `yearBuilt`, `description`, `imageUrls[]`, `brokerName`, `mlsName`, `mlsId`, `latitude`, `longitude`, `daysOnMarket`, `listedAt`, `detailsFetched`, `attributes` (object of facts such as parking, cooling, HOA, price per square foot), `scrapedAt`, `warnings[]`.

Key-value record `OUTPUT`: processed and failed pages and warnings. Trulia blocks some pages; blocked pages are skipped and not charged, so a run can return fewer rows than requested. Say so and offer Compass.

---

## Crexi, US commercial: `crexi-commercial-real-estate-scraper`

Crexi.com commercial listings for sale or lease: asking price or starting bid, cap rate, lease rates, spaces, property facts and the listing broker.

Input:
```json
{"mode": "sale", "cities": ["Austin, TX"], "propertyTypes": ["Retail"], "maxResults": 20, "maxPages": 1, "enrichDetails": true}
```
- `mode`: `sale` (default) or `lease`.
- `cities` ("City, ST") and/or `states` (2-letter codes). No default place is documented: always send one of them or `startUrls`.
- `propertyTypes`: `Retail`, `Office`, `Industrial`, `Multifamily`, `Land`, `Hospitality`, `Mixed Use`, `Special Purpose`, `Self Storage`, `Business for Sale`, `Senior Living`, `Note/Loan`, `Mobile Home Park`, `Restaurant`. Sale takes all but `Restaurant`; lease takes `Retail`, `Office`, `Industrial`, `Land`, `Special Purpose`, `Restaurant`.
- `searchTerm`: keyword ("car wash", "NNN").
- `startUrls`: Crexi search URLs (`https://www.crexi.com/properties?...`, `https://www.crexi.com/lease/properties?...`) or listing URLs; with URLs only, the filter fields are ignored.
- `maxResults`: 1 to 500 (default 20). `maxPages`: 1 to 50 (default 10), up to 100 listings each; send 1 for 100 rows or fewer.
- `enrichDetails` (default true) adds description, facts, spaces and brokers at no extra charge; `maxDetailPages` (default 500) caps it.

Dataset row: `listingId`, `listingUrl`, `transactionType` (sale or lease), `title`, `status` (On-Market, Auction, Under Contract, Active), `address`, `city`, `state`, `postalCode`, `county`, `fullAddress`, `latitude`, `longitude`, `propertyTypes[]`, `price` (USD asking price or starting bid; null when unpriced), `priceText`, `pricePerSquareFoot`, `capRate` (percent), `squareFeet`, `lotSize`, `yearBuilt`, `leaseRateText`, `leaseRateMinPerSfYear`, `leaseRateMaxPerSfYear` (USD per square foot per year), `rentableSqftMin`, `rentableSqftMax`, `numberOfSpaces`, `spaces[]`, `description`, `investmentHighlights`, `propertyDetails` (object), `brokerName`, `brokerCompany`, `brokerPhone` (when public), `brokers[]`, `imageUrls[]`, `activatedOn`, `updatedOn`, `offersDueOn`, `isInOpportunityZone`, `detailEnriched`, `scrapedAt`, `warnings[]`. Crexi hides some fields (cap rate, financials) from visitors who are not signed in; `warnings` names them.

---

## Rightmove, United Kingdom: `rightmove-market-intelligence`

Rightmove.co.uk for sale (`BUY`), to rent (`RENT`), sold prices with the previous sale (`SOLD`) and estate or letting agent branches (`AGENT`), plus an optional market summary row (median sale price and rent, indicative gross yield, agent shares).

Input:
```json
{"locations": ["Manchester"], "dataTypes": ["BUY"], "maxResultsPerType": 20, "minBedrooms": 2, "maxPrice": 400000, "radius": "1.0", "includeMarketReport": false, "enrichDetails": true}
```
- `locations`: 1 to 10 UK towns, postcodes or neighbourhoods. Default London.
- `dataTypes`: any of `BUY`, `RENT`, `SOLD`, `AGENT`; **default all four**. Send only what the user asked for.
- `maxResultsPerType`: 1 to 500 (default 25), **per data type and per location**: the run can return up to `maxResultsPerType × dataTypes × locations` records.
- `includeMarketReport`: **default true**, adds USD 0.25 per run. Send `false` unless the user wants the yield and market summary.
- `minPrice`, `maxPrice`: GBP, monthly rent for `RENT`; 0 means no bound; not applied to `SOLD` and `AGENT`.
- `minBedrooms`, `maxBedrooms`: 0 to 10; `propertyTypes`: `detached`, `semi-detached`, `terraced`, `flat`, `bungalow`, `land`, `park-home`; `addedToSite`: `anytime`, `1`, `3`, `7`, `14` (days). These apply to `BUY` and `RENT` only.
- `radius`: miles as a string, `"0.0"` (default, this area only), `"0.25"`, `"0.5"`, `"1.0"`, `"3.0"`, `"5.0"`, `"10.0"`, `"15.0"`, `"20.0"`, `"30.0"`, `"40.0"`.
- `includeUnderOffer` (default true): include Sold STC, under offer and let agreed homes in live searches.
- `enrichDetails` (default true) reads each listing for tenure, floor area, EPC and description; slower, same price.
- `startUrls`: Rightmove search, listing, sold or agent-directory URLs; they replace `locations`.
- `responseFormat`: `concise` (default) or `detailed`; same fields and price.

Dataset row (one flat shape for all types): `recordType` (`property`, `sold`, `agent`, `market_summary`), `marketSegment` (`BUY`, `RENT`, `SOLD`, `AGENT`, `SUMMARY`), `recordId`, `locationQuery`, `sourceUrl`, `title`, `address` (may lack the house number), `postcode`, `priceGbp` (asking price, monthly rent or completed sold price), `priceDisplay`, `priceFrequency`, `annualRentGbp`, `bedrooms`, `bathrooms`, `propertyType`, `tenure`, `sizeSqft`, `pricePerSqftGbp`, `estimatedGrossYieldPct`, `listingStatus` (new, reduced, unchanged), `listedAt`, `updatedAt`, `daysOnMarket`, `latitude`, `longitude`, `agentName`, `agentPhone`, `agentAddress`, `agentUrl`, `salesBranch`, `lettingsBranch`, `soldDate`, `previousSoldPriceGbp`, `previousSoldDate`, `priceChangePct`, `imageUrl`, `description`, `keyFeatures[]`, `confidenceScore` (0 to 100 completeness), `opportunityScore` (the Actor's own score, not a valuation), `sampleSize`, `insights[]` (market summary row only; absent when `includeMarketReport` is false), `metrics` (object: counts, distributions, yields, sold trends, agent shares), `scrapedAt`, `_note`. The market summary is a dataset row with `recordType: "market_summary"`, not a key-value record. Yields are indicative, not valuations.

---

## OnTheMarket, United Kingdom: `onthemarket-scraper`

OnTheMarket.com sale, rent, new-home and auction listings with agent branch contacts; detail pages add EPC rating, broadband speed, nearby schools and stations, floor plans. No sold prices.

Input (URLs only):
```json
{"startUrls": [{"url": "https://www.onthemarket.com/for-sale/property/manchester/"}], "maxResults": 30, "enrichDetails": true, "responseFormat": "concise"}
```
- `startUrls`: search pages `https://www.onthemarket.com/for-sale/property/<area>/` and `https://www.onthemarket.com/to-rent/property/<area>/` (confirmed on the live site for `manchester`), with `?page=2` and so on for later pages, or property pages `https://www.onthemarket.com/details/<id>/`. Only `manchester` was checked; for other places use the lower-case town name, and for multi-word names ask the user for the OnTheMarket search URL rather than guessing the slug. Price and bedroom filters in the URL were not confirmed, so filter the rows afterwards. Without `startUrls` the Actor reads London for sale.
- `maxResults`: 1 to 10,000 (default 100), across all URLs.
- `enrichDetails` (default true) visits each property page; `responseFormat: "detailed"` adds description, floor plans, nearby schools and stations. Same price.
- `maxConcurrency`: leave at the default.

Dataset row: `listingId`, `listingUrl`, `sourceUrl`, `searchUrl`, `status`, `transactionType` (`sale`, `rent`, `new-home`, `auction`), `title`, `address`, `postcode`, `price` (text), `priceValue` (GBP), `priceQualifier` (Guide price, Offers over), `priceFrequency` (week or month for rent), `currency`, `propertyType`, `bedrooms`, `bathrooms`, `tenure`, `description`, `features[]`, `latitude`, `longitude`, `isNewHome`, `isStudent`, `isCommercial`, `isAuction`, `isFeatured`, `isExclusive`, `isRecentlyAdded`, `addedOrReduced`, `epcRating`, `broadbandMaxDownloadMbps`, `broadbandMaxUploadMbps`, `imageUrl`, `imageUrls[]`, `floorplanUrls[]`, `virtualTourUrls[]`, `nearbyStations[]`, `nearbySchools[]` (these four with `responseFormat: "detailed"` only), `agentName`, `agentPhone`, `agentProfileUrl`, `agentWebsiteUrl`, `agentAddress`, `warnings[]` (only when there is a warning).

---

## PropertyPal, Northern Ireland: `propertypal-scraper`

PropertyPal.com residential and commercial listings for sale and to rent, and new developments, in Northern Ireland and some of the Republic of Ireland, with room sizes and the agent office.

Input:
```json
{"searchLocation": "belfast", "category": "property-for-sale", "minBeds": 2, "maxPrice": 300000, "sortBy": "dateHigh", "scrapeDetails": true, "maxItems": 20}
```
- `searchLocation`: town, city or postcode district (`belfast`, `lisburn`, `derry`, `BT7`, `dublin`). Always send it or `startUrls`; the fallback is undocumented.
- `category`: `property-for-sale` (default), `property-to-rent`, `commercial-property-for-sale`, `commercial-property-to-rent`, `new-developments`.
- `minPrice`, `maxPrice` (GBP), `minBeds`, `maxBeds` (1 to 10).
- `sortBy`: `featured` (default), `priceLow`, `priceHigh`, `dateHigh`, `updatedHigh`, `bedroomsLow`, `bedroomsHigh`, `hot`.
- `scrapeDetails` (default true) adds description, key features, rooms and agent office; same price.
- `startUrls`: PropertyPal search pages (`https://www.propertypal.com/property-for-sale/belfast`) or property pages.
- `maxItems`: 1 to 500 (default 20).

Dataset row (nested): `id`, `url`, `title`, `displayAddress`, `town`, `postcode`, `countryCode` (`GBR` for Northern Ireland rows), `price` {`amount`, `currency` (GBP or EUR per row), `displayPrice`, `priceType`, `pricePrefix`, `rentFrequency`, `minPrice`, `maxPrice`}, `propertyType`, `style`, `saleType`, `status` (forSale, saleAgreed, underOffer), `bedrooms`, `bathrooms`, `receptions`, `furnishedType`, `heatingType`, `epcRating`, `briefText`, `description`, `keyFeatures[]`, `rooms[]` {`name`, `dimensions`, `description`}, `images[]`, `agent` {`organisation`, `branch`, `displayAddress`, `phone`, `websiteUrl`}, `coordinates` {`latitude`, `longitude`}, `listingTime`, `listingUpdatedTime`, `scrapedAt`. New-development rows have `price.amount` and `bedrooms` null, with the range in `displayPrice`, `minPrice` and `maxPrice`; `priceType` can be `PUBLIC_AUCTION`. A town search can return nearby towns too (a Belfast search returned a Lisburn row): check `town`.

---

## Idealista, Spain, Italy and Portugal: `idealista-scraper`

Idealista sale and rent listings on idealista.com (Spain), idealista.it (Italy) and idealista.pt (Portugal), one country per run, with price drops and price per square metre. Agency name only, no phone.

Input:
```json
{"country": "es", "operation": "sale", "propertyType": "homes", "location": "barcelona-barcelona", "maxItems": 50, "maxPrice": 350000, "bedrooms": ["2", "3"], "sortBy": "mostRecent", "fetchDetails": false}
```
- `country`: `es` (default), `it` or `pt`. `operation`: `sale` (default) or `rent`.
- `propertyType`: `homes` (default), `newDevelopments` (not Italy), `offices`, `premises` (not Portugal), `garages`, `lands`, `storageRooms`, `buildings`, `bedrooms` (rooms to rent; needs `rent`).
- `location`: an Idealista location slug, the path segment after the operation in an Idealista search URL. The Actor documents `madrid-madrid`, `barcelona-barcelona`, `madrid/chamberi` (a district), `milano-milano` and `lisboa`. Other slugs follow the site's own URLs and were not confirmed (the site refuses automated checks); a plain city name works only when it equals the slug. When unsure, ask the user for an Idealista search URL and send it in `startUrls`. Without both, the Actor searches Madrid.
- `startUrls`: up to 20 Idealista search URLs (not single listings); they replace `location` and every filter.
- `maxItems`: 1 to 1,800 (default 100). Idealista shows at most 1,800 listings per search; split big markets by district or price.
- `minPrice`, `maxPrice`: EUR, monthly rent for `rent`; 0 means any. `minSize`, `maxSize`: m², snapped to Idealista's steps.
- `bedrooms`: any of `"0"` (studio) to `"4"` (4+); in Italy this filters total rooms (N bedrooms = N+1 rooms). `bathrooms`: `"1"`, `"2"`, `"3"` (3+). `homeType`: `flat`, `penthouse`, `duplex`, `house`, `detachedHouse`, `semiDetachedHouse`, `terracedHouse`, `countryHouse`, `loft`. `condition`: `newConstruction`, `goodCondition`, `toRenovate`. `floor`: `topFloor`, `middleFloors`, `groundFloor`. `publicationDate`: `""`, `"T"` (48 hours), `"W"` (week), `"M"` (month).
- Must-have amenities, each `true` or omitted: `airConditioning`, `fittedWardrobes`, `lift`, `balcony`, `terrace`, `exterior` (Spain), `garage`, `garden`, `swimmingPool`, `storageRoom`, `accessible`, `seaViews`, `luxury`, `plan`, `virtualTour`.
- `sortBy`: `relevance` (default), `lowestPrice`, `highestPrice`, `mostRecent`, `biggest`, `smallest`, `lowestPriceM2`, `highestPriceM2`.
- `fetchDetails` (default false) opens each listing for address, coordinates, energy rating, bathrooms and full description, about 7 seconds per listing, and switches the charge to USD 0.003001. Use it when the user needs addresses or a map.

Dataset row: `listingId`, `url`, `locale` (ES, IT, PT), `operation`, `title`, `propertyType` (in the site language), `price` (EUR; monthly for rent; null when hidden), `currency`, `pricePeriod` (total or month), `originalPrice`, `priceDropPercent`, `pricePerSqm`, `rooms` (bedrooms in Spain and Portugal, total rooms in Italy), `bathrooms` (with `fetchDetails` only), `size` (m²), `floor`, `elevator`, `parking`, `address`, `latitude`, `longitude`, `energyRating` (the last four with `fetchDetails` only), `description`, `amenities[]`, `photos[]`, `agencyName` (null for many private sellers), `agencySlug`, `agencyUrl`, `detailsFetched`, `scraped_at`, `source_url`.

---

## Immobiliare.it, Italy: `immobiliare-it-scraper`

Immobiliare.it sale and rent listings, and estate agency records with phone, address, website and number of active listings.

Input (URLs only):
```json
{"startUrls": [{"url": "https://www.immobiliare.it/affitto-case/milano/"}], "maxResults": 25, "maxPages": 1, "includeDescription": true}
```
- `startUrls`: forms documented by the Actor: `https://www.immobiliare.it/vendita-appartamenti/<city>/` (apartments for sale), `https://www.immobiliare.it/affitto-case/<city>/` (homes to rent), listing pages `/annunci/<id>/`, agency directories `/agenzie-immobiliari/<city>/` and agency profiles. `/vendita-case/<city>/` (all homes for sale) follows the site's pattern but was not confirmed. `<city>` is the Italian city name in lower case, as in the Actor's examples `roma` and `milano`; for multi-word names ask the user for the Immobiliare.it search URL. Without `startUrls` the Actor reads apartments for sale in Rome.
- `maxResults`: 1 to 500 (default 20), listings and agencies together. `maxPages`: 1 to 20 (default 3), 25 rows per page.
- `includeDescription` (default true) loads each listing for description, energy class, building year and price per m²; a few seconds each, same price.
- `mode`: `search`, `detail` or `agency`; inferred from the URL, send it only to force a parser.

Dataset row: `recordType` (`listing` or `agency`), `id`, `url`, `sourceUrl`, `title`, `description`, `contract` (sale or rent), `price` (EUR; monthly for rent; null when on request), `currency`, `pricePerSqm`, `address`, `city`, `province`, `region`, `zone`, `latitude`, `longitude`, `propertyType` (Appartamento, Villa), `rooms` (locali; 5+ reported as 5), `bedrooms`, `bathrooms`, `areaSqm`, `floor`, `condition`, `energyClass`, `agencyName` (null for private sellers), `agencyUrl`, `agencyPhone`, `agencyAddress`, `website`, `listingCount` (agency records), `imageUrls[]`, `amenities[]` (Italian), `features` (object: heating, buildingYear, availability and more), `detailPage`, `scrapedAt`, `warnings[]`. Text is in Italian; translate the labels you show.

---

## Immowelt, Germany: `immowelt-property-listings-scraper`

Immowelt.de rent and purchase listings, read from the search result cards: price, rooms, living area, floor, postcode. Immowelt refuses detail pages and serves only the first results page to the Actor, so a search URL gives about 30 listings without street address or agent. Use it as an asking-price snapshot for a German city, not as a full listing search.

Input (URLs only):
```json
{"searchUrls": ["https://www.immowelt.de/suche/berlin/wohnungen/mieten"], "maxResults": 30, "maxPages": 1, "scrapeDetails": false}
```
- `searchUrls`: up to 20 immowelt.de search result URLs copied from a browser with filters kept. The form `https://www.immowelt.de/suche/<city>/wohnungen/mieten` (flats to rent) returned Berlin listings in a test run on 2026-12-17; `wohnungen/kaufen` (flats to buy) and `haeuser` (houses) follow the same pattern but were not tested. For other filters, or when a city returns nothing, ask the user to run the search on immowelt.de and paste the address bar. The Germany-wide example `https://www.immowelt.de/suche/mieten/wohnung/deutschland/ad02de1` is the Actor's default and is not useful for a city.
- `startUrls`: search or exposé pages (`https://www.immowelt.de/expose/<id>`), up to 50.
- `maxResults`: 1 to 500 (default 20). `maxPages`: send 1; later pages are not served.
- `scrapeDetails`: send `false`; detail pages return HTTP 403 and fall back to the card row.

Dataset row: `listingId`, `title`, `propertyType`, `transactionType` (rent or buy), `price` (EUR), `priceText`, `priceType` (Kaltmiete or Warmmiete label when the card shows one, otherwise null; cold and warm rent are not normalised), `rooms`, `livingAreaSqm`, `plotAreaSqm`, `floor`, `availability`, `address`, `city` (can be null; use `postalCode`), `postalCode` (first 5-digit number on the card), `description`, `imageUrls[]` (may include agency logos), `agencyName`, `sourceUrl`, `sourceSearchUrl`, `scrapedAt`. `address`, `description` and `agencyName` are usually null.

Key-value record `SUMMARY`: at least `warnings` (for example that pagination stopped).

---

## Domain.com.au, Australia: `domain-scraper`

Domain.com.au listings for sale, for rent and sold, by suburb, state and postcode, with agent name, phone and email, inspection times, auction date, suburb median price and a stamp duty estimate.

Input:
```json
{"searchLocations": [{"suburb": "Richmond", "state": "vic", "postcode": "3121"}], "listingMode": "sold", "maxListings": 20, "minBedrooms": 2, "sortBy": "dateupdated-desc", "includePropertyDetails": true}
```
- `searchLocations`: objects `{suburb, state, postcode}` with `state` one of `vic`, `nsw`, `qld`, `wa`, `sa`, `tas`, `nt`, `act`. Or `searchUrls`: full Domain search URLs (`https://www.domain.com.au/sale/richmond-vic-3121/`). Use one of the two, never both, and always one: the fallback is undocumented.
- `listingMode`: `sale` (default), `rent` or `sold`.
- `maxListings`: 1 to 500 (default 20). The real key is `maxListings`, not `maxResults`.
- `includePropertyDetails` (default true) opens each listing for description, images, coordinates and agent contact; off is faster.
- `sortBy`: `dateupdated-desc` (default), `price-asc`, `price-desc`, `suburb-asc`.
- `propertyTypes`: strings from `house`, `apartment`, `townhouse`, `villa`, `land`, `acreage`, `retirement`, `unit-block`. The schema types the items as objects; send strings and check the first run's rows.
- `minBedrooms`, `maxBedrooms`, `minBathrooms`, `maxBathrooms`, `minParking` (0 to 10); `minPrice`, `maxPrice` (AUD; **weekly** rent in rent mode).
- `maxRequestRetries`: leave at the default.

Dataset row: `listingId`, `title`, `price` (AUD; null when the agent withholds it), `priceDisplay`, `listingMode` (`sale`, `rent`, `sold-listings`), `listingUrl`, `imageUrl`, `street`, `suburb`, `state`, `postcode`, `displayAddress`, `latitude`, `longitude`, `bedrooms`, `bathrooms`, `parkingSpaces`, `propertyType`, `propertyTypeFormatted`, `landSize`, `landUnit`, `isRural`, `isRetirement`, `tagText`, `keywords[]`, `inspectionTimes[]`, `inspectionOpenTime`, `inspectionCloseTime`, `auctionDateTime`, `dateAvailable`, `projectName`, `fullDescription`, `images[]`, `propertyFeatures[]`, `agentName`, `agentEmail`, `agentPhone`, `soldDate`, `stampDutyEstimate`, `medianPrice` (suburb median, text), `searchQuery`, `scrapedAt`. Many Australian sale and sold listings hide the price; show `priceDisplay` ("Contact agent", "Price withheld") instead of a number. Price ranges ("Expressions of interest $X - $Y") also appear only in `priceDisplay`, with `price` null: leave price per square metre blank for those rows.

---

## realestate.co.nz, New Zealand: `realestate-au-nz-search`

realestate.co.nz sale and rent listings in New Zealand, with the listing agent's name and phone. New Zealand only despite the slug: realestate.com.au (Australia) is not supported; use `domain-scraper` for Australia. No sold homes.

Input:
```json
{"searchQueries": ["Wellington"], "listingType": "sale", "maxResults": 20, "maxPagesPerSource": 1, "responseFormat": "concise"}
```
- `searchQueries`: New Zealand region names only (the Actor's examples are `Auckland`, `Wellington` and `Canterbury`); unknown names are skipped with a warning. For a district or suburb send a search URL in `startUrls`, such as `https://www.realestate.co.nz/residential/sale/auckland/auckland-city/mount-albert`. Always send one of the two; the fallback is undocumented.
- `listingType`: `sale` (default) or `rent`; search URLs keep their own type.
- `maxResults`: 1 to 1,000 (default 25). `maxPagesPerSource`: 1 to 50 (default 3), 20 listings per page.
- `responseFormat`: `detailed` (default; description and up to 12 photos) or `concise` (one photo, no description). Same price.

Dataset row: `listingId`, `listingUrl`, `address`, `priceText` (exact wording, including sale method), `price` (first dollar amount; **weekly** rent for rentals; null for auction, tender, deadline sale or negotiation), `currency` (NZD), `bedrooms`, `bathrooms`, `parkingSpaces`, `landSize` (text with unit), `propertyType`, `description`, `agentName`, `agentPhone`, `agencyName`, `imageUrls[]`, `latitude`, `longitude` (often null for rentals), `listingStatus`, `source`, `sourceUrl`, `sourceSearchUrl`, `scrapedAt`, `warnings[]`.

---

## Dubizzle, United Arab Emirates: `dubizzle-search-detail-brokers`

Dubizzle UAE property for sale and for rent, with the seller or agent and agency on each listing. It also covers used cars and a broker directory; this plugin uses property only.

Input:
```json
{"mode": "search", "location": "dubai", "section": "property-for-rent", "propertyType": "residential", "searchQuery": "Dubai Marina", "maxResults": 10, "maxPages": 1, "fetchDetails": true}
```
- `mode`: send `search`. (`details` enriches listing URLs; `brokers` reads the broker directory at USD 0.003 per broker; use `propertyfinder-brokers-emails` for brokers instead.)
- `location`: `uae`, `dubai` (default), `abu-dhabi`, `sharjah`, `ajman`, `ras-al-khaimah`, `fujairah`, `umm-al-quwain`, `al-ain`.
- `section`: always `property-for-sale` (default) or `property-for-rent`. Never `motors` (cars).
- `propertyType`: Dubizzle path segment: `residential` (default) or `commercial`. The Actor's own example `residential/apartment` led to a Dubizzle 404 page and no rows in a test run on 2026-12-17: send `residential` and pick apartments from the rows' `propertyType` or `title`. `searchQuery`: free text (community or building).
- `maxResults`: 1 to 1,000, **default 1**. Always send it. `maxPages`: 1 to 100 (default 1).
- `fetchDetails`: `true` opens each listing and costs USD 0.012 per listing; `false` (default) costs USD 0.003 per search row. Send `true` unless the user only wants a price list or asks for the cheapest way: plain rows have price, property type, bedrooms, bathrooms, size, title and link, but no agency, seller, completion status, map position or posting date.
- `startUrls`: full Dubizzle search or listing URLs (`https://dubai.dubizzle.com/en/property-for-sale/residential/`).

Timing: the Actor uses a real browser against bot protection and does not document run times. In a test run on 2026-12-17, two detailed listings took about 250 seconds (about 90 seconds to start, then about 80 seconds a listing). Pass `callOptions.timeout` of 120 plus 90 seconds per listing, keep `maxResults` at 10 or fewer per run unless the user accepts a long wait, and follow the call with `get-actor-run` until the run ends. Plain search rows are much faster: 100 took 313 seconds on 2027-01-02, so allow 120 seconds plus 4 per row. A `callOptions.maxTotalChargeUsd` below about USD 0.03 (the start fee plus one detailed listing) is rejected by Apify for this Actor.

Dataset row (flat): `recordType` (listing or broker), `listingId`, `url`, `title`, `description`, `section`, `category`, `price` (number; sale price or the rent as shown, usually yearly), `currency` (normally AED), `emirate`, `locality` (both can be null: place the listing from `title`, `latitude` and `longitude`), `latitude`, `longitude`, `postedAt`, `updatedAt`, `photoUrls[]`, `isVerified`, `sellerType` (owner, dealer or agent; capitalised in practice, for example `Agent`, so compare without case), `sellerName`, `phone` (null when hidden), `whatsapp`, `email`, `agencyName`, `propertyType`, `bedrooms`, `bathrooms`, `areaSqft`, `furnished`, `completionStatus` (Ready or Off-plan; `category`, `furnished` and `completionStatus` were null in the test run), `amenities[]`, `sourceUrl`, `scrapedAt`, `warnings[]`. Vehicle and broker fields are null for property listings. When `sellerType` is owner (in any case), the name and phone belong to a private person: show them only for that listing, and do not collect them into a contact list.

---

## Zameen.com, Pakistan: `zameen-com-scraper`

Zameen.com houses, flats, plots and rentals in Pakistan, with the asking price converted to PKR and the area converted to square feet (1 marla = 272.25 sq ft, 1 kanal = 5,445 sq ft). No sold prices.

Input (URLs only):
```json
{"startUrls": [{"url": "https://www.zameen.com/Homes/Karachi-2-1.html"}], "maxResults": 25, "maxPages": 1, "includeDetails": false}
```
- `startUrls`: Zameen search URLs `https://www.zameen.com/<type>/<City>-<id>-1.html` or `/Property/` listing URLs. Without them the Actor reads homes for sale in Lahore.
  - `<type>` for sale: `Homes`, `Houses_Property`, `Flats_Apartments`, `Plots`; to rent: `Rentals`, `Rentals_Houses_Property`, `Rentals_Flats_Apartments`, `Rentals_Plots` (seen in links on zameen.com on 2026-12-17; the Actor itself documents `Homes`, `Rentals` and `Plots`).
  - City IDs seen on zameen.com on 2026-12-17: Lahore 1, Karachi 2, Islamabad 3, Multan 15, Faisalabad 16, Peshawar 17, Quetta 18, Bahawalpur 23, Hyderabad 30, Rawalpindi 41, Gujranwala 327, Sialkot 480.
  - Area pages use `<City>_<Area>-<areaId>-1.html` (for example `/Homes/Lahore_DHA_Defence-9-1.html`). Area IDs are not predictable: ask the user for the Zameen URL of the area, or search the whole city and filter on `location`.
- `maxResults`: 1 to 500 (default 10). `maxPages`: 1 to 20 (default 1) per search URL; the site showed 25 listings a page on 2026-12-17, so send `ceil(maxResults / 25)`.
- `includeDetails` (default false) opens each listing for description, features and the advertiser or agency name; slower, same price.

Dataset row: `listingId`, `title`, `purpose` (sale or rent), `propertyType`, `pricePkr` (lakh, crore and arab converted), `priceDisplay` ("PKR 1.65 Crore"), `location` ("DHA Defence, Lahore"), `bedrooms`, `bathrooms`, `area`, `areaUnit` (marla, kanal, sqft, sqyd, acre), `areaSqft`, `url`, `imageUrl`, `description`, `features[]`, `agentName` (detail only), `scrapedAt`, `sourceType`, `warning`. Show prices in lakh or crore as Zameen does, with the PKR number next to it. No phone or email.

Key-value record `OUTPUT`: `status`, `blockedPages` and `warnings`. A run can end SUCCEEDED with the status message `BLOCKED` and no rows when Zameen refuses every route (it did on 2026-12-17): only the start fee is charged. Tell the user Zameen blocked the run and offer to retry later.
