# Stay contracts: Hostelz and Tripadvisor

Exact inputs and outputs, read from the live Apify schemas and READMEs on 2026-12-17. Paths in this file are relative to the `stay-finder` skill folder; the other skills read it as `../stay-finder/references/stay-contracts.md` (the Tripadvisor contract also serves restaurants and attractions). Prices are only in `../fare-compare/references/price-table.md`. Neither Actor checks availability for dates, books, or signs in.

## Hostelz: `hostelz-hostel-listings-scraper`

Public Hostelz.com hostel listings, worldwide, by city or URL. **No dates, no availability, no individual reviews**: prices are the ranges Hostelz shows on its pages.

Input:
```json
{"locations": ["Czech-Republic/Prague"], "maxResults": 15, "maxPages": 1, "includeDetails": false}
```
- `locations` (up to 20): Hostelz city pages in `Country/City` form, spelled as in Hostelz URLs with hyphens for spaces, for example `Thailand/Bangkok`, `Czech-Republic/Prague`, `England/London`, `Spain/Barcelona`, `Portugal/Lisbon`, `USA/New-York-City`.
- or `startUrls`: city pages `https://www.hostelz.com/hostels/<Country>/<City>`, district pages, or hostel pages `https://www.hostelz.com/hostel/<id>-<Name>`. Hostelz search and booking links are rejected.
- Send one of the two (what happens with both empty is not documented).
- `maxResults` 1-500 across all locations: **the default is 1**, so always send it (this plugin's default 10). `maxPages` 1-20 per city (default 1; a page lists up to 55 hostels). `includeDetails` (default false; true opens each hostel page for the full address, description and amenities, with no extra charge but slower).

Output row: `name`, `url` (the hostel's Hostelz page: the link to give the user), `country`, `city`, `neighborhood` (often filled from the city page; more often with `includeDetails`), `address`, `latitude`, `longitude`, `rating` (**out of 10**), `reviewCount`, `priceText` (the range Hostelz shows, for example "$6 - $26"; per bed or per room is not stated, and it is not a price for the user's dates; null when Hostelz shows no price for the hostel, as on the row returned in the 2026-12-17 smoke test, so show "not shown"), `currency` (null with it), `description`, `amenities`, `imageUrl`, **`scrapedAt`** (UTC), `warnings`. Key-value record `OUTPUT` (status such as `COMPLETED` or `NOTFOUND`; `targets[].listedOnSite` is how many listings Hostelz reports for the city). A misspelled city ends `NOTFOUND` and pays only the start fee.

## Tripadvisor: `tripadvisor-review-hospitality-leads`

Tripadvisor hotels, restaurants and attractions: traveler rating 1-5, review count, star breakdown, address and type, from a keyword search in a place or from listing URLs. The Store names this Actor "Hospitality Leads" and its charge "Hospitality lead returned"; this plugin uses it **only for ratings** of places to stay, eat and visit, and the charge is per listing returned. It collects no phones, websites or emails (always null). No coordinates, opening hours, nightly prices or availability.

Input:
```json
{"searchQueries": ["hotels in Lisbon"], "hospitalityType": "hotel", "maxResults": 10, "maxPagesPerInput": 1, "includeReviews": false, "maxReviewsPerListing": 0}
```
- `searchQueries` (keyword searches): **always name the place after "in"**, for example "boutique hotels in Lisbon", "seafood restaurants in San Diego", "museums in Lisbon". The place after "in" sets the area; a query without one searches `location`, which **defaults to "New York"**. Also send `location` with the same place (add the region or country when the name is ambiguous: "Austin, Texas", "Bali, Indonesia").
- or `startUrls`: listing pages (`Hotel_Review-g…-d…`, `Restaurant_Review-…`, `Attraction_Review-…`) on any Tripadvisor domain; city list pages (`Hotels-g…`, `Restaurants-g…`, `Attractions-g…`) run as a search for their place. `startUrls` overrides `searchQueries`. Review-page links (`ShowUserReviews…`) are not supported.
- `hospitalityType` `all`, `hotel`, `restaurant` or `attraction` (filters searches; never the URLs you give).
- `maxResults` 1-100 (**default 20**; this plugin's default 10); `maxPagesPerInput` 1-10 (pages of up to 30 listings; default 2; this plugin's default 1 for up to 30 listings).
- `includeReviews` (**default true**) and `maxReviewsPerListing` 0-10 (default 3): this plugin sends `includeReviews: false` and `maxReviewsPerListing: 0` by default, because reviews carry reviewer display names. When the user asks what reviewers say, send `includeReviews: true` with `maxReviewsPerListing` 3 (no extra charge) and follow the review rules in `../fare-compare/references/travel-rules.md`.

Output row: `listingUrl` (the Tripadvisor page: the link to give the user), `name`, `type` (`hotel`, `restaurant`, `attraction`, `other`), `location`, `address` (null when only search data was available), `rating` (1-5), `reviewCount`, `ratingDistribution` (reviews per star, 1 to 5), `searchRank`, `isSponsored` (a paid placement in the search: say so when true), `priceLevel` (for example "$$ - $$$", mostly restaurants; not a nightly price), `categories`, `latestReviews[]` (`title`, `text`, `author`, `date`, `rating`, `dateOfVisit`, `ownerResponse`; **never show `author`, or an owner reply that names someone**), `sourceQuery`, **`scrapedAt`** (titled "Collected at"; the schema does not document its zone, but it came back as UTC ending in `Z` in the 2026-12-17 smoke test), `warnings`. Key-value records `OUTPUT` and `SUMMARY` (status `SUCCEEDED`, `EMPTY`, `FAILED` or `REJECTED`; each search with its resolved location; warnings: when a place name exists in several places, the Actor picks the best known one and names the others here). A listing whose page cannot be read is still saved (and charged) with name, rating and review count only.
