# Restaurant contracts: OpenTable and Tabelog

Exact inputs and outputs, read from the live Apify schemas and READMEs on 2026-12-17. Paths in this file are relative to the `restaurant-finder` skill folder; the other skills read it as `../restaurant-finder/references/restaurant-contracts.md`. Tripadvisor restaurants use the contract in `../stay-finder/references/stay-contracts.md` with `hospitalityType: "restaurant"`. Prices are only in `../fare-compare/references/price-table.md`. Neither Actor books a table, returns open time slots, or signs in.

## OpenTable: `opentable-scraper`

OpenTable restaurants by city, neighborhood, cuisine or name, or by restaurant URL, wherever OpenTable has coverage (examples are mostly US cities, plus London and Toronto). Very reliable (about 99.95 percent of runs succeeded in the 30 days before 2026-12-17).

Input:
```json
{"searchTerms": ["Italian Chicago"], "maxResults": 10, "sortBy": "web_conversion", "includeReviews": false}
```
- `searchTerms` (free text, each paginated separately; several terms share the run's cap): a city, neighborhood, cuisine or restaurant name, for example "New York", "Italian Chicago", "sushi San Francisco". Always include the place.
- or `startUrls`: restaurant pages `https://www.opentable.com/r/<slug>` or `https://www.opentable.com/restaurant/profile/<id>`. Use these when the user names specific restaurants.
- Send one of the two.
- `maxResults` (**default 20**; this plugin's default 10); `priceBands` (`"1"` to `"4"`; in the US 2 is "$30 and under", 3 is "$31 to $50", 4 is "$50 and over"; searches only); `sortBy` `web_conversion` (featured, default) or `distance`.
- `includeReviews` (default false; keep it false unless the user asks what diners say) and `maxReviewsPerRestaurant` 1-500 (**default 20**, each review billed): with reviews on, always send `maxReviewsPerRestaurant` 3 to 5.
- **No date, time or party-size input**: OpenTable ranks searches for a party of 2 at 7 pm two weeks ahead, and the Actor returns no time slots or availability.

Output row: `name`, `url` (the OpenTable page, where the user can check tables and book themselves), `rating` (1-5) with `ratingFood`, `ratingService`, `ratingAmbience`, `ratingValue`, `ratingNoise`, `reviewCount`, `totalReviewCount`, `primaryCuisine`, `cuisines`, `priceTier` (1-4), `priceRange` (the band label, for example "$31 to $50"), `address` (`line1`, `city`, `state`, `postCode`, `country`), `latitude`, `longitude`, `neighborhood`, `metro`, `phoneNumber`, `website`, `hoursOfOperation`, `diningStyle`, `dressCode`, `features` (`outdoor`, `bar` ...), `hasTakeout`, `topReviewText`, `recentReservationCount`, `reviews[]` (with `reviewerName`, `reviewerInitials`, `reviewerLocation`: **never shown**), **`scrapedAt`**, `sourceUrl`. In a plain search, sub-ratings, hours, dress code and similar profile fields are usually null; they are filled for URL lookups or when reviews are on. Key-value record `SUMMARY` (outcome `DATA`, `EMPTY`, `BLOCKED` or `REJECTED`; counts).

## Tabelog: `tabelog-japan-restaurant-scraper`

Tabelog (Japan only): restaurant search, area, ranking and detail pages. **URLs only**: there is no text field for a city or cuisine.

Input:
```json
{"startUrls": [{"url": "https://tabelog.com/en/tokyo/C13113/rstLst/ramen/"}], "maxResults": 10, "maxPages": 1, "enrichDetails": true, "responseFormat": "detailed"}
```
- `startUrls` (**default: a Shibuya ramen search, billed when the field is missing**): documented patterns are a search page `https://tabelog.com/en/<prefecture>/<area code>/rstLst/<cuisine>/` (for example `https://tabelog.com/en/tokyo/C13113/rstLst/ramen/`) and a restaurant page `https://tabelog.com/en/<prefecture>/<A-code>/<A-subcode>/<restaurantId>/`. Area codes are Tabelog's own (`C13113` is Shibuya): the plugin cannot build a URL for an area it has no code for, so ask the user to paste the Tabelog search URL for the area and cuisine they want, as the Actor's README suggests. Japanese-language URLs are read from the English page with the same path.
- `maxResults` 1-1,000 across all URLs (**default 25**; this plugin's default 10); `maxPages` 1-100 (default 5; this plugin's default 1); `enrichDetails` (default true: opens each restaurant page for address, hours, prices and coordinates; no extra charge); `responseFormat` `concise` or `detailed` (default; this plugin sends `detailed`, because which fields `concise` drops is not documented and features, hours and phone may be among them).

Output row: `name`, `nameJapanese`, `url` (the Tabelog page), `area`, `address`, `postalCode`, `phone` (the restaurant's public number), `cuisine` (a list, for example `["Ramen", "Tsukemen (Dipping noodles)"]`), `rating` (Tabelog's aggregate rating, for example 3.57; its scale is not documented), `reviewCount`, `priceLunch` and `priceDinner` (budget text in yen, for example "JPY 1,000 - JPY 1,999" on the English pages; null when not shown), `priceRange`, `reservationAvailable` (only that a reservation link was present; not availability), `openingHours`, `closedDays`, `latitude`, `longitude`, `features`, **`scrapedAt`** (UTC), `warnings` (a challenge page is reported here). No review text. Key-value record `OUTPUT` (counts, warnings).
