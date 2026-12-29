# Classifieds Actor contracts

What to send to, and read from, the eight local classifieds and marketplace Actors. Paths in this file are relative to the `classifieds-search` skill folder; the other skills read it as `../classifieds-search/references/classifieds-contracts.md`. Field names are the Actors' own, read from their input and dataset schemas on 2026-12-17. Prices are in `references/price-table.md`; what may be shown is in `references/resale-rules.md`.

Every Actor writes one dataset row per listing and ends with a status message that says how many rows were delivered and why the run stopped. Read the status message and the run's summary record before saying "no results": an empty dataset can mean a blocked site, a wrong URL or a region that is not available.

## Craigslist: `craigslist-scraper`

Send:

```json
{
  "city": "seattle",
  "categories": ["sss"],
  "searchKeywords": ["standing desk"],
  "maxResults": 20
}
```

- `city` is one of 26 metro codes (see `references/source-routing.md`). Send it every time; the default is the San Francisco Bay Area.
- `categories` is an array of Craigslist category codes. Send `["sss"]` (all for sale) unless the user wants one category; the default `["cta"]` is cars and trucks. The Actor documents only `cta`, `sss`, `apa`, `jjj`, `bbb` and `ggg`, and accepts "any Craigslist category code". Use another for-sale code (for example `fua` furniture or `ela` electronics, Craigslist's own codes) only when the user asks for one category, and say the Actor does not document it.
- `searchKeywords` is an array; one search runs per category and keyword pair. `maxResults` (max 500) is shared across all pairs.
- There are no price, date, condition or sort inputs. Only the first results page of each pair is read (up to about 350 listings). Filter by price after the run and say so.

Read: `title`, `price` (text such as "$120"; strip the `$` and commas to compare; empty means no price shown), `location` (neighborhood text), `datePosted`, `url`, `imageUrl`, `category`, `city`, `searchKeyword`, `scrapedAt`.

Never show or read out `description`: it is the full ad text and can hold a private seller's phone number.

Summary record: key-value store `OUTPUT`.

## OfferUp: `offerup-us-marketplace-scraper`

Send:

```json
{
  "searchQueries": ["nintendo switch oled"],
  "maxResults": 20,
  "maxPagesPerQuery": 1,
  "includeDetails": false
}
```

- `searchQueries` (up to 10) or `startUrls` (up to 20 objects such as `[{"url": "https://offerup.com/explore/k/iphone"}]`, offerup.com search, category or item URLs; they take precedence). Never send both for one job, and never send neither: an empty input searches "iphone" and is billed.
- `maxResults` (max 500) is shared across queries. Page 1 gives about 25 to 50 listings.
- There is **no place input**: OfferUp sets the area from the Actor's network. The README's sample row is in Toronto, and a test run on 2026-12-29 returned a listing in Wichita, Kansas. Say "area set by OfferUp, not chosen" and filter rows by `location` if the user named a place.
- Keywords match loosely: the test search for "nintendo switch" returned an AirPods case shaped like one. Drop accessories and say how many.
- Keep `includeDetails` false. Details add seller names and are often refused by OfferUp while still charging the row.

Read: `listingId`, `title`, `price` (asking, number), `currency`, `listingUrl`, `location`, `imageUrls`, `source`, `scrapedAt`. `condition`, `category`, `postedAt` and `shippingAvailable` are filled only by details, so they are usually empty: show "not shown".

Never show `sellerName`, `sellerRating`, `sellerReviewCount` or `description` (all details-only, so empty with `includeDetails: false`).

Summary record: key-value store `SUMMARY`. A fully blocked run charges no listings; result counts vary between runs.

## Kijiji (Canada): `kijiji-ca-scraper`

Send:

```json
{
  "searchUrls": ["https://www.kijiji.ca/b-furniture/city-of-toronto/c235l1700273"],
  "maxResults": 20,
  "maxPages": 1,
  "language": "en"
}
```

- `searchUrls` is the only search input: Kijiji result-page URLs. There is no keyword, city, category or price input. The documented form is `https://www.kijiji.ca/b-<category>/<location>/c<categoryId>l<locationId>`. Documented examples: furniture in Toronto `b-furniture/city-of-toronto/c235l1700273`, cars and trucks in Calgary `b-cars-trucks/calgary/c174l1700199`, all-Canada cars and trucks `b-cars-trucks/canada/c174l0`.
- The Actor documents no keyword URL. See "Kijiji keyword URLs" below for what the plugin sends instead.
- Never omit `searchUrls`: the default is the all-Canada cars-and-trucks page, billed up to 50 rows.
- `maxResults` (max 500) is shared across URLs and pages; `maxPages` (1 to 20) is per URL.
- Before the first Kijiji run in a conversation, tell the user that Kijiji's own terms restrict automated collection without Kijiji's written permission (as the Actor's README says), so they can decide whether their use is permitted.

Read: `listingId`, `title`, `priceAmount` (CAD asking; null when there is none), `priceText` (values such as "Free" or "Please contact"), `currency`, `location`, `sellerType` (`professional` or `private`), `listingUrl`, `imageUrls`, `attributes`, `sourceSearchUrl`, `scrapedAt`. `description` is a short snippet: use it only to summarize condition in a few words.

`postedAt` can be filled: the Actor's documentation says search pages do not show it, but a test run on 2026-12-29 returned a timestamp. Show it when it is there, and "not shown" when it is empty. `attributes` uses Kijiji's own codes, for example `condition` `usedlikenew` and `forsaleby` `ownr`: show them in words ("used, like new", "owner"). `sellerName` was empty in the test run too; never show it if it is ever filled.

Summary record: key-value store `RUN_SUMMARY`.

### Kijiji keyword URLs

The Actor documents no keyword URL, and a read-only check on 2026-12-17 could not confirm one (Kijiji answered HTTP 429 to every request, including the README's own example). So the plugin does not invent a keyword URL. It works in this order:

1. **The user pastes a Kijiji search URL**: ask them to search on kijiji.ca with the keyword, place and filters they want and paste the address from the browser. Send it as given. This is the most accurate route.
2. **A documented category and place URL, filtered afterwards**: when the item fits a documented category and place (furniture `c235`, cars and trucks `c174`; Toronto `city-of-toronto/...l1700273`, Calgary `calgary/...l1700199`, all of Canada `canada/...l0`), send that URL with a larger page count and keep rows whose `title` contains the keyword. Say plainly that Kijiji was searched by category and place and filtered by title afterwards, so matching listings beyond the pages read are missed, and that the rows filtered out are still charged.
3. Otherwise, say that Kijiji needs a search URL for this item and offer the user route 1.

Never build category or location IDs that are not documented.

## Gumtree UK, Gumtree Australia and Trade Me: `gumtree-scraper-au-uk-nz-za`

Send:

```json
{
  "keywords": ["road bike"],
  "regions": ["uk"],
  "location": "Bristol",
  "minPrice": 0,
  "maxPrice": 0,
  "includeDetails": false,
  "responseFormat": "concise",
  "maxResults": 20
}
```

- `keywords` (array) or `startUrls` (`[{"url": "https://www.gumtree.com/search?q=bicycle"}]`, Gumtree UK, Gumtree Australia or Trade Me search, category or listing URLs). Always send one of them: an empty search is not documented.
- `regions`: `uk`, `au` or `nz` (Trade Me, since Gumtree New Zealand has closed). Send one region per job unless the user wants several; the default is UK only. Never send `za`: South Africa returns nothing.
- `location` keeps rows whose displayed location contains the text (case-insensitive), after extraction. It is not a radius. A postcode matches only if it appears in the location text. Whether `maxResults` counts rows before or after this filter is not documented, so a narrow place can return fewer rows than asked; say so.
- `minPrice` and `maxPrice` are in the region's own currency (GBP, AUD, NZD); 0 means no limit.
- Keep `includeDetails` false: details add the seller's name. `responseFormat` `concise` costs the same per row as `detailed`; the Actor says `detailed` adds full descriptions, images and attributes, and does not document which `attributes` concise rows keep. A concise Gumtree UK row in a test run on 2026-12-29 had empty `attributes`, so expect no condition. Send `concise`; when condition attributes are missing, say so (or rerun with `detailed` after the user agrees, still never showing descriptions).
- `maxResults` (max 500) is shared fairly across keywords, URLs and regions.

Read: `listingId`, `title`, `url`, `sourcePlatform` (Gumtree or Trade Me), `region`, `searchKeyword`, `price` (number), `priceText`, `currency`, `location`, `category`, `sellerType` (`private`, `trade`, `dealer` or `in-trade`), `postedAt`, `imageUrl`, `attributes` (condition and other site attributes), `isFeatured`, `scrapedAt`, `warnings`.

- `postedAt` follows the site: relative text on Gumtree UK ("19 days ago"), a date on Gumtree Australia, a timestamp on Trade Me. Show it as given.
- Promoted listings (`isFeatured` true) can come first and use up part of a small cap.
- The kind of a Trade Me price (fixed price, start price or bid) is not documented: label it as in `references/resale-rules.md`.

Never show `sellerName` or `description`.

Summary record: key-value store `OUTPUT` (status, listings delivered, stop reason, regions searched, `blockedRegions`).

## Wallapop (Spain): `wallapop-listings-scraper`

Send:

```json
{
  "queries": ["bicicleta de carretera"],
  "maxResults": 20,
  "maxPagesPerSearch": 1,
  "sortBy": "most_relevance",
  "latitude": 41.3874,
  "longitude": 2.1686,
  "countryCode": "ES"
}
```

- `queries` (array) or `startUrls` (`[{"url": "https://es.wallapop.com/app/search?keywords=iphone"}]`). Always send one; an empty search is not documented. Never send a `/item/` URL just to get a seller's details.
- `latitude` and `longitude` set the search centre; the default is Madrid. Use the city centre of the place the user named (approximate values are fine: Madrid 40.4168, -3.7038; Barcelona 41.3874, 2.1686; Valencia 39.4699, -0.3763; Seville 37.3891, -5.9845; Bilbao 43.2630, -2.9350; Málaga 36.7213, -4.4214; Zaragoza 41.6488, -0.8891). **The centre is not a limit.** With `sortBy: "newest"` and the centre in Barcelona, a test run on 2026-12-29 returned a listing in Novelda, about 400 km away; runs sorted by `most_relevance` around Madrid returned listings in the Madrid region. So when the user named a place, sort by `most_relevance` or `closest`, keep only rows whose `location.city` or `location.region` fits, and say how many were outside it.
- `sortBy`: `most_relevance`, `newest`, `price_low_to_high`, `price_high_to_low` or `closest`. Use `newest` for a watch that covers all of Spain, `closest` for a watch in one place, and `price_low_to_high` for "cheapest" (check the place of each row).
- About 40 listings come per page; `maxResults` (max 1,000) is shared.
- Wallapop is priced high (USD 0.019 a row): keep the cap at 20 unless the user wants more.

Read: `listingId`, `title`, `url`, `price` (cash asking), `currency` (EUR), `categoryName`, `location.city`, `location.region`, `isReserved` (show "reserved" and leave reserved items out of price figures), `isShippable`, `isRefurbished`, `hasWarranty`, `createdAt`, `modifiedAt`, `searchQuery`, `scrapedAt`. Summarize `description` in a few words only when it helps the comparison.

Never show `sellerId`, `sellerName`, `sellerRating`, `location.postalCode`, `location.latitude` or `location.longitude`.

Summary record: key-value store `OUTPUT`.

## Ricardo (Switzerland): `ricardo-ch-scraper`

Send:

```json
{
  "searchQuery": "nespresso vertuo",
  "locale": "de",
  "responseFormat": "concise",
  "maxResults": 20
}
```

- `searchQuery` is a single string, or `startUrls` (up to 50 objects such as `[{"url": "https://www.ricardo.ch/de/s/iphone%2013/"}]`, Ricardo `/s/` search, `/c/` category or `/a/` listing URLs; URLs with query parameters are rejected). An empty input runs a billed "iphone 13" search in detailed mode.
- **Always send `responseFormat: "concise"`**. The default `detailed` doubles the price per row and adds seller names, profile links and descriptions.
- `locale` `de`, `fr` or `it` sets the language of the search URL the Actor builds; it does not translate listing titles.
- `minPrice` and `maxPrice` are in CHF and filter after extraction.
- One results page per search (up to 60 listings); `maxResults` max 200.

Read: `listingId`, `title`, `listingUrl`, `price`, `currency` (CHF), `offerType` (`auction` or `fixed_price`), `isAuction`, `condition` (a code: the README shows schema.org keys such as `UsedCondition`, and a test run on 2026-12-29 returned `acceptable`), `availability`, `endsAt` (auction end), `brand`, `locationCity`, `imageUrl`, `scrapedAt`, `_warnings`.

- Ricardo returns no sold prices or bid counts. On auction rows the Actor does not say whether `price` is the current bid or the start price: label it as in `references/resale-rules.md`, and show `endsAt`.

Never show `sellerName`, `sellerProfileUrl`, `sellerRatingPercent`, `sellerRatingsCount`, `postalCode` or `description`. `postalCode` is filled in concise mode too; the README says the seller fields and `description` stay empty in concise mode, but the schema does not mark them so. `categoryPath` and `attributes` are filled only in detailed mode.

Summary record: key-value store `OUTPUT`.

## Chợ Tốt (Vietnam): `chotot-com-scraper`

Send:

```json
{
  "startUrls": ["https://www.chotot.com/mua-ban?q=iphone"],
  "maxResults": 20,
  "maxPages": 1,
  "enrichDetails": false
}
```

- `startUrls` (plain strings) is the only search input. Build `https://www.chotot.com/mua-ban?q=<keyword>` with the keyword URL-encoded (spaces as `%20`, as in the README's examples). Most titles are in Vietnamese, so a Vietnamese keyword matches more of them; the README's examples use `xe đạp` (bicycle) and `ô tô` (car), and the live check returned iPhone listings for the English `iphone`. Only single-word keywords were tried in the live check. Vehicles are on `https://xe.chotot.com`; property (`nhatot.com`) is outside this plugin.
- For a city, use `https://www.chotot.com/mua-ban-<city>?q=<keyword>`, for example `mua-ban-tp-ho-chi-minh` (Ho Chi Minh City) or `mua-ban-ha-noi` (Hanoi). For a category and city, use `https://www.chotot.com/mua-ban-<category>-<city>?q=<keyword>`, for example `mua-ban-dien-thoai-tp-ho-chi-minh` (phones in Ho Chi Minh City). A read-only check of chotot.com on 2026-12-17 confirmed these forms; the city pages showed only that city's listings. `maxPages` follows the site's `&page=<n>` pages. Other city and category slugs were not checked: use only these, or a URL the user pastes from chotot.com.
- Never omit `startUrls`: the default iPhone search is billed up to 50 rows.
- There are no sort, price or condition inputs; filter after the run and say so.

Read: `listingId`, `title`, `priceAmount` (VND asking), `priceText`, `currency`, `category` (Vietnamese), `location` (ward, district and city text), `sellerType` (`business` or `private_or_unknown`), `postedAt` (relative text such as "2 giờ trước"), `listingUrl`, `imageUrls`, `attributes` (Vietnamese keys), `scrapedAt`, `warnings`. Translate category names, attribute keys and relative dates for the user, and say they were translated.

Never show `sellerName`, `latitude`, `longitude` or `description`.

Summary record: key-value store `RUN_SUMMARY`.

## Bonanza: `bonanza-marketplace-scraper`

Send:

```json
{
  "searchQueries": ["vintage pyrex bowl"],
  "maxItems": 20,
  "maxPagesPerSource": 1,
  "includeDetails": false,
  "sortBy": "price_asc"
}
```

- `searchQueries` (up to 25) or `startUrls` (objects such as `[{"url": "https://www.bonanza.com/listings/..."}]`, Bonanza search, category or listing URLs; never booth URLs, which list one seller). Always send one; an empty search is not documented.
- `sortBy`: `relevancy`, `price_desc`, `price_asc`, `newest` or `seller_rating`. Sorting applies only within the first 60 results, as the README says, and promoted listings (`featured` true) can come first: the first row of a `price_asc` test run on 2026-12-29 was a promoted USD 28.80 listing. Sort the rows by price yourself, and never call the first row the cheapest.
- `minPrice` and `maxPrice` are in USD.
- **Keep `includeDetails` false**: details cost USD 0.03 more a row and add seller usernames and links.
- `maxItems` (max 10,000) is shared across queries and URLs.

Read: `itemId`, `title`, `url`, `price` (asking, shipping excluded), `currency` (USD or GBP), `shippingCost`, `shippingType`, `imageUrl`, `featured`, `scrapedAt`. Condition, brand and category are filled only by details: show "not shown".

Never show `sellerUsername`, `sellerUrl`, `sellerRating`, `sellerTransactions`, `description` or `shipsFrom` (all details-only, so empty with `includeDetails: false`).

Summary record: key-value store `SUMMARY`.
