# Listing format

How listing rows are normalized, shown and saved. Paths in this file are relative to the `classifieds-search` skill folder; the other skills read it as `../classifieds-search/references/listing-format.md`. The rules on fetched times, kinds of price and people are in `references/resale-rules.md`.

## Columns

One row per listing, lot or sale, in this order. Leave out a column that is empty for every row.

| Column | From |
|---|---|
| Source | Craigslist, OfferUp, Kijiji, Gumtree UK, Gumtree Australia, Trade Me, Wallapop, Ricardo, Chợ Tốt, Bonanza, Swappa, Grailed, Vestiaire Collective, LiveAuctioneers, viaLibri (with `aggregator`, the marketplace the copy is listed on) |
| Item | `title` (most sources), `productName` with `storage`, `color` and `carrier` (Swappa), `brand` and `name` (Vestiaire Collective), `designerNames` and `title` (Grailed), `author`, `title` and `year` (viaLibri) |
| Price | the price with its currency, as `references/resale-rules.md` describes; Craigslist `price` text without the `$` sign, with "USD" added; "no price shown", "Free" or the site's text when there is no number |
| Kind | asking / price as shown on Trade Me / auction price as shown / leading bid / buy-now / sold for / price result / estimate |
| Shipping | Bonanza `shippingCost` and `shippingType`; Wallapop `isShippable`; empty elsewhere |
| Condition | the site's own label: Swappa `condition` (and `batteryHealthPercent`), Grailed `condition`, Vestiaire Collective `condition`, Ricardo `condition`, Wallapop `isRefurbished`, the `attributes` condition on Gumtree, Kijiji and Chợ Tốt, LiveAuctioneers `condition` summarized in a few words; "not shown" otherwise |
| Seller type | Gumtree and Kijiji `sellerType`, Chợ Tốt `sellerType` (`business`), "auction house" (LiveAuctioneers), "bookseller" (viaLibri); empty for Bonanza and other sources with no seller-type field; never a name |
| Location | city and region (Craigslist neighborhood with the metro; Wallapop `location.city` and `location.region`; Ricardo `locationCity`; Chợ Tốt district and city; LiveAuctioneers `location` with `countryCode`), or the country (Grailed `location`, Vestiaire Collective ships-from `location`, viaLibri `sellerLocation`) |
| Date | Craigslist `datePosted` (the first posting date, often months old on a listing that is still up), Kijiji `postedAt` when filled, Gumtree `postedAt` (as the site shows it), Wallapop `createdAt`, Chợ Tốt `postedAt` (translated), Grailed `createdAt` or `soldAt`, Ricardo `endsAt` (auction end), LiveAuctioneers `saleEndAt` or `saleStartAt`; say which date it is |
| Link | `url` (Craigslist, Gumtree, Wallapop, Bonanza, Grailed, Vestiaire Collective, LiveAuctioneers), `listingUrl` (OfferUp, Kijiji, Ricardo, Chợ Tốt, viaLibri), `detailUrl` or `sourceUrl` (Swappa) |
| Fetched | `scrapedAt`; one line under the table when every row of a source came from one run |

Estate sales have their own columns in `../estate-sale-finder/references/estate-sale-contract.md`.

## Normalize

- **Duplicates**: within one source, keep one row per listing ID (`listingId`, `itemId`, `productId`; `marketplaceListingId` on viaLibri). Across sources, never merge rows: two similar listings on two sites are two listings. viaLibri can show the same copy on several marketplaces; keep each row and say "may be the same copy listed on several marketplaces" when author, title, year and price match.
- **Out-of-scope rows**: drop rows that do not match what the user asked (another model, accessories or cases when they asked for the device, "wanted" or "looking for" ads, parts-only rows when they asked for whole items, rows from a sample search the Actor ran because a field was missing) and say how many were dropped and why. Do not drop rows only because they look expensive or cheap.
- **Kinds of price**: keep asking prices, auction prices, bids, buy-now prices, sold prices and estimates apart, as `references/resale-rules.md` says. Leave reserved Wallapop items, "Free", "Please contact", "Make an offer" and other no-price rows out of price figures, and list them.
- **Numbers**: use the numeric price field where one exists (`price`, `priceAmount`); parse text only for Craigslist (`$1,200` becomes 1200 USD) and say "parsed from the listing text". Never convert a currency silently.
- **Places**: OfferUp rows can come from anywhere (the area is set by OfferUp), Wallapop rows from anywhere in Spain, and Craigslist and estate-sale rows from towns well outside the city. When the user named a place, keep rows whose `location` matches it, and say how many were outside it.
- **Translations**: Chợ Tốt (Vietnamese), Wallapop (Spanish) and Ricardo (German, French or Italian) titles and labels may be translated for the user. Keep the original title in the CSV and say that translations are yours.
- **Times**: keep `scrapedAt` as given; convert to the user's time zone only when it is known and the value carries a zone.

## Layout in chat

```
## <What was searched>: <n> listings from <sources> (<date>)

Cheapest / median / highest <kind of price> in this sample: <figures per currency and kind>
| Source | Item | Price | Kind | Condition | Seller type | Location | Link |
<first 15 rows, cheapest first unless the user asked for another order>

Fetched <time and zone> (<source>), <time and zone> (<source>). Prices are listing snapshots, not offers or valuations; confirm on the listing.
Not searched: <sources or places not covered>
Apify cost: about USD X for N rows in M runs, billed to your Apify account.
```

Give a median only from 5 or more priced rows of one kind and currency; below that, give the lowest and highest.

## CSV file

When the user wants a file, or there are more than 15 rows, write `resale-<subject>-<YYYY-MM-DD>.csv` in the working folder (in a chat app, offer it as a download) with these columns:

`source, fetched_at, kind, price, currency, shipping, item_title, brand, model, size_or_storage, condition, seller_type, city, region, country, date_label, date, listing_url`

Leave out descriptions, seller names, usernames, profile links, phone numbers, emails, street addresses, postal codes of private sellers and coordinates. Put the snapshot sentence from `references/resale-rules.md` in the chat answer next to the file.
