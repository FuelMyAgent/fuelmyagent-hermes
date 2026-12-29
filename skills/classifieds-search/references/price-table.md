# Price table

This is the only price list for the plugin. Every skill works out costs from this file. Paths in this file are relative to the `classifieds-search` skill folder; the other skills read it as `../classifieds-search/references/price-table.md`. The prices are Apify Store pay-per-event prices on the FREE tier, read from each Actor's live listing on 2026-12-17. All Actors belong to Apify user `muhammadafzal`.

Paid Apify plans pay the same or less per row. On the top tiers (GOLD and above) that is about 20 percent less for most Actors, about 25 percent less for Vestiaire Collective and about 30 percent less for OfferUp and Bonanza. Start fees are the same on every tier for OfferUp, Wallapop, Bonanza and Swappa (USD 0.005) and Vestiaire Collective (USD 0.10); for the others they are about 20 percent lower on the top tiers.

A row is charged when it is written to the dataset. Every run also charges a start event for each started GB of the Actor's memory. **The start fee column below is the total per run at the Actor's default memory**; every Actor here runs at one start event by default. Rows are charged only when written, so a search that finds nothing usually charges only the start fee.

Always estimate as **runs × start fee + rows × price per row**. A run response can include usage or cost fields (for example `usageTotalUsd`). Those are Apify's internal platform usage, not what the run is billed at, so never report them as the cost.

## Local classifieds and marketplaces

| Actor (tool slug) | Source | Charged per | Price per row | Start fee per run | Result cap field (default, maximum) | Plugin default | Example |
|---|---|---|---|---|---|---|---|
| `craigslist-scraper` | Craigslist, 26 US metro sites | listing | USD 0.003001 | USD 0.006251 | `maxResults` (20, max 500, across all categories and keywords); first results page only (up to about 350 listings per category and keyword) | 20 listings; 40 for a price check | 20 listings: about USD 0.07; 40: about USD 0.13 |
| `offerup-us-marketplace-scraper` | OfferUp (US; search area set by OfferUp) | listing | **USD 0.01** | USD 0.005 | `maxResults` (50, max 500, across all keywords); `maxPagesPerQuery` (3, max 20; page 1 about 25 to 50 listings, later pages about 50) | 20 listings, 1 page; 40 with 2 pages for a price check | 20 listings: about USD 0.21; 40: about USD 0.41 |
| `kijiji-ca-scraper` | Kijiji (Canada) | listing | USD 0.005001 | USD 0.007807 | `maxResults` (50, max 500, across all URLs and pages); `maxPages` (1 per URL, max 20) | 20 listings, 1 page; 40 with 2 pages for a price check | 20 listings: about USD 0.11; 40: about USD 0.21 |
| `gumtree-scraper-au-uk-nz-za` | Gumtree UK, Gumtree Australia, Trade Me (New Zealand) | listing | USD 0.006001 | USD 0.006251 | `maxResults` (20, max 500, shared fairly across URLs, keywords and regions) | 20 listings; 40 for a price check; one region per run | 20 listings: about USD 0.13; 40: about USD 0.25 |
| `wallapop-listings-scraper` | Wallapop (Spain) | listing | **USD 0.019** | USD 0.005 | `maxResults` (50, max 1,000, across all inputs); `maxPagesPerSearch` (5, max 50; about 40 listings a page) | 20 listings, 1 page; 40 with 1 page for a price check | 20 listings: about USD 0.39; 40: about USD 0.77 |
| `ricardo-ch-scraper` | Ricardo (Switzerland) | listing, concise mode | USD 0.005001 (detailed mode adds USD 0.005001 a row; never used) | **USD 0.013781** | `maxResults` (20, max 200); one results page per search URL (up to 60 listings); up to 50 URLs | 20 listings, `responseFormat: "concise"`; 40 for a price check | 20 listings: about USD 0.11; 40: about USD 0.21 |
| `chotot-com-scraper` | Chợ Tốt and Xe Chợ Tốt (Vietnam) | listing | USD 0.012011 | USD 0.006735 | `maxResults` (50, max 500, across all URLs); `maxPages` (1 per URL, max 20) | 20 listings, 1 page; 40 with 2 pages for a price check | 20 listings: about USD 0.25; 40: about USD 0.49 |
| `bonanza-marketplace-scraper` | Bonanza (online marketplace, prices in USD or GBP) | listing (details mode adds USD 0.03 a row; never used) | **USD 0.018** | USD 0.005 | `maxItems` (20, max 10,000, across all queries and URLs); `maxPagesPerSource` (20, max 100; 60 listings plus featured a page) | 20 listings, 1 page, `includeDetails: false`; 40 for a price check | 20 listings: about USD 0.37; 40: about USD 0.73 |

## Phones, fashion, auctions, books and estate sales

| Actor (tool slug) | Source | Charged per | Price per row | Start fee per run | Result cap field (default, maximum) | Plugin default | Example |
|---|---|---|---|---|---|---|---|
| `swappa-listings-scraper` | Swappa used phones and tech (US) | listing | **USD 0.02** | USD 0.005 | `maxResults` (20, max 500, across all URLs); `maxPages` (3 per product page, max 20) | 20 listings, 3 pages, `includeDetails: false`; 40 for a price check | 20 listings: about USD 0.41; 40: about USD 0.81 |
| `grailed-fashion-scraper` | Grailed menswear and womenswear resale | listing | USD 0.005001 | USD 0.006251 | `maxResults` (50, max 1,000; the largest run shown returned 100) | 20 active listings; 40 sold listings for a price check (separate run) | 20 listings: about USD 0.11; 20 active plus 40 sold (two runs): about USD 0.31 |
| `vestiaire-collective-scraper` | Vestiaire Collective luxury resale | product | **USD 0.021** | **USD 0.10** | `maxResults` (5, max 1,000) | 10 products, `includeDescription: false`; 20 for a price check | 10 products: about USD 0.31; 20: about USD 0.52 |
| `liveauctioneers-scraper` | LiveAuctioneers art, antiques, jewelry, watches and collectibles lots | lot | USD 0.005001 | USD 0.006251 | `maxResults` (100, max 500, across all searches); `maxPages` (3 per search, max 20; 24 lots a page) | 20 lots, 1 page; upcoming and past results are separate runs | 20 lots: about USD 0.11; 20 upcoming plus 20 past (two runs): about USD 0.21 |
| `vialibri-books-scraper` | viaLibri rare and antiquarian books (many booksellers and marketplaces) | book listing | USD 0.00352 | USD 0.006251 | `maxResults` (50, max 500, across all searches); `maxPagesPerQuery` (2, max 10; 50 listings a page) | 20 listings, 1 page, `listingTypes: ["used"]`, `sort: "price.asc"`; 40 for a price check | 20 listings: about USD 0.08; 40: about USD 0.15 |
| `estate-sale-garage-sale-finder` | EstateSales.NET upcoming US estate, moving, garage and tag sales | sale | USD 0.015 | USD 0.006251 | `maxResults` (25, max 100, across up to 10 cities) | 25 sales for one city | 25 sales: about USD 0.38; 100 sales across 10 cities: about USD 1.51 |

The plugin defaults in the tables are this plugin's own choices, not the Actors' defaults; the skills always send them.

## Typical jobs

- One local search, 20 listings from one site: Craigslist about USD 0.07, Kijiji about USD 0.11, Ricardo about USD 0.11, Gumtree or Trade Me about USD 0.13, OfferUp about USD 0.21, Chợ Tốt about USD 0.25, Bonanza about USD 0.37, Wallapop about USD 0.39.
- A price check from 40 comparable listings on one site: Craigslist about USD 0.13, viaLibri about USD 0.15, Kijiji, Ricardo or Grailed (sold) about USD 0.21, Gumtree or Trade Me about USD 0.25, OfferUp about USD 0.41, Chợ Tốt about USD 0.49, Bonanza about USD 0.73, Wallapop about USD 0.77, Swappa about USD 0.81; Vestiaire Collective (20 products) about USD 0.52; LiveAuctioneers (20 past results, one page of up to 24 lots) about USD 0.11. Wallapop pages hold up to about 40 listings, so a 40-row check from one page can come back short. A second source adds its own cost.
- Used phones: 20 Swappa listings for one model about USD 0.41.
- Fashion: 20 active Grailed listings about USD 0.11; 40 sold Grailed listings about USD 0.21; 10 Vestiaire Collective products about USD 0.31.
- Auctions: 20 upcoming LiveAuctioneers lots about USD 0.11; 20 past price results about USD 0.11.
- Rare books: 20 viaLibri listings about USD 0.08.
- Estate sales: 25 upcoming sales near one US city about USD 0.38.
- A saved watch re-run: the cost of its search, for example Craigslist 20 listings about USD 0.07 a run, Swappa 20 about USD 0.41.
- A resale report: a game console in the US (Craigslist 40 in one metro, OfferUp 40, Bonanza 40) about USD 1.26; a designer bag (Vestiaire Collective 20, Grailed 20 active and 40 sold) about USD 0.83.

## Defaults that cost money or hide results

Several Actors run a sample search when their search field is missing, and that search is billed. Always send the search field and the cap:

- **Sample searches billed when the search field is missing**: Craigslist the San Francisco Bay Area cars-and-trucks category (`city` `sfbay`, `categories` `["cta"]`, 20 listings, about USD 0.07); OfferUp an "iphone" search (50, about USD 0.51); Kijiji the all-Canada cars-and-trucks page (50, about USD 0.26); Ricardo an "iphone 13" search in detailed mode (20, about USD 0.21, with seller data); Chợ Tốt an iPhone search (50, about USD 0.61); Swappa the unlocked iPhone 15 page (20, about USD 0.41); Grailed a "Rick Owens" search (50, about USD 0.26); Vestiaire Collective a "chanel bag" search (5, about USD 0.21); estate sales New York, NY (25, about USD 0.38). Gumtree, Wallapop, Bonanza, LiveAuctioneers and viaLibri do not document what an empty search does; always send the keyword.
- **Caps that bill more than expected**: LiveAuctioneers 100, OfferUp 50, Kijiji 50, Wallapop 50, Chợ Tốt 50, Grailed 50 and viaLibri 50 when no cap is sent.
- **Defaults that hide or change results**:
  - Craigslist searches cars and trucks (`cta`) unless `categories` is sent: send `["sss"]` (all for sale).
  - Gumtree searches the UK only unless `regions` is sent; `za` (South Africa) returns nothing.
  - Wallapop searches around Madrid unless `latitude` and `longitude` are sent, and can return rows far from the centre, above all with `sortBy: "newest"`.
  - OfferUp has no place input at all: the search area is set by OfferUp from the Actor's network, and rows can come from anywhere (a test run on 2026-12-29 returned a listing in Kansas; the README's sample row is in Toronto).
  - Grailed returns active listings only unless `includeSold: true`, which returns sold listings only.
  - LiveAuctioneers keyword searches return upcoming, live and online lots only; past price results need a search URL with `status=archive`.
  - viaLibri sorts by publication year, oldest first (`year.asc`), and mixes fixed-price and auction rows unless `sort` and `listingTypes` are sent.
  - Estate sales include sales far from the city (62 miles in a test run); they leave out auctions unless `saleTypes` is empty or names `OnlineOnlyAuctions`, and return sales that have already started.
  - Kijiji, Chợ Tốt and Swappa read one results page per URL (Swappa 3) unless the page field is raised.
- **Detail modes that cost more or add seller data**: Ricardo defaults to `detailed` (twice the price per row, adds seller name, profile and description): send `responseFormat: "concise"`. Bonanza details add USD 0.03 a row and seller fields: keep `includeDetails: false`. Gumtree and OfferUp details add seller names: keep `includeDetails: false`. Vestiaire Collective adds the seller's description unless `includeDescription: false`. Estate sales add street addresses only with `includeSourceAddress: true`: keep it false. LiveAuctioneers `includeDetails` defaults to true and adds the auction house's lot description: send false unless the user asks about condition. Chợ Tốt `enrichDetails` (default false) does not document what it adds: keep it false.
- **Start fees that dominate small runs**: Vestiaire Collective USD 0.10 and Ricardo about USD 0.014 per run. Put several URLs or keywords in one run where the Actor accepts them, instead of many small runs.
- **Minimum run charges**: no Actor here states a minimum above its start fee.
