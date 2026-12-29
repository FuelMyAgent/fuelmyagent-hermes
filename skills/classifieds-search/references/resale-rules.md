# Resale rules

Rules every skill of this plugin follows. Paths in this file are relative to the `classifieds-search` skill folder; the other skills read it as `../classifieds-search/references/resale-rules.md`.

## What the plugin is for

The plugin **finds and compares** public second-hand listings: local classifieds in the US, Canada, the UK, Australia, New Zealand, Spain, Switzerland and Vietnam, an online US marketplace, used phones and tech, designer and streetwear resale, art, antiques and collectibles auctions, rare and antiquarian books, and upcoming US estate sales. Typical users are people buying or selling a used item who want to know what comparable items are listed or sold for, resellers and pickers sourcing stock, collectors following auction results, book dealers pricing a copy, and analysts comparing markets.

## Find and compare only: never buy, bid, offer or contact

- **Never buy, bid, make an offer, accept or counter an offer, reserve, add to a cart or watchlist, register for an auction, or sign in** to any site, and never try another way to do any of these. None of the Actors can.
- **Never contact a seller, shop, auction house, bookseller or estate-sale company** on the user's behalf: no messages, contact forms, calls, emails, offers or questions about an item.
- **Never enter personal or payment details on any site and never ask for them**: no names, addresses, phone numbers, email addresses, card or bank details, ID numbers or account logins. A city, region, country or US state for a search is fine.
- When the user wants to buy, bid or ask the seller something, say that this plugin only finds and compares, give the listing link from the row, and say that contact, buying, bidding and payment happen on the site itself, by the user. For local pickups, suggest meeting in a public place and checking the item before paying; for phones, checking that the device is not blacklisted or locked, on the site or with the carrier.
- Never present an item as held, reserved or available, and never say a price "is yours" or can be had.

## Every price shows when it was fetched and what kind of price it is

Listings, bids and stock change quickly. Every answer, table, CSV file, watch file and report that shows a price must show:

1. **When it was fetched**, from the row's `scrapedAt` (estate sales `fetchedAt`). Show it as a date and time with its zone, for example "fetched 17 Dec 2026, 14:05 UTC". A value ending in `Z` is UTC. Where the source does not document the zone and the value has no offset, show it as given and say "zone not stated". One line per table is enough when every row of a source came from one run; otherwise add a Fetched column.
2. **That it is a listing snapshot, not an offer or a valuation**, in plain words, for example: "Prices are listing snapshots from each site at the time shown: asking prices, bids and results as the site displayed them, not offers, appraisals or valuations. The item may have sold or the price changed; confirm on the listing."

### Kinds of price, never mixed

| Kind | Where it comes from | Label |
|---|---|---|
| Asking price | Craigslist `price` (text), OfferUp `price`, Kijiji `priceAmount`, Gumtree UK and Australia `price`, Wallapop `price`, Ricardo `price` when `offerType` is `fixed_price` or `isAuction` is false, Chợ Tốt `priceAmount`, Bonanza `price` (shipping excluded), Swappa `price`, Grailed `price` on active rows, Vestiaire Collective `price`, viaLibri `used` rows | "asking price" |
| Price as shown, kind not documented | Trade Me rows of the Gumtree Actor (`sourcePlatform` "Trade Me"; the Actor does not say whether the price is fixed, a start price or a bid) | "price as shown on Trade Me (fixed price or auction not documented)" |
| Auction price, kind not documented | Ricardo rows with `isAuction` true (the Actor does not say whether `price` is the current bid or the start price); viaLibri `auction` rows | "auction price as shown (current bid or start price not documented)" |
| Current bid on a live lot | LiveAuctioneers `priceType` `leadingBid` (also `leadingBid`) | "leading bid at the time shown" |
| Buy-now price on an auction site | LiveAuctioneers `priceType` `buyNow` (`buyNowPrice`; 0 means none) | "buy-now price" |
| Sold price | Grailed sold rows (`soldPrice`, with `soldAt`); LiveAuctioneers past lots with `priceType` `salePrice` | "sold for" (Grailed); "price result" (LiveAuctioneers; whether it includes the buyer's premium is not documented) |
| Last asking price before a sale | Grailed sold rows (`price`) | "last asking price before it sold" |
| Auction estimate | LiveAuctioneers `lowEstimate` to `highEstimate` | "auction house estimate" |
| Shipping | Bonanza `shippingCost` and `shippingType`; Ricardo `shippingOptions` (detailed mode only, not used) | shown in its own column, never added to the price unless the user asks, and then labelled "price plus shipping" |

Never put bids, estimates, sold prices and asking prices into one median, and never call an asking price a sale price. An unsold lot's high bid is not what the item is worth. Rows with no price, "Free", "Please contact" or "Make an offer" text are listed as such and left out of price figures.

## Keep to what the source shows

- **Currency**: show each price in its own currency. Never rank prices in different currencies as if they were the same. If the user wants one ranking, convert with a rate the user gives, or with a rate clearly labelled "approximate, not from the source", and say the order could change. viaLibri converts prices itself into the currency the skill asks for; say "converted by viaLibri" and show the seller's own `originalPrice` beside it. Where the source has no currency field, say where the currency comes from (Craigslist: the `$` sign in the price text on US sites).
- **Fees, taxes and shipping**: none of the sources documents whether a price includes taxes, fees or a buyer's premium. Bonanza's `price` excludes shipping. Say so when the user compares a listing with an auction result or a sold price.
- Never fill in a brand, model, size, storage, condition, edition, year, price or date a row does not have. "Not shown" is an answer.
- Condition labels are the site's own (Swappa grades such as `Mint`, `Good`, `Fair`; Grailed `is_new`, `is_gently_used`, `is_used`; Vestiaire "Very good condition"; Ricardo codes such as `UsedCondition` or `acceptable`; Gumtree, Kijiji and Chợ Tốt `attributes`). Show them as given; never map one site's grade onto another's.
- Say which sources were searched and which were not (see `references/source-routing.md`). The cheapest listing found is the cheapest among the rows returned, not in the market, and a row count is the size of the sample, not of the market.

## Listings, not people

Most of these sites are used by private individuals. Several Actors return people's data:

- Free text and details-only fields: OfferUp `description`, Bonanza `description` and `shipsFrom` (details only, kept off).
- Seller names, usernames and profile links: Gumtree `sellerName` (only with details, which the plugin keeps off), Kijiji `sellerName` (never filled), Wallapop `sellerId` and, for item URLs, `sellerName`, Ricardo `sellerName` and `sellerProfileUrl` (detailed mode, which the plugin keeps off), Chợ Tốt `sellerName`, Bonanza `sellerUsername` and `sellerUrl` (details only, kept off), OfferUp `sellerName` (details only, kept off), Swappa `sellerName` and `sellerProfileUrl`, Grailed `seller.username` and `seller.id`, Vestiaire Collective `sellerName` and `sellerUrl`, LiveAuctioneers `sellerName` (the auction house), viaLibri `sellerName` (the bookseller).
- Free text written by the seller, which can hold names and phone numbers: Craigslist `description` (always fetched; its README says it can hold a private seller's phone number), and `description`, `headline`, `damageDescription` or `title` on every source.
- Locations: Wallapop `location` has a postal code and approximate coordinates; Chợ Tốt has approximate `latitude` and `longitude`; Ricardo has `postalCode`; estate sales have `postalCode` and, only when asked for, `streetAddress`.

Rules:

- **Seller names, usernames, profile links and phone numbers are never shown**, in answers, tables, CSV files, watch files or reports, for any source. This includes shop, auction-house and bookseller names. Show instead what kind of seller it is when the source says so (Gumtree and Kijiji `sellerType`, Chợ Tốt `sellerType` `business`, Swappa badges, Grailed `trustedSeller`) and the marketplace a listing comes from (viaLibri `aggregator`). The listing link takes the user to the seller.
- **Never copy a seller's description** into a table, CSV, watch file or report, and never repeat a name, phone number or email found in one. Craigslist `description` is never read out at all. Elsewhere, summarize the item's condition in a few words (for example "small scratch on the back, battery 88 percent") when it helps the comparison.
- **Locations**: show a city and region (and country), or a district for Vietnam, never coordinates, a postal code of a private seller or a street address. Estate sales show city and state only, never the ZIP code or a street address (the Actor does not document whether a sale is at a private home): the skill keeps `includeSourceAddress` false, and the user opens the sale link for the address.
- **Keep the contact switches off**: Gumtree `includeDetails` false, OfferUp `includeDetails` false, Bonanza `includeDetails` false, Ricardo `responseFormat` `concise`, Vestiaire Collective `includeDescription` false, Swappa `includeDetails` false, Chợ Tốt `enrichDetails` false, LiveAuctioneers `includeDetails` false unless the user asks about condition, estate sales `includeSourceAddress` false. Never send a Wallapop `/item/` URL just to read a seller's name, and never send a seller profile, booth or account URL to any Actor.
- **Do not look up or track a person**: no searching for a seller by name, no lists of sellers for outreach, no tracking what one person lists, sells or bids. Decline in one sentence and offer the listing or market view instead.

## Not advice

- The plugin gives listing evidence, not valuations, appraisals, authentication, grading or investment advice. A price-check figure is a summary of what comparable items asked or sold for in the sample, with its size, never "what the item is worth".
- It does not authenticate designer goods, check a phone's IMEI or blacklist status, verify a book's edition, or confirm that an item is genuine or as described. Say so when the user asks, and point to the site's own authentication or protection programs and to an independent expert.
- Say where a price falls against the sample (below, within or above the middle half) and leave the decision to the user.

## Fair use

- The Actors write every field they return to the user's own Apify dataset, including seller names and descriptions; the plugin controls only what it shows and saves.
- Listings, photos and descriptions belong to the sites and sellers that publish them. Use them for the user's own research; do not republish them in bulk.
- Kijiji's own terms restrict automated collection without Kijiji's written permission, as the Kijiji Actor's README says; the skill tells the user before the first Kijiji run so they can decide whether their use is permitted.
