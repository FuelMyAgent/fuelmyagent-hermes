# LiveAuctioneers contract

What to send to, and read from, `liveauctioneers-scraper`. Paths in this file are relative to the `collectibles-auctions` skill folder. Field names are the Actor's own, read from its input and dataset schemas on 2026-12-17. Prices are in `../classifieds-search/references/price-table.md`; what may be shown is in `../classifieds-search/references/resale-rules.md`.

LiveAuctioneers lists lots from many auction houses: art, antiques, jewelry, watches, coins, furniture, toys and other collectibles. One row is one lot.

## Upcoming, live and online lots

```json
{
  "searchQueries": ["mid-century teak sideboard"],
  "maxResults": 20,
  "maxPages": 1,
  "includeDetails": false
}
```

- `searchQueries` (array) returns **upcoming, live and online lots only**, as the README says. Several keywords may share one run.
- Always send `maxResults`: the default is 100 lots.
- `maxPages` is per search (24 lots a page; 1 to 20).
- `includeDetails` adds the auction house's lot description and condition report (often empty) at the same price per lot. Keep it false unless the user asks about condition; when true, summarize the condition report in a few words and never copy the description.
- Leave `requestTimeoutSecs` at its default.

## Past price results (sold lots)

```json
{
  "startUrls": [{ "url": "https://www.liveauctioneers.com/search/?keyword=mid-century%20teak%20sideboard&status=archive" }],
  "maxResults": 20,
  "maxPages": 1,
  "includeDetails": false
}
```

- Sold results come **only** from a `/search/` URL with `status=archive` in `startUrls`; the keyword goes in `keyword=`, URL-encoded. A test run on 2026-12-29 confirmed this form: it returned a past lot with `priceType` `salePrice` and `auctionStatus` `done`. Rows from a URL have an empty `searchQuery`. If a run returns zero rows or an error, say so and offer a shorter keyword.
- The README documents only the `keyword` and `status=archive` parameters; never add others (category, date or price parameters are not documented).
- An empty search (no keyword and no URL) is not documented: always send one.

## Output fields to read

| Field | Meaning |
|---|---|
| `itemId`, `lotNumber` | lot IDs |
| `title`, `category` | lot title and category path (for example "Jewelry > Watches > Pocket Watches") |
| `auctionTitle`, `auctionId`, `auctionStatus` | the sale the lot belongs to and its catalog status |
| `saleStartAt`, `saleEndAt` | **estimated** start and end times, UTC |
| `price`, `priceType` | `salePrice` (price result of a past lot), `leadingBid` (current bid) or `buyNow` |
| `currency` | the currency the lot is sold in |
| `lowEstimate`, `highEstimate` | the auction house's estimate |
| `leadingBid`, `bidCount` | current bid and number of bids; `leadingBid` 0 with `bidCount` 0 means no bid yet, not a price of 0 |
| `buyNowPrice` | buy-now price; 0 means none |
| `sellerRating`, `sellerReviewCount` | the auction house's rating on LiveAuctioneers |
| `location`, `countryCode` | lot city and region, country |
| `url`, `sourceUrl`, `searchQuery` | lot link and where it came from |
| `condition` | condition report, only with `includeDetails` |
| `scrapedAt` | fetched time, UTC |
| `warnings` | extraction notes |

Never show `sellerName` or `sellerId` (the auction house, a business, is still left out under the plugin's rule of showing no seller names; the lot link names it), and never copy `description`.

## Labels

- `salePrice`: "price result". Whether it includes the buyer's premium is not documented; say so.
- `leadingBid`: "leading bid at <fetched time>", with `bidCount` and `saleEndAt`. It is not what the lot will sell for.
- `buyNow`: "buy-now price".
- Estimates: "auction house estimate <low> to <high>", never a price.
- A lot with no bid, or one that passed unsold, has no price to show (there is no unsold flag). List it as "no price shown" and leave it out of every figure.

Summary record: key-value store `OUTPUT` (status, lots collected and charged, stop reason, failed requests, warnings).
