# Price table

This is the only price list for the plugin. Every skill works out costs from this file. The prices are Apify Store pay-per-event prices on the FREE tier, read from each Actor's live listing on 2026-12-17 and again on 2027-01-02. Paid Apify plans pay the same or less: up to about 20 percent less on the top tiers for most Actors, and up to 40 percent less for a few. All Actors belong to Apify user `muhammadafzal`.

A record is charged when it is written to the dataset. Every run also charges one start event per started GB of the Actor's default memory, and every Actor below uses one event at its default memory. A search that finds nothing charges only the start event. Several Actors say they skip duplicate or invalid records without charging, but not all document it, so estimate on the full count.

Always estimate as **runs × start fee + records × price per record**. A run response can include usage or cost fields (for example `usageTotalUsd`). Those are Apify's internal platform usage, not what the run is billed at, so never report them as the cost.

## Listings

| Actor (tool slug) | Source | Charged per | Price per record | Start fee per run | Result cap field (default) | Example |
|---|---|---|---|---|---|---|
| `compass-scraper` | Compass (US) | listing | USD 0.005219 | USD 0.006251 | `maxResults` (default **1**) | 20 listings: about USD 0.11 |
| `har-texas-real-estate-scraper` | HAR.com (Texas) | listing | USD 0.004 | USD 0.005 | `maxResults` (20) | 20 listings: about USD 0.09 |
| `trulia-scraper` | Trulia (US) | property | USD 0.060001 | USD 0.010001 | `maxResults` (25) | 20 properties: about USD 1.21 |
| `crexi-commercial-real-estate-scraper` | Crexi (US commercial) | listing | USD 0.002 | USD 0.005 | `maxResults` (20) | 20 listings: about USD 0.05 |
| `rightmove-market-intelligence` | Rightmove (UK) | listing, sold price or agent branch; plus USD 0.250001 per run for the market report when `includeMarketReport` is true (its default) | USD 0.005001 | USD 0.006251 (default memory 512 MB: one event) | `maxResultsPerType`, per type **and** per location (25) | 20 for sale + 20 sold, no report: about USD 0.21; with the report: about USD 0.46 |
| `onthemarket-scraper` | OnTheMarket (UK) | listing | USD 0.003001 | USD 0.006251 | `maxResults` (100) | 30 listings: about USD 0.10 |
| `propertypal-scraper` | PropertyPal (Northern Ireland, some Ireland) | listing | USD 0.002 | USD 0.00625 | `maxItems` (20) | 20 listings: about USD 0.05 |
| `idealista-scraper` | Idealista (Spain, Italy, Portugal) | listing: USD 0.002001 from search results, or USD 0.003001 instead when `fetchDetails` is true | see previous column | none charged by the current build (USD 0.01374 is defined; budget it if a run shows one) | `maxItems` (100) | 50 listings: about USD 0.10 |
| `immobiliare-it-scraper` | Immobiliare.it (Italy) | listing or agency | USD 0.005001 | USD 0.007227 | `maxResults` (20) | 25 listings: about USD 0.13 |
| `immowelt-property-listings-scraper` | Immowelt (Germany) | listing | USD 0.003001 | USD 0.006251 | `maxResults` (20) | 30 listings: about USD 0.10 |
| `domain-scraper` | Domain.com.au (Australia) | listing | USD 0.002001 | USD 0.006251 | `maxListings` (20) | 20 listings: about USD 0.05 |
| `realestate-au-nz-search` | realestate.co.nz (New Zealand) | listing | USD 0.005001 | USD 0.006251 | `maxResults` (25) | 20 listings: about USD 0.11 |
| `dubizzle-search-detail-brokers` | Dubizzle (UAE) | listing: USD 0.012 with `fetchDetails: true`; USD 0.003 for a plain search row or a broker row | see previous column | USD 0.017069 | `maxResults` (default **1**) | 20 detailed listings: about USD 0.26 (20 plain search rows: about USD 0.08) |
| `zameen-com-scraper` | Zameen.com (Pakistan) | listing | USD 0.005 | USD 0.005 | `maxResults` (10) | 25 listings: about USD 0.13 |

## Sold prices, records and permits

| Actor (tool slug) | Source | Charged per | Price per record | Start fee per run | Result cap field (default) | Example |
|---|---|---|---|---|---|---|
| `uk-land-registry-prices-scraper` | HM Land Registry Price Paid (England and Wales) | sale | USD 0.002001 | USD 0.006251 | `maxResults` (100) | 100 sales: about USD 0.21 |
| `nyc-property-sales-scraper` | NYC Department of Finance rolling sales | sale | USD 0.002001 | USD 0.006251 | `maxResults` (100) | 100 sales: about USD 0.21 |
| `nj-property-tax-assessment-lookup` | New Jersey MOD-IV tax list | parcel | USD 0.02 | USD 0.005 | `maxResults` (100) | 10 parcels: about USD 0.21 |
| `county-property-records-api` | Denton County TX, Los Angeles County CA, or a public ArcGIS parcel layer | parcel | USD 0.049 | USD 0.005 | `maxResults` (25) | 5 parcels: about USD 0.25 |
| `building-permit-lead-scraper` | Chicago, San Francisco, Austin, Seattle and New York City open data | permit | USD 0.005 | USD 0.005 | `maxResults` (100) | 20 permits: about USD 0.11 |

## Agents and brokers

| Actor (tool slug) | Source | Charged per | Price per record | Start fee per run | Result cap field (default) | Example |
|---|---|---|---|---|---|---|
| `fast-realtor-agents-api-scraper` | Realtor.com agent directory (US) | agent | USD 0.005001 | USD 0.006251 | `maxResults` (25) | 25 agents: about USD 0.13 |
| `propertyfinder-brokers-emails` | Property Finder brokerages (UAE, Egypt, Bahrain, Qatar, Saudi Arabia) | brokerage | USD 0.005001 | USD 0.006251 | `maxResults` (50), with `maxPagesPerCountry` (3) | 50 brokerages: about USD 0.26 |

Listing agents also come with listings from Compass, HAR, Rightmove, OnTheMarket, PropertyPal, Immobiliare, Domain, realestate.co.nz, Dubizzle and Crexi at the listing prices above.

## Neighborhood data

| Actor (tool slug) | Source | Charged per | Price per record | Start fee per run | Result cap field (default) | Example |
|---|---|---|---|---|---|---|
| `fbi-crime-data-scraper` | FBI Crime Data Explorer | year × offense row | USD 0.002001 | USD 0.006251 | `maxResults` (100) | 2 offenses × 3 years: about USD 0.02 |
| `greatschools-scraper` | GreatSchools | school | USD 0.012001 | USD 0.006251 | `maxResults` (10) | 10 schools: about USD 0.13 |
| `waqi-air-quality-scraper` | World Air Quality Index | station | USD 0.005001 | USD 0.006251 | `maxResults` (10) | 1 station: about USD 0.01 |
| `internet-providers-by-zip-scraper` | BroadbandNow | provider at a location | USD 0.003 | USD 0.005 | `maxItems` (50) | 1 ZIP code, about 12 providers: about USD 0.04 |
| `us-census-bureau-scraper` | US Census Bureau API | geography row | USD 0.002001 | USD 0.006251 | `maxResults` (1000) | 1 ZIP code: about USD 0.01 |

A standard US neighborhood report for one ZIP code (crime for 2 offenses over 3 years, 10 schools, internet providers, 1 Census row) costs about USD 0.20, or about USD 0.30 with 20 recent building permits. Air quality, when the user asks for it, adds about USD 0.01.

## Defaults that cost money

Several Actors pick a default when a field is left out, and the default is billed. Always send the cap and the place:

- `compass-scraper` and `dubizzle-search-detail-brokers` default to **1** result: always send `maxResults`.
- `rightmove-market-intelligence` defaults to all four data types, 25 records each, and the USD 0.25 market report: send `dataTypes`, `maxResultsPerType` and `includeMarketReport` every time.
- `dubizzle-search-detail-brokers` charges USD 0.012 for a listing with `fetchDetails: true` and USD 0.003 without: leave the details out when price, type, bedrooms, bathrooms and size are enough.
- `waqi-air-quality-scraper` fetches and bills Shanghai unless `locations` names a place, and while its publisher's WAQI token is unset it also ignores `coordinates` and bills Shanghai: send a city name in `locations`, never `coordinates`.
- `us-census-bureau-scraper` returns every state (about 52 rows) unless `for` is sent.
- `propertyfinder-brokers-emails` reads all five markets when `countries` is empty.

Default places when no location is sent: Compass Boston, HAR Houston, Trulia Atlanta, Realtor.com agents Austin, Rightmove London, OnTheMarket London, Land Registry postcode NG8, Idealista Madrid, Immobiliare Rome, Immowelt all of Germany, Zameen Lahore, Dubizzle Dubai, NYC sales Manhattan, county records Denton County with a sample address, building permits Chicago, FBI California.
