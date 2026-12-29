# Resale price method

How to turn comparable listings, sold listings and auction results into a price range, and say where one item's price falls in it. Paths in this file are relative to the `resale-price-check` skill folder. Kinds of price and the people rules are in `../classifieds-search/references/resale-rules.md`; columns and normalization are in `../classifieds-search/references/listing-format.md`.

The numbers below (minimum sample sizes, the 40-row default, the widening order) are **this plugin's own rules of thumb**, not industry standards. Say so when the user asks how the range was worked out.

## What the result is, and what it is not

The result is "what comparable items were listed for, sold for or reached at auction, in this sample, at the time shown". It is not a valuation, an appraisal, an authentication, a trade-in or instant-offer value, or a price the user will get or pay. Never write "worth", "market value" or "you should pay" or "you will get".

## Which sources

| Item | Asking prices | Sold prices |
|---|---|---|
| Anything local | the local site for the user's place (`../classifieds-search/references/source-routing.md`), plus Bonanza for an online price | none: say so |
| Phones | Swappa (product page), plus the local site | none: say so |
| Designer and streetwear fashion | Grailed active; Vestiaire Collective for luxury | Grailed sold (`includeSold: true`) |
| Art, antiques, jewelry, watches, collectibles | LiveAuctioneers upcoming lots show bids and estimates, not asking prices | LiveAuctioneers past price results (`status=archive`) |
| Rare books | viaLibri (`listingTypes: ["used"]`) | none: say so |

When sold prices exist, run them; they are the better evidence of what items sell for. When they do not, say clearly that the figures are asking prices, which are often above what items sell for.

## Pick the comparables

A row is a comparable when all of these hold:

1. **Same item**: same brand and model (phones: same model and storage; carrier unlocked or the same carrier when rows show it), same designer and item type (fashion), same author, title and edition statement (books), same maker and kind of object (auction lots). Rows of accessories, parts, bundles, "for parts" or "wanted" ads are out.
2. **Same condition band** where the source grades it: Swappa grades (for example `Mint`, `Good`, `Fair`); Grailed `is_new`, `is_gently_used`, `is_used`; a new or sealed item is not compared with used ones. Rows with no condition are kept and counted.
3. **Same size** for fashion when the user gave one and the row shows one.
4. **Same currency and market.** Never mix CAD and USD, or Craigslist US rows with Gumtree UK rows, in one range.
5. **A real price of the kind being summarized**: drop rows with no price, "Free", "Make an offer", "Please contact", reserved Wallapop items and lots with no price, and say how many.

When fewer than 10 rows match, widen one step at a time and say which: first condition (two neighboring grades), then storage or size, then a second source of the same kind. Never widen the model, designer, edition, currency or kind of price.

## Kinds of price, summarized separately

| Kind | Rows | Use |
|---|---|---|
| Asking prices | active listings on any source | main range when there are no sold prices |
| Sold prices | Grailed `soldPrice` | main range when there are at least 5 |
| Last asking prices before a sale | Grailed sold rows `price` | shown beside sold prices, never mixed with them |
| Auction price results | LiveAuctioneers `priceType` `salePrice` | separate range, labelled "price result (buyer's premium not documented)" |
| Leading bids, estimates, buy-now prices | LiveAuctioneers upcoming lots | shown as the site's signals, never in a range |
| Auction prices of undocumented kind | Ricardo auctions, Trade Me rows, viaLibri auction rows | listed, never in a range |

## Figures for each kind

1. **Sample**: count the rows used, and say how many of all rows were dropped and why ("40 listings returned; 23 comparable; 9 another model, 5 accessories, 3 no price").
2. **With fewer than 5 comparables**: list them (price, condition, link) and say the sample is too small for a range.
3. **With 5 or more**: the median price, and the lowest and highest.
4. **With 10 or more**: also the middle half (25th to 75th percentile).
5. **Sold prices over time**: with 10 or more Grailed sold rows spanning at least 60 days of `soldAt`, give the median of the older half and the newer half, and say "in this sample" (no trend claims beyond it).
6. **Where the target falls**: when the user gives a price for the item (a listing they found, a price they plan to ask, an offer they received), say whether it is below the middle half, within it or above it, and by how much from the median. With only 5 to 9 rows, compare with the median and the lowest and highest only. For a seller, say the figures are what similar items asked or sold for, not what theirs will fetch.

## Caveats to state, in two or three sentences

- Asking prices are what sellers asked, often above what items sell for; auction results depend on the day, the reserve and fees the sources do not document.
- Condition, completeness, authenticity and edition are not fully visible in the rows; a sample from one or two sites, capped at the rows requested, is indicative, not a survey.
- The figures are listing snapshots from the fetched time; the market and the listings change.

## Answer layout

```
## <Item, condition, size or storage>: resale price check (<date>)

Sample: <n> comparables from <sources> (<rule used>); <m> other rows left out (<reasons>).

| Kind | Comparables | Median | Middle half | Lowest to highest |
| Sold on Grailed (USD) | ... |
| Asking on Grailed (USD) | ... |
| Price results on LiveAuctioneers (USD, buyer's premium not documented) | ... |

Your price <currency> Z is <below / within / above> the middle half of <kind> (<n> rows).
Site signals: <leading bids, estimates>, shown as the site's own.

Fetched <first> to <last, with zone>. Listing snapshots, not offers, appraisals or valuations.
Apify cost: about USD X for N rows in M runs, billed to your Apify account.
```
