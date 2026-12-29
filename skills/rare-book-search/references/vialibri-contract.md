# viaLibri contract

What to send to, and read from, `vialibri-books-scraper`. Paths in this file are relative to the `rare-book-search` skill folder. Field names are the Actor's own, read from its input schema and README field table on 2026-12-17. Prices are in `../classifieds-search/references/price-table.md`; what may be shown is in `../classifieds-search/references/resale-rules.md`.

viaLibri is a search engine for rare, antiquarian and out-of-print books that gathers listings from many booksellers and marketplaces. One row is one copy offered for sale.

## Input

```json
{
  "searchQueries": ["Jane Austen Emma first edition"],
  "maxResults": 20,
  "maxPagesPerQuery": 1,
  "listingTypes": ["used"],
  "currency": "USD",
  "sort": "price.asc"
}
```

- `searchQueries` (2 to 200 characters each) is matched against title, author and keyword fields. Put author, title and what matters ("first edition", "signed", a year or a publisher) in the query. Or send `startUrls` with a viaLibri results URL starting `https://www.vialibri.net/searches` that the user built with viaLibri's advanced filters. Always send one; an empty search is not documented.
- **Always send `sort`**: the default `year.asc` returns the oldest publication years first, so a capped run is not the cheapest copies. Use `price.asc` for the cheapest, `price.desc` for the most expensive, `added.desc` for the newest listings (for a watch).
- **Send `listingTypes: ["used"]`** for fixed-price copies. `auction` rows are auction lots whose `price` kind is not documented; include them only when the user asks for auctions, and label them as in `../classifieds-search/references/resale-rules.md`.
- `currency` is one of `USD`, `EUR`, `GBP`, `CAD`, `AUD`, `CHF`, `JPY`. viaLibri converts every price into it; the seller's own price stays in `originalPrice`. Use the user's currency.
- Always send `maxResults` (default 50). `maxPagesPerQuery` is per query (50 listings a page; 1 to 10).

- **The search is full-text and loose.** The words match anywhere in a listing, including the bookseller's description, so other books come back: "Jane Austen first edition" returned a Harry Potter, and "Great Gatsby first edition" sorted by `price.asc` started with a 2016 paperback at USD 1.22. Always check `author`, `title` and `year` on every row.
- **For a first or early edition, `price.asc` puts cheap modern reprints first**, and they can use up the whole cap. Add the first publication year to the query ("Fitzgerald Great Gatsby 1925"), use a cap of 40, keep only rows whose `year` fits, and say how many were dropped. If few are left, ask the user to set the year range in viaLibri's advanced search and paste the results URL.

## Output fields to read

| Field | Meaning |
|---|---|
| `marketplaceListingId`, `bookId` | IDs that stay the same between searches; use `marketplaceListingId` to recognize a listing |
| `listingId` | made new for every search (it starts with the date and time), so never use it to compare two runs |
| `author`, `title`, `year` | the book; edition and publisher details are inside `title` text |
| `listingType` | `used` (fixed price) or `auction` |
| `price`, `currency` | asking price **converted by viaLibri** into the chosen currency |
| `originalPrice` | the seller's own price as text with its currency sign, for example "€1,200" |
| `aggregator` | the marketplace the listing comes from, for example `antiquariat.de` |
| `sellerLocation` | the bookseller's country |
| `listingUrl` | viaLibri's link to the listing |
| `imageUrl` | cover image when present |
| `sourceSearchUrl`, `scrapedAt`, `warnings` | where it came from, fetched time, notes |

- `description` holds the bookseller's description and condition notes (it may hold HTML and may be cut: `descriptionIsTruncated`). Read it to tell the user in a few words what matters for the comparison: edition or printing stated, binding, dust jacket, signature, condition grade. Never copy it.
- Never show `sellerName` or `sellerId`. The `aggregator` and `sellerLocation` say where the copy is offered.

## What viaLibri cannot give

- No sold prices: all figures are what booksellers ask. Rare-book asking prices vary widely with condition, completeness and points of issue; say so.
- No structured edition, printing, binding, ISBN or publisher fields. Whether a copy is a true first edition, first printing or genuinely signed is the bookseller's claim, not verified. Suggest the user check points of issue with the bookseller and an independent reference before buying.
- The same copy can appear on several marketplaces; see `../classifieds-search/references/listing-format.md`.

Summary record: key-value store `OUTPUT` (result count, charged count, `stopReason` `completed`, `result_limit`, `charge_limit` or `timeout`, pages fetched, warnings).
