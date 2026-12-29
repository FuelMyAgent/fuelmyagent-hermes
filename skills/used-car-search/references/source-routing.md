# Source routing

Which Actor covers which place and need. Paths in this file are relative to the `used-car-search` skill folder; the other skills read it as `../used-car-search/references/source-routing.md`. Contracts: `references/car-listing-contracts.md` (car listings), `../car-auctions/references/auction-contracts.md`, `../ev-specs/references/ev-contract.md`, `../equipment-prices/references/equipment-contracts.md`, `../salvage-yard-search/references/row52-contract.md`. Prices: `references/price-table.md`.

## Used and new cars by place

| Place | Main source | Second source | How the search is given | Price and distance |
|---|---|---|---|---|
| United States | CARFAX (`carfax-used-cars-scraper`) | CarMax (`carmax-scraper`) for CarMax stores; Cars For Sale (`cars-for-sale-scraper`) only with a CarsForSale.com URL the user gives | CARFAX: 5-digit ZIP code plus make and model; CarMax: a `/cars/<make>/<model>` URL | USD, miles |
| European countries with an AutoScout24 site | AutoScout24 (`autoscout24-scraper`) | none | an autoscout24.com search URL with the country's `cy=` code (see the contract) | listing currency (`currency`), kilometers |
| New Zealand | Trade Me Motors (`trade-me-motors-scraper`) | none | free text, make, model, year, price, odometer, body, fuel, seller type, listing format | NZD, kilometers |
| UAE, Saudi Arabia, Qatar, Kuwait, Oman, Bahrain, Egypt | YallaMotor (`yallamotor-gcc-car-scraper`) | none | a YallaMotor URL on the country's subdomain, with city, make and model in the path | local currency (`currency`), kilometers |

AutoScout24's README names autoscout24.com, .de, .it, .fr, .be, .nl, .at, .es and .pl "and more"; Switzerland is not named. The US sources cover the US only; the Actors do not document Canada, Puerto Rico or other territories.

**Not covered**: the UK, Ireland, Canada, Australia, Japan, India, Latin America, Africa outside Egypt, Asia outside the Gulf, and Switzerland as a separate market; private-party US marketplaces; dealer trade-in or instant-offer values; motorcycles and RVs as separate categories (a source may still list them). Say so, and do not stretch a source to a place it does not document.

## Auctions

| Need | Source | Live or finished | Notes |
|---|---|---|---|
| Enthusiast cars, finished results by make or model | Cars & Bids (`cars-and-bids-scraper`) | both: search and past-auctions pages include finished auctions | the only searchable source of finished auction prices here; miles, VIN; no end date; whether a reserve-not-met auction is told apart from a sale is not documented |
| Enthusiast cars, what is live now | Bring a Trailer (`bring-a-trailer-auctions-scraper`) | live page; finished results only for listing URLs the user gives | cannot search BaT's archive; no mileage or VIN fields |
| Salvage auction lots | Copart (`copart-public-search-scraper`) | current lots only, no sold prices | keyword only; masked VIN, primary damage, Copart's estimated retail value, yard, sale date |
| Equipment auctions | IronPlanet and AuctionTime (see `../equipment-prices/references/equipment-contracts.md`) | current listings only, no hammer prices | first results page of each URL only |

**Not covered**: sold prices from Copart, IronPlanet and AuctionTime; a search of Bring a Trailer's archive; other auction houses. Say so.

## EVs

- Specs, real-world range estimates and new list prices: EV Database (`ev-database-scraper`), with regional indexes `eu`, `uk`, `nl`, `de`, `fr`, `it`, `es`. Prices are given for Germany and the Netherlands (EUR) and the UK (GBP). No US EPA figures or US prices.
- Used EVs for sale: the car listing sources above, with an electric filter where the source has one (AutoScout24 fuel type in the URL, Trade Me `fuel`), or the make and model (CARFAX, CarMax, YallaMotor).

## Heavy equipment and machinery

| Need | Source | How the search is given |
|---|---|---|
| US dealer listings (construction, trucks, trailers, attachments) | Rock & Dirt (`rock-and-dirt-scraper`), main | a Rock & Dirt search or listing URL |
| US dealer listings, second source | Machinery Trader (`machinery-trader-scraper`) | a Machinery Trader category, search or listing URL |
| European listings | MachineryZone (`machineryzone-scraper`) | a MachineryZone category, brand, model or listing URL |
| Industrial and workshop machinery (CNC, lathes, presses, forklifts), worldwide sellers | Machineseeker (`machineseeker-scraper`) | keywords (machine type, maker or model) or Machineseeker URLs |
| Equipment auctions open now | IronPlanet (`iron-planet-scraper`; .com, .ca, .co.uk, .com.au) and AuctionTime (`auctiontime-scraper`) | an IronPlanet or AuctionTime search or category URL |
| Specifications of current Cat models | Caterpillar (`caterpillar-catalog-scraper`) | a cat.com product page URL |

Whether Rock & Dirt, Machinery Trader and AuctionTime share inventory is not documented: when combining Rock & Dirt and Machinery Trader, drop duplicates by serial number or VIN; AuctionTime rows have neither, so its rows are kept apart as auction items.

**Not covered**: equipment auction results (hammer prices), rental rates, new-equipment dealer quotes, specifications of makes other than Cat, parts catalogs. Say so.

## Salvage-yard cars and parts

- Cars at Pick-n-Pull self-service yards in the US and Canada that are listed on Row52 (`row52-scraper`): by make, model, year range, yard, or ZIP code and radius. No part prices (each yard's price list is a link). Other junkyard chains are not covered.

## When a place or need is not covered

Say which part is not covered and offer what is: for example, for a car in Canada, "None of this plugin's sources covers Canada; I can show US listings near the border on CARFAX if that helps." Never run a source on a place it does not document without saying the result may be empty and getting a yes for a small test run.
