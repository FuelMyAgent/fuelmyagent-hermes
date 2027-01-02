# Source routing

Pick the Actor from the country and the need with the first matching row. "Actor" names the tool on the property-research MCP server. Prices are in `references/price-table.md`; inputs in `references/listing-contracts.md` and the contracts named in each section. Paths in this file are relative to the `property-search` skill folder.

## Homes for sale or to rent

| # | Country or area | Need | Actor | Notes |
|---|---|---|---|---|
| 1 | Texas (Houston region best) | for sale, with price, bedroom or type filters | `har-texas-real-estate-scraper` | cheapest US source with MLS number, tax, HOA, days on market and office phone; no rentals or sold |
| 2 | United States | for sale, for rent or sold, by city | `compass-scraper` | "City, ST"; agent name and phone; strongest in Compass metro areas |
| 3 | United States | Compass returned too few rows, a town outside Compass markets, a ZIP-code search, or the user asks for Trulia | `trulia-scraper` | about 11 times the Compass price per row: say so before a run over 10 rows |
| 4 | England, Scotland, Wales | for sale or to rent | `rightmove-market-intelligence` with `dataTypes` `BUY` or `RENT` | filters by price, bedrooms, type, radius; agent phone |
| 5 | United Kingdom | second source, EPC rating, broadband speed, nearby schools and stations, new homes or auctions | `onthemarket-scraper` | build the search URL; filter the rows yourself |
| 6 | Northern Ireland, or Ireland when the user accepts PropertyPal's partial coverage | sale, rent, commercial, new developments | `propertypal-scraper` | currency per row (GBP or EUR) |
| 7 | Spain, Portugal | sale or rent | `idealista-scraper` with `country` `es` or `pt` | location slug; price drops and price per m² |
| 8 | Italy | sale or rent | `immobiliare-it-scraper` | build the URL; agency phone; Idealista `country: "it"` is the second source |
| 9 | Germany | asking-price snapshot for a city | `immowelt-property-listings-scraper` | needs a search URL the user copies from immowelt.de; about 30 rows, no street or agent |
| 10 | Australia | sale, rent or sold | `domain-scraper` | suburb, state and postcode; agent phone and email |
| 11 | New Zealand | sale or rent | `realestate-au-nz-search` | region name or a realestate.co.nz search URL; no sold |
| 12 | United Arab Emirates | sale or rent | `dubizzle-search-detail-brokers` with `fetchDetails: true` | about USD 0.012 per listing (USD 0.003 without details) plus USD 0.017 per run; slow (browser) |
| 13 | Pakistan | sale, rent, plots | `zameen-com-scraper` | build the URL from the city ID table |

Not covered for listings: Saudi Arabia, Qatar, Bahrain, Egypt (brokerage contacts only, through `agent-broker-leads`), Canada, France, the Netherlands, and the rest of Europe and Asia. Say so plainly and do not route those requests to another country's Actor.

## Commercial property

| Country | Actor | Notes |
|---|---|---|
| United States | `crexi-commercial-real-estate-scraper` | sale or lease; cap rate, lease rate per sq ft per year, broker phone |
| Northern Ireland | `propertypal-scraper` with a `commercial-property-...` category | |
| Spain, Italy, Portugal | `idealista-scraper` with `propertyType` `offices`, `premises`, `garages`, `lands`, `storageRooms` or `buildings` | |
| UAE | `dubizzle-search-detail-brokers` with `propertyType: "commercial"` | |
| United Kingdom | `onthemarket-scraper`, keeping rows with `isCommercial: true` | thin; say so |

## Sold prices and market checks

These belong to the `sold-price-check` skill; contracts are in `../sold-price-check/references/sold-price-contracts.md` and in `references/listing-contracts.md`.

| Country or area | Actor | What it gives |
|---|---|---|
| England and Wales | `uk-land-registry-prices-scraper` | every registered sale since 1995 with full address, at USD 0.002 per sale; one year per run |
| United Kingdom (bedrooms, previous sale, yields; Scotland and Northern Ireland) | `rightmove-market-intelligence` with `dataTypes: ["SOLD"]`, optionally `includeMarketReport: true` | sold price with the previous sale and percentage change; the report adds median price, rent and indicative gross yield for USD 0.25 |
| New York City | `nyc-property-sales-scraper` | official Department of Finance sales of the last 12 months |
| United States, Compass markets | `compass-scraper` with `listingType: "sold"` | closing price, beds, baths, size |
| United States, elsewhere | `trulia-scraper` with a sold search URL | sold price (URL form not confirmed) |
| New Jersey, one parcel | `nj-property-tax-assessment-lookup` | last recorded sale and deed date of that parcel (can be decades old): not a comps feed |
| Australia | `domain-scraper` with `listingMode: "sold"` | sold date and often the price (many are withheld) |
| Everywhere else | none | say there is no sold-price source and offer current asking prices as a rough guide, labelled as asking prices |

## Property records

These belong to the `property-records` skill; contracts in `../property-records/references/records-contracts.md`.

| Area | Actor |
|---|---|
| Denton County TX, Los Angeles County CA, or any county with a public ArcGIS parcel layer URL | `county-property-records-api` |
| New Jersey (all 21 counties) | `nj-property-tax-assessment-lookup` |
| New York City (sales of a building or unit in the last 12 months) | `nyc-property-sales-scraper` with `addressContains` |
| Building permits: Chicago, San Francisco, Austin, Seattle, New York City | `building-permit-lead-scraper` |

## Agents and brokers

These belong to the `agent-broker-leads` skill; contracts in `../agent-broker-leads/references/agent-contracts.md`.

| Country | Actor | Contact fields |
|---|---|---|
| United States (residential) | `fast-realtor-agents-api-scraper` | phone, website, office address, sales in the last 12 months, rating; email almost never |
| United States (commercial) | `crexi-commercial-real-estate-scraper` | broker name, company, phone |
| UK | `rightmove-market-intelligence` with `dataTypes: ["AGENT"]` | branch phone, address, Rightmove page |
| Northern Ireland | `propertypal-scraper` (agent on each listing) | office phone, website |
| Italy | `immobiliare-it-scraper` with `/agenzie-immobiliari/<city>/` | agency phone, address, website, active listings |
| Australia | `domain-scraper` (agent on each listing) | agent phone and email |
| New Zealand | `realestate-au-nz-search` (agent on each listing) | agent phone, agency |
| UAE, Egypt, Bahrain, Qatar, Saudi Arabia | `propertyfinder-brokers-emails` | brokerage email and phone |
| UAE listing agents | `dubizzle-search-detail-brokers` (listings with `fetchDetails: true`) | agency, phone when shown |
| Spain, Portugal | `idealista-scraper` | agency name and Idealista page only |

## Neighborhood data (United States; air quality worldwide)

These belong to the `neighborhood-report` skill; contracts in `../neighborhood-report/references/neighborhood-contracts.md`.

| Section | Actor | Input |
|---|---|---|
| Crime | `fbi-crime-data-scraper` | state, or the local police agency's FBI ORI when confirmed |
| Schools | `greatschools-scraper` | "City, ST" |
| Air quality (worldwide) | `waqi-air-quality-scraper` | city name or coordinates |
| Internet providers | `internet-providers-by-zip-scraper` | 5-digit ZIP code |
| Income, home value, rent, population | `us-census-bureau-scraper` | ZIP code tabulation area |
| Construction activity (5 cities) | `building-permit-lead-scraper` | city preset and ZIP codes, contacts off |

For a UK address, OnTheMarket property pages with `responseFormat: "detailed"` list nearby schools, stations and broadband speed; add WAQI for air quality.
