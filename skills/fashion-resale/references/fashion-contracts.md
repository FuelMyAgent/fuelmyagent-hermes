# Fashion resale contracts

What to send to, and read from, `grailed-fashion-scraper` and `vestiaire-collective-scraper`. Paths in this file are relative to the `fashion-resale` skill folder. Field names are the Actors' own, read from their input and dataset schemas on 2026-12-17. Prices are in `../classifieds-search/references/price-table.md`; what may be shown is in `../classifieds-search/references/resale-rules.md`.

## Grailed: `grailed-fashion-scraper`

Grailed is a menswear and womenswear resale marketplace with prices in USD. It is the only fashion source with **sold prices**.

Active listings:

```json
{
  "query": "acne studios 1996 jeans",
  "department": "menswear",
  "sortBy": "lowestPrice",
  "includeSold": false,
  "maxResults": 20
}
```

Sold listings (a separate run):

```json
{
  "query": "acne studios 1996 jeans",
  "department": "menswear",
  "sortBy": "newest",
  "includeSold": true,
  "maxResults": 40
}
```

- `query` is a single string: designer, item or product name. Never omit it: the default "Rick Owens" search is billed up to 50 rows.
- `department`: `menswear` or `womenswear`; leave it out to search both.
- `condition`: one of `is_new`, `is_gently_used`, `is_used`, `is_not_specified` (one value only; leave it out for all).
- `minPrice` and `maxPrice`: whole USD. On sold runs, the Actor does not document whether they filter the sold price or the last asking price; leave them out of sold runs and filter `soldPrice` afterwards.
- `sortBy`: `relevance`, `newest`, `lowestPrice`, `highestPrice` or `mostPopular`. Whether `newest` orders sold rows by sale time is not documented; check `soldAt`.
- `includeSold: true` returns **only** sold listings; false returns only active listings. Comparing asking with sold prices needs two runs.
- There is no size or category input: put the size in the query or filter rows by `size` afterwards, and say so.
- `maxResults` accepts up to 1,000, but the largest run the README shows returned 100 rows. Expect about 100 at most and check `totalHits` and `stopReason` in `SUMMARY`.

Read: `listingId`, `title`, `url`, `price` (asking on active rows; **last asking price** on sold rows), `currency`, `sold`, `soldPrice`, `soldAt`, `designerNames`, `department`, `category`, `categoryPath`, `size`, `color`, `condition`, `styles`, `location` (the seller's country), `seller.ratingAverage`, `seller.ratingCount`, `seller.trustedSeller`, `photoCount`, `shippingRegions`, `createdAt`, `updatedAt`, `scrapedAt`.

Never show `seller.username` or `seller.id`.

Summary record: key-value store `SUMMARY` (outcome `DATA`, `PARTIAL` or `EMPTY`, stop reason, `totalHits`, pages fetched, warnings).

## Vestiaire Collective: `vestiaire-collective-scraper`

Vestiaire Collective is a luxury resale marketplace (bags, watches, jewelry, shoes and clothing). Asking prices only.

```json
{
  "query": "hermes kelly 28",
  "maxResults": 10,
  "includeDescription": false
}
```

- `query` is a single string, or `startUrls` with objects such as `[{"url": "https://www.vestiairecollective.com/women-bags/handbags/"}]` (search, category, designer or `.shtml` product URLs). `query` is ignored when `startUrls` is sent. Never send neither: the default "chanel bag" search is billed.
- The query matches loosely: a test run for "hermes kelly" on 2026-12-29 returned a Kelly belt, not a bag. Put the kind of item in the query ("hermes kelly bag"), keep only rows whose `category` fits, and say how many were dropped.
- **Always send `includeDescription: false`**: descriptions are the seller's own text.
- There are no country, currency, price, condition, sort or sold inputs. A filtered search page pasted by the user works, but which filter parameters the Actor keeps is not documented. Filter rows by price and condition afterwards and say so.
- The start fee is USD 0.10 per run on every tier, and the Actor is slow (about 30 seconds to over 2 minutes for a few products). Keep one run per search and a cap of 10 to 20.
- Leave `maxConcurrency` at its default.

Read: `productId`, `url`, `name`, `brand`, `model`, `category`, `price` (asking), `currency` (the storefront's; the Actor does not convert or let the plugin choose), `availability`, `condition` (for example "Very good condition", "Never worn"), `color`, `material`, `size`, `location` (the country it ships from), `onlineSince` (listing date when shown), `imageUrl`, `scrapedAt`.

Never show `sellerName` or `sellerUrl`; they are always returned and are personal data. `description` stays empty with `includeDescription: false`.

Summary record: key-value store `OUTPUT` (outcome `DATA`, `EMPTY`, `BLOCKED`, `REJECTED`, `FAILED` or `CONFIGURATION_ERROR`; stop reason; delivered and discovered counts; warnings).

## What neither source gives

- Authentication: neither Actor checks whether an item is genuine. Grailed and Vestiaire Collective have their own authentication programs; say so and do not vouch for any item.
- Original retail prices, discounts or price history.
- Sold prices on Vestiaire Collective.
