# Watch format

The saved-watch file and the watch report layout. Paths in this file are relative to the `resale-watch` skill folder. Inputs come from `../classifieds-search/references/classifieds-contracts.md`, `../used-device-prices/references/swappa-contract.md`, `../fashion-resale/references/fashion-contracts.md`, `../collectibles-auctions/references/liveauctioneers-contract.md`, `../rare-book-search/references/vialibri-contract.md` and `../estate-sale-finder/references/estate-sale-contract.md`; costs from `../classifieds-search/references/price-table.md`.

## Saved watch file

One JSON file per watch, in the user's working folder: `resale-watch-<name>.json` (`<name>` lowercase with hyphens, for example `herman-miller-aeron-seattle`). In a chat app without a working folder, give the user the file to download and ask them to attach it next time.

```json
{
  "name": "herman-miller-aeron-seattle",
  "description": "Herman Miller Aeron chairs under USD 500 on Craigslist Seattle and OfferUp",
  "createdOn": "2026-12-17",
  "runs": [
    {"actor": "craigslist-scraper", "input": {"city": "seattle", "categories": ["sss"], "searchKeywords": ["herman miller aeron"], "maxResults": 20}},
    {"actor": "offerup-us-marketplace-scraper", "input": {"searchQueries": ["herman miller aeron"], "maxResults": 20, "maxPagesPerQuery": 1, "includeDetails": false}}
  ],
  "filters": {"maxPrice": 500, "currency": "USD", "place": "Seattle", "exclude": ["parts", "wanted"]},
  "approvedBudgetPerRunUsd": 0.27,
  "lastRunOn": "2026-12-17",
  "lastRunCounts": {"craigslist-scraper": 14, "offerup-us-marketplace-scraper": 20},
  "seen": {
    "craigslist-scraper:https://seattle.craigslist.org/...": {"firstSeen": "2026-12-17", "lastSeen": "2026-12-17", "item": "Herman Miller Aeron size B", "price": 375, "currency": "USD", "kind": "asking", "status": null, "location": "Capitol Hill", "url": "https://seattle.craigslist.org/..."}
  },
  "history": [{"date": "2026-12-17", "returned": 34, "matching": 19, "new": 19, "estimatedCostUsd": 0.27}]
}
```

- `runs`: the exact Actor inputs, so every re-run asks the same question. Always include the search field, the place and the cap. Where the source can sort by newest, use it, so new listings come first and are not cut off by the cap: Wallapop `sortBy: "newest"` (`closest` when the watch is for one place, since `newest` returns rows from all of Spain), Bonanza `sortBy: "newest"`, Grailed `sortBy: "newest"`, viaLibri `sort: "added.desc"`. Craigslist, OfferUp, Kijiji, Gumtree, Ricardo, Chợ Tốt, Swappa, Vestiaire Collective, LiveAuctioneers and the estate-sale finder have no documented sort input: the cap applies in the site's own order. Vestiaire Collective's USD 0.10 start fee makes it costly to watch often; say so.
- `filters`: applied to the rows after each run, the same way every time (price with its currency, place, condition, size or storage, words to exclude).
- `lastRunCounts`: rows returned per Actor on the last run, to know whether a search was complete (fewer rows than the cap) or cut off by the cap.
- `seen`: key `<actor>:<id>`, where the id is `listingId` (OfferUp, Kijiji, Gumtree, Wallapop, Ricardo, Chợ Tốt, Swappa, Grailed), `marketplaceListingId` (viaLibri, whose `listingId` changes with every search), `itemId` (Bonanza, LiveAuctioneers), `productId` (Vestiaire Collective), `saleId` (estate sales), or the listing URL (Craigslist, and any row without an ID). Keep only the fields shown: item, price, currency, kind, status, city or country, link. No seller names, usernames, phone numbers, descriptions, postal codes, street addresses or coordinates. Drop entries not seen for 90 days. A viaLibri watch saved by an earlier version may have `listingId` keys (they start with a date, such as `202612291001...`), which never match again: on the next run replace them with `marketplaceListingId` keys, and say that this run cannot tell which books are new.
- `status`: for auction lots, the lot's `priceType` and `bidCount` (LiveAuctioneers) or `isAuction` and `endsAt` (Ricardo); for Wallapop, `isReserved`; for Grailed sold watches, `soldAt`; null otherwise.
- `approvedBudgetPerRunUsd`: the amount the user approved for one re-run. Re-runs above it need a new yes.

## What counts as a change

- **New**: a key not in `seen` that passes the filters.
- **Price change**: a key in `seen` whose price differs (same currency and kind). Show old and new and the difference. A price drop is a change in the asking price shown, not a sale.
- **Reserved or back**: Wallapop `isReserved` changed.
- **Auction update**: the leading bid or bid count changed, or a lot moved to a price result. Label kinds as `../classifieds-search/references/resale-rules.md` says.
- **New sales (estate sales)**: new `saleId`s; sales whose `endDate` has passed are dropped from the report.
- **Not in this run's results**: only when **both** this run and the last run of that Actor returned fewer rows than the cap (so both searches were complete) and the Actor did not fail. Say "not in this run's results", never "sold": a listing can disappear because it sold, was withdrawn, or moved outside the search. When either run hit the cap, do not report missing listings.

## Watch report layout

```
## Watch: <description> (<date>)

<n> new · <p> price changes · <a> other updates since <lastRunOn> · searched <sources>

### New
| Source | Item | Price | Kind | Condition | Location | Link |

### Price changes
<item, source: was X, now Y (difference), first seen <date>>

### Other updates
<reserved or available again; auction bids and results with their labels>

### Not in this run's results
<only when both runs were complete; item, last price, first seen>

Fetched <time and zone>. Prices are listing snapshots, not offers or valuations.
Apify cost: about USD X for this run, billed to your Apify account. Saved watch: resale-watch-<name>.json
```

When the report is saved as a file, name it `resale-watch-<name>-<YYYY-MM-DD>.md` in the same folder.
