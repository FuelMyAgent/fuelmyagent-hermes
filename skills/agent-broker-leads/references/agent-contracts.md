# Agent and broker Actor contracts

The two directory Actors below return agents or brokerages rather than listings, read on 2026-12-17 from their live schemas; neither was run through the plugin before release. Agents on listings (Compass, HAR, Rightmove `AGENT`, OnTheMarket, PropertyPal, Immobiliare.it agency directories, Domain, realestate.co.nz, Dubizzle, Crexi) are in `../property-search/references/listing-contracts.md`, and every price is in `../property-search/references/price-table.md`. Paths in this file are relative to the `agent-broker-leads` skill folder. Tool names are `muhammadafzal--<slug>`, possibly with a server prefix, underscores or a shortened suffix.

---

## Realtor.com agent directory, United States: `fast-realtor-agents-api-scraper`

Real estate agents from Realtor.com's public agent directory by city or ZIP code: brokerage, rating and reviews, sales in the last 12 months, price range of their sales, and with profile details the phone, website, office address, languages, specialties and service areas.

Input:
```json
{"locations": ["Austin, TX", "78704"], "maxResults": 25, "includeProfileDetails": true}
```
- `locations`: up to 50 US "City, ST" or ZIP code strings. **Default `["Austin, TX"]`**: always send it.
- `startUrls`: up to 50 Realtor.com agent-directory URLs (`https://www.realtor.com/realestateagents/New-York_NY`); they replace `locations`. Listing URLs are refused.
- `maxResults`: 1 to 5,000 (default 25), agents across all locations.
- `includeProfileDetails` (default false): extra lookups per agent for phone, website, office address, languages, specialties and service areas, at no extra charge. Send `true` when the user wants contact details.
- `maxConcurrency`: leave at the default.

Dataset row: `agentId`, `name`, `profileUrl`, `photoUrl`, `brokerage`, `officeAddress`, `phone`, `email` (almost always null: the directory does not publish emails), `website`, `rating` (1 to 5), `reviewCount`, `testimonialCount`, `salesLast12Months`, `priceRangeMin`, `priceRangeMax`, `priceRangeText` ("$180k - $1.75M"), `languages[]`, `specialties[]`, `serviceAreas[]`, `recentSalesLocations[]`, `locationQuery`, `sourceUrl`, `scrapedAt`. The Actor's run notes report saved agents, blocked requests and warnings; the record name is not documented, so read the run's status message when fewer agents than requested come back.

---

## Property Finder brokerages, Gulf and Egypt: `propertyfinder-brokers-emails`

The Property Finder broker directory for the UAE, Egypt, Bahrain, Qatar and Saudi Arabia: one row per brokerage with its public email and phone. Brokerages only, no individual agents (Property Finder no longer publishes agent contacts) and no listings.

Input:
```json
{"countries": ["ae"], "maxResults": 50, "maxPagesPerCountry": 3}
```
- `countries`: any of `ae` (UAE), `eg` (Egypt), `bh` (Bahrain), `qa` (Qatar), `sa` (Saudi Arabia). **Empty means all five**, with `maxResults` shared evenly: always send the market the user asked for.
- `maxResults`: 1 to 1,000 (default 50), shared across the markets.
- `maxPagesPerCountry`: 1 to 50 (default 3). A page lists 20 brokerages, about 19 of them with an email, so the default stops at about 57 per market: send `ceil(maxResults / 19)` pages per market.
- `searchUrls`: Property Finder broker-directory URLs (`https://www.propertyfinder.ae/en/find-broker/search?page=5`) instead of `countries`; a plain directory URL is paged from that page.

Dataset row: `recordType` (always `broker`), `country`, `brokerName`, `brokerUrl`, `agentName` (always null), `email` (lower case), `allEmails[]`, `phone` (international format, +971...), `website` (always null), `sourceUrl`, `scrapedAt`. The directory is not filtered by city or speciality: the rows are the brokerages in the order the directory lists them.
