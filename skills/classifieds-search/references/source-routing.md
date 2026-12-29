# Source routing

Which Actor covers which place and which kind of item. Paths in this file are relative to the `classifieds-search` skill folder; the other skills read it as `../classifieds-search/references/source-routing.md`.

## Local classifieds by place

| Place | Site | Actor | How the place is set | Notes |
|---|---|---|---|---|
| United States, 26 metro areas | Craigslist | `craigslist-scraper` | `city` enum: sfbay, losangeles, newyork, chicago, dallas, houston, miami, seattle, boston, washingtondc, philadelphia, atlanta, phoenix, denver, sandiego, portland, detroit, minneapolis, tampa, sacramento, lasvegas, austin, orlando, nashville, charlotte, sanantonio | one metro per run; other Craigslist cities cannot be selected; cheapest source |
| United States (area set by OfferUp) | OfferUp | `offerup-us-marketplace-scraper` | none: OfferUp sets the search area from the Actor's network | use for a US-wide keyword snapshot; filter rows by `location` afterwards and say the area was not chosen |
| Canada | Kijiji | `kijiji-ca-scraper` | the Kijiji search URL (city and category in the path) | URL input only; tell the user before the first run that Kijiji's terms restrict automated collection without its permission |
| United Kingdom | Gumtree | `gumtree-scraper-au-uk-nz-za` | `regions: ["uk"]`, plus the `location` text filter | |
| Australia | Gumtree | `gumtree-scraper-au-uk-nz-za` | `regions: ["au"]`, plus `location` | |
| New Zealand | Trade Me (Gumtree NZ has closed) | `gumtree-scraper-au-uk-nz-za` | `regions: ["nz"]`, plus `location` | price kind on Trade Me rows not documented |
| Spain | Wallapop | `wallapop-listings-scraper` | `latitude`, `longitude` (approximate city centre) and `countryCode: "ES"` | the centre is not a limit: rows can come from anywhere in Spain, so filter by `location`; only Spain is documented |
| Switzerland | Ricardo | `ricardo-ch-scraper` | none (Switzerland only); `locale` de, fr or it sets the site language | auction and fixed-price listings mixed; no sold prices |
| Vietnam | Chợ Tốt, Xe Chợ Tốt | `chotot-com-scraper` | the search URL (see `references/classifieds-contracts.md`) | URL input only; Vietnamese keywords work best |
| Online, ships to the buyer (US dollars; some GBP) | Bonanza | `bonanza-marketplace-scraper` | none | listings with shipping cost |

South Africa is not covered: the Gumtree Actor's `za` region returns nothing, because gumtree.co.za refuses automated access.

## By kind of item

| Item | First choice | Also | Skill |
|---|---|---|---|
| Anything second-hand near a place | the local site for the place above | Bonanza for an online price | `classifieds-search` |
| Used phones (Swappa's other tech categories are untested by the Actor) | Swappa (`swappa-listings-scraper`, product pages; US) | the local site; Bonanza | `used-device-prices` |
| Designer and streetwear clothing, shoes and accessories | Grailed (`grailed-fashion-scraper`; active and sold, USD) | Vestiaire Collective (`vestiaire-collective-scraper`) for luxury bags, watches and fashion | `fashion-resale` |
| Art, antiques, jewelry, watches, coins and collectibles at auction | LiveAuctioneers (`liveauctioneers-scraper`; upcoming lots and past price results) | | `collectibles-auctions` |
| Rare, antiquarian, first-edition and out-of-print books | viaLibri (`vialibri-books-scraper`; many booksellers and marketplaces) | | `rare-book-search` |
| Estate, moving, garage and tag sales to visit | EstateSales.NET (`estate-sale-garage-sale-finder`; US cities) | | `estate-sale-finder` |
| What an item sells or lists for | the sources above, by kind of price | | `resale-price-check` |

## Where sold prices exist

Only two sources return sold prices: **Grailed** (`includeSold: true`) and **LiveAuctioneers** (a search URL with `status=archive`). Every other source returns current listing prices only (Ricardo, Swappa, Vestiaire Collective, viaLibri and Bonanza say so in their READMEs): asking prices, except Ricardo auction rows, Trade Me rows and viaLibri auction rows, whose price kind is not documented. Say this whenever the user asks what something "sells for" outside fashion and auctions: the figures are asking prices.

## Not covered

- Local classifieds in other countries (for example Germany, France, Italy, the Netherlands, Ireland, India, Latin America, Japan or South Africa), and US cities outside Craigslist's 26 metro sites except through OfferUp's unchosen area.
- eBay, Facebook Marketplace, Vinted, Depop, Poshmark, Mercari and other marketplaces this plugin has no Actor for.
- Sold prices outside Grailed and LiveAuctioneers; price history; item lists or prices inside estate sales.
- Cars and other vehicles as a market (Craigslist's `cta` category exists, but used-car pricing is a separate job), property and jobs. Mourjan (UAE jobs, property and cars) and comparis.ch (Swiss cars and property) were reviewed and left out.

Say what is not covered instead of guessing, and offer the nearest source only with the user's agreement (for example the nearest Craigslist metro).
