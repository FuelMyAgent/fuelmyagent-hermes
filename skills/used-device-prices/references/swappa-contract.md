# Swappa contract

What to send to, and read from, `swappa-listings-scraper`. Paths in this file are relative to the `used-device-prices` skill folder. Field names are the Actor's own, read from its input and dataset schemas on 2026-12-17. Prices are in `../classifieds-search/references/price-table.md`; what may be shown is in `../classifieds-search/references/resale-rules.md`.

## Input

```json
{
  "startUrls": [{ "url": "https://swappa.com/listings/apple-iphone-15?carrier=unlocked" }],
  "maxResults": 20,
  "maxPages": 3,
  "includeDetails": false
}
```

- `startUrls` is required and is the only search input. It takes Swappa **product pages**, `https://swappa.com/listings/<product-slug>` (filters in the query string are kept), or single listing pages, `https://swappa.com/listing/view/LA...`. Search and account URLs are rejected. There is no keyword field.
- Two product pages are confirmed: `https://swappa.com/listings/apple-iphone-15?carrier=unlocked` (documented by the Actor) and `https://swappa.com/listings/apple-iphone-14-pro?carrier=unlocked` (a test run on 2026-12-29 returned an unlocked iPhone 14 Pro). The only filter to send is `carrier=unlocked`; other filter names (storage, condition, color, sort) are not documented.
- **Other iPhones**: build the page in the same form, `https://swappa.com/listings/apple-iphone-<model>` with the model in lowercase and hyphens (for example `apple-iphone-13-mini`), plus `?carrier=unlocked` when the user wants an unlocked phone. Only the two pages above are confirmed, so for any other iPhone tell the user the address is a guess, use a cap of 5 for the first run, and check `productName` in the rows. If the rows are another model, or there are none, do not present them; ask for a pasted page.
- **Every other device needs a pasted page** (Samsung, Google and other phones, tablets, laptops, watches): no address form is confirmed for them, so never build one. Ask the user to open the model's page on swappa.com, set filters there (carrier, storage, condition) and paste the address; send it as given. A pasted page is also the way to filter by storage or condition.
- Never omit `startUrls`: the default is the unlocked iPhone 15 page, billed up to 20 rows.
- `maxResults` (max 500) is shared across URLs; `maxPages` (1 to 20) is per product page.
- Keep `includeDetails` false. Details add the seller's description, damage notes and dates, and the plugin needs none of them for a price comparison.
- The Actor's own tests used phone pages. Tablets, laptops, watches and consoles may work if the URL is a `swappa.com/listings/...` product page; use a cap of 5 for the first try and say these categories are untested.
- A run takes about 90 seconds for 20 rows.

## Output fields to read

| Field | Meaning |
|---|---|
| `listingId` | Swappa listing ID |
| `productName`, `brand`, `modelNumber` | device |
| `storage`, `color`, `carrier` | variant; filled when the listing card shows them |
| `condition` | Swappa's grade as given, for example `Mint`, `Good` or `Fair` |
| `batteryHealthPercent` | battery health when shown |
| `price`, `currency` | **asking price** of an active listing (USD) |
| `priceValidUntil` | metadata date for the price, not a sale date; do not show it as one |
| `availability` | for example `InStock` |
| `featured`, `listingBadges` | Swappa's own badges |
| `paymentMethods` | as shown |
| `sellerRating`, `sellerRatingCount` | the seller's rating summary; may be shown as "seller rated 4.9 from 120 ratings" without the name |
| `sellerLocation` | ships-from city and state; show city and state only |
| `detailUrl`, `sourceUrl` | listing link and the product page it came from |
| `scrapedAt` | fetched time |
| `warning`, `detailEnriched` | extraction notes |

Never show `sellerName`, `sellerProfileUrl` or `headline` (free text written by the seller). `description`, `damageDescription` and the `date...` fields are filled only with details, which the plugin keeps off.

## What Swappa cannot give

- **No sold prices**: the Actor returns active listings only. Every Swappa figure is an asking price.
- No IMEI, blacklist, lock or carrier-financing check. Tell the user to check these on Swappa and with the carrier before buying.
- No markets outside the US are documented (all examples are US cities and USD).

Summary record: key-value store `OUTPUT`.
