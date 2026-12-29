# Price table

This is the only price list for the plugin. Every skill works out costs from this file. Paths in this file are relative to the `used-car-search` skill folder; the other skills read it as `../used-car-search/references/price-table.md`. The prices are Apify Store pay-per-event prices on the FREE tier, read from each Actor's live listing on 2026-12-17. All Actors belong to Apify user `muhammadafzal`.

Paid Apify plans pay the same or less per row. On the top tiers (GOLD and above) that is about 20 percent less for most Actors, about 30 percent less for Bring a Trailer, Rock & Dirt and MachineryZone, 40 percent less for Machineseeker and IronPlanet, and 10 percent less for Caterpillar. Start fees are the same on every tier for Cars For Sale, YallaMotor, Rock & Dirt, Machinery Trader, MachineryZone, Machineseeker and Caterpillar; for the others they are about 20 percent lower on the top tiers. IronPlanet has no start fee.

A row is charged when it is written to the dataset. Every run also charges a start event for each started GB of the Actor's memory. **The start fee column below is the total per run at the Actor's default memory**: AutoScout24 runs at 4 GB (four start events, USD 0.07408 in all) and MachineryZone at 2 GB (two events of USD 0.05, USD 0.10 in all); every other Actor here runs at one start event. Rows are charged only when written, so a search that finds nothing usually charges only the start fee.

Always estimate as **runs × start fee + rows × price per row**. A run response can include usage or cost fields (for example `usageTotalUsd`). Those are Apify's internal platform usage, not what the run is billed at, so never report them as the cost.

## Used and new car listings

| Actor (tool slug) | Source | Charged per | Price per row | Start fee per run | Result cap field (default, maximum) | Plugin default | Example |
|---|---|---|---|---|---|---|---|
| `carfax-used-cars-scraper` | CARFAX used-car listings (US) | listing | USD 0.010001 | USD 0.007251 | `maxResults` (20, max 500); `maxPages` (1, max 25; about 24 listings a page) | 20 listings, 1 page; 40 with 2 pages for a price check | 20 listings: about USD 0.21 |
| `carmax-scraper` | CarMax store inventory (US) | vehicle | USD 0.010001 | **USD 0.10** | `maxResults` (25, max 200); `maxPages` (3, max 10) | 20 vehicles, 1 page, `includeDetails: false` | 20 vehicles: about USD 0.30 |
| `cars-for-sale-scraper` | CarsForSale.com dealer listings (US) | vehicle | **USD 0.025** | USD 0.005 | `maxResults` (25, max 500); `maxPages` (3 per run, max 20) | 10 vehicles, `includeDetails: false`, only with a URL the user gives | 10 vehicles: about USD 0.26 |
| `autoscout24-scraper` | AutoScout24 (European domains) | listing | USD 0.002001 | **USD 0.07408** (4 start events) | `maxListings` (50, max 500, across all URLs) | 20 listings; 50 for a price check | 20 listings: about USD 0.11; 50: about USD 0.17 |
| `trade-me-motors-scraper` | Trade Me Motors (New Zealand) | vehicle | USD 0.005001 | USD 0.006251 | `maxResults` (20, max 5,000, across all queries) | 20 vehicles; 50 for a price check | 20 vehicles: about USD 0.11; 50: about USD 0.26 |
| `yallamotor-gcc-car-scraper` | YallaMotor (UAE, Saudi Arabia, Qatar, Kuwait, Oman, Bahrain, Egypt) | listing | USD 0.003 | USD 0.005 | `maxResults` (20, max 500, across all URLs); `maxPages` (3 per URL, max 25; about 22 listings a page) | 20 listings; 50 for a price check | 20 listings: about USD 0.07; 50: about USD 0.16 |

## Car auctions

| Actor (tool slug) | Source | Charged per | Price per row | Start fee per run | Result cap field (default, maximum) | Plugin default | Example |
|---|---|---|---|---|---|---|---|
| `cars-and-bids-scraper` | Cars & Bids auctions, live and finished | auction (only rows with `includeDetails: true`) | **USD 0.030001** | USD 0.006251 | `maxResults` (50, max 500, across all URLs); `maxPages` (5 per run, max 50) | 20 auctions | 20 auctions: about USD 0.61 |
| `bring-a-trailer-auctions-scraper` | Bring a Trailer live auctions, and pasted listing pages | auction record | USD 0.014 | USD 0.006251 | `maxResults` (10, max 100) | 10 live auctions, or one row per pasted URL | 10 auctions: about USD 0.15 |
| `copart-public-search-scraper` | Copart current auction lots | lot | USD 0.016001 | USD 0.006251 | `maxResults` (25, max 200, across all URLs) | 20 lots | 20 lots: about USD 0.33 |

## EV specs and salvage yards

| Actor (tool slug) | Source | Charged per | Price per row | Start fee per run | Result cap field (default, maximum) | Plugin default | Example |
|---|---|---|---|---|---|---|---|
| `ev-database-scraper` | EV Database specs and list prices (Europe, UK) | vehicle record | USD 0.005001 | USD 0.006251 | `maxResults` (25, max 5,000) | 10 records per model searched | 10 records: about USD 0.06 |
| `row52-scraper` | Row52 inventory of Pick-n-Pull self-service yards (US, Canada) | vehicle or yard row | USD 0.003 | USD 0.006251 | `maxResults` (50, max 5,000) | 25 vehicles | 25 vehicles: about USD 0.08 |

## Heavy equipment and machinery

| Actor (tool slug) | Source | Charged per | Price per row | Start fee per run | Result cap field (default, maximum) | Plugin default | Example |
|---|---|---|---|---|---|---|---|
| `rock-and-dirt-scraper` | Rock & Dirt dealer listings (US) | listing | USD 0.01 | USD 0.005 | `maxResults` (20, max 1,000, across all URLs); `maxPages` (3 per search URL) | 20 listings; 40 for a price check | 20 listings: about USD 0.21; 40: about USD 0.41 |
| `machinery-trader-scraper` | Machinery Trader dealer listings (US) | listing | **USD 0.02** | USD 0.005 | `maxResults` (50, max 1,000); `maxPages` (5 in total across all URLs) | 20 listings | 20 listings: about USD 0.41 |
| `machineryzone-scraper` | MachineryZone (Europe) | listing | USD 0.01 | **USD 0.10** (2 start events) | `maxResults` (5, max 1,000, across all URLs); `maxPagesPerUrl` (5, max 50) | 20 listings | 20 listings: about USD 0.30 |
| `machineseeker-scraper` | Machineseeker industrial and used machinery | listing | USD 0.005 | USD 0.005 | `maxResults` (50, max 1,000); `maxPages` (5 in total across all inputs, about 25 listings a page) | 20 listings | 20 listings: about USD 0.11 |
| `iron-planet-scraper` | IronPlanet auction listings (US, Canada, UK, Australia sites) | listing | **USD 0.05** | none | `maxResults` (25, max 200); first results page of each URL only, up to 10 URLs | 10 listings | 10 listings: about USD 0.50 |
| `auctiontime-scraper` | AuctionTime upcoming equipment auctions | listing | **USD 0.050001** | **USD 0.086929** | `maxItems` (25, max 500); first results page of each URL only, up to 10 URLs; `maxDetailPages` (10) | 10 listings, `maxDetailPages` 10 | 10 listings: about USD 0.59 |
| `caterpillar-catalog-scraper` | Cat.com new-equipment specification pages | product | **USD 0.05** | **USD 0.05** | `maxResults` (20, max 500); the Actor's run options also set `maxItems` 20 | 1 to 3 product pages in one run | 1 model: about USD 0.10; 3 models: about USD 0.20 |

The plugin defaults in the tables are this plugin's own choices, not the Actors' defaults; the skills always send them.

## Typical jobs

- A used-car search for one make and model: CARFAX 20 listings near a ZIP code about USD 0.21; CarMax 20 more about USD 0.30; AutoScout24 20 listings about USD 0.11; Trade Me 20 about USD 0.11; YallaMotor 20 about USD 0.07.
- A fair-price check from comparable listings: in the US, CARFAX 40 listings (about USD 0.41) plus CarMax 20 (about USD 0.30), about USD 0.71 in all; in Europe, AutoScout24 50 listings about USD 0.17; in New Zealand, Trade Me 50 about USD 0.26; in the Gulf and Egypt, YallaMotor 50 about USD 0.16. Adding 20 finished Cars & Bids auctions adds about USD 0.61.
- Auctions: 20 Cars & Bids auctions about USD 0.61; 10 live Bring a Trailer auctions about USD 0.15; 20 Copart lots about USD 0.33.
- EV specs: one model's variants (10 records) about USD 0.06; three models compared (three runs of 10) about USD 0.17.
- Heavy equipment for one category or model: Rock & Dirt 20 listings about USD 0.21; Machinery Trader 20 about USD 0.41; MachineryZone 20 about USD 0.30; Machineseeker 20 about USD 0.11; IronPlanet 10 about USD 0.50; AuctionTime 10 about USD 0.59; Caterpillar specs for one model about USD 0.10.
- An equipment price check in the US: Rock & Dirt 40 listings about USD 0.41; with Machinery Trader 20 as a second source, about USD 0.81.
- A junkyard search: 25 vehicles at Pick-n-Pull yards near a ZIP code about USD 0.08.
- A saved watch re-run: the cost of its searches, for example CARFAX 20 listings about USD 0.21 a run.
- A market report for one car (CARFAX 40, CarMax 20, Cars & Bids 20 finished auctions): about USD 1.31.

## Defaults that cost money or hide results

Almost every Actor here runs a sample search when its search field is missing, and that search is billed. Always send the search field and the cap:

- **Sample searches billed when the search field is missing**: CarMax the nationwide all-cars page (25 vehicles, about USD 0.35); Cars For Sale a Toyota search (25, about USD 0.63); AutoScout24 BMW 3 Series on autoscout24.com (50, about USD 0.17); Trade Me a "Toyota Corolla" search when neither `searchQueries` nor `listingIds` is sent (20, about USD 0.11); YallaMotor UAE used cars (20, about USD 0.07); Cars & Bids a Honda search (50, about USD 1.51); Bring a Trailer the live-auction page (10, about USD 0.15); Copart the featured vehicle finder (25 mixed vehicles, about USD 0.41); EV Database the whole Europe index when `query` is blank (25, about USD 0.13); Row52 every make at every yard (50, about USD 0.16); Rock & Dirt an excavator search (20, about USD 0.21); Machinery Trader the excavators category (50, about USD 1.01); MachineryZone mini excavators (5, about USD 0.15); Machineseeker a "CNC lathe" search when neither `searchQueries` nor `startUrls` is sent (50, about USD 0.26); IronPlanet the US auction search (25, about USD 1.25); AuctionTime the tractors category (25, about USD 1.34). CARFAX's behavior with no ZIP code and no URL is not documented; always send `zipCode` or `startUrls`. Caterpillar requires `startUrls` and has no sample.
- **Caps that bill more than expected**: Cars & Bids 50, Machinery Trader 50, Machineseeker 50, AutoScout24 50, Row52 50, CarMax 25, Cars For Sale 25, Copart 25, EV Database 25, IronPlanet 25 and AuctionTime 25 when no cap is sent.
- **Low caps and page limits that return too little**: CARFAX reads 1 page (about 24 listings) unless `maxPages` is raised; MachineryZone returns 5 listings unless `maxResults` is sent; Machineseeker reads 5 pages in total across all inputs (about 125 listings); Machinery Trader reads 5 pages in total across all URLs; IronPlanet and AuctionTime read only the first results page of each URL; CarMax searches stopped loading after 48 results in the Actor's tests.
- **Detail modes that slow runs without adding needed fields**: CarMax and Cars For Sale default to opening every vehicle page (same price, much slower; CarMax's own README says it added no field in tests); send `includeDetails: false`. AuctionTime opens only 10 detail pages by default, so later rows have no bid or end time.
- **Rows that are not what they seem**: Cars & Bids search pages mix live and finished auctions; Rock & Dirt mixes equipment, trucks, trailers, attachments, parts and dismantled machines, and auction items (`isAuction`); MachineryZone `adType` can be auction, rental or wanted; Machineseeker mixes auction lots (`listingType` "Auction") with fixed-price listings; Trade Me mixes classifieds and auctions unless `listedAs` is sent; Trade Me's `environment: sandbox` returns test listings.
- **Filters that are ignored or dropped**: Copart applies only the keyword of a search URL (year, damage and yard filters chosen on the site are ignored); Row52 silently drops a model name that does not match its list and searches every model of the make; Bring a Trailer's `searchQuery` filters only the live-auction page.
- **Contact fields to keep off**: Rock & Dirt `includeSellerContact` defaults to false; keep it false.
- **Start fees that dominate small runs**: CarMax USD 0.10, MachineryZone USD 0.10, AuctionTime about USD 0.087, AutoScout24 about USD 0.074 and Caterpillar USD 0.05 per run. Put several URLs in one run where the Actor accepts them, instead of many small runs.
