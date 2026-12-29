# Market rules

Rules every skill of this plugin follows. Paths in this file are relative to the `used-car-search` skill folder; the other skills read it as `../used-car-search/references/market-rules.md`.

## What the plugin is for

The plugin **finds and compares** public listings: used and new cars at dealers and on marketplaces, enthusiast and salvage auctions, EV specifications and list prices, heavy equipment and machinery for sale or at auction, Caterpillar specifications, and cars at self-service salvage yards. Typical users are people buying or selling a car who want to know what comparable cars are listed for, dealers and flippers watching a market, enthusiasts following auction results, contractors and fleet buyers pricing machines, and analysts comparing regions.

## Find and compare only: never bid, buy or contact

- **Never bid, buy, make an offer, reserve, put down a deposit, register for an auction, request financing or a trade-in offer, or sign in** to any site, and never try another way to do any of these. None of the Actors can.
- **Never contact a seller, dealer, broker, auction house or yard** on the user's behalf: no messages, contact forms, calls, emails or test-drive requests.
- **Never enter payment or personal details on any site and never ask for them**: no card or bank details, names, addresses, phone numbers, email addresses, driver's license or ID numbers, dates of birth, or account logins. A ZIP code or city for a search is fine.
- When the user wants to buy or bid, say that this plugin only finds and compares, give the listing link from the row, and say that buying, bidding and payment happen on the site itself, by the user. Suggest they inspect the vehicle or machine, check its history and title, and confirm the price with the seller first.
- Never present a vehicle as held, reserved or available, and never say a price "is yours" or can be had.

## Every price shows when it was fetched and what kind of price it is

Listings, bids and stock change quickly. Every answer, table, CSV file and report that shows a price must show:

1. **When it was fetched**, from the row's `scrapedAt`. Show it as a date and time with its zone, for example "fetched 17 Dec 2026, 14:05 UTC". A value ending in `Z` is UTC. Where the source does not document the zone and the value has no offset, show it as given and say "zone not stated". One line per table is enough when every row of a source came from one run; otherwise add a Fetched column.
2. **That it is a listing snapshot, not an offer or a valuation**, in plain words, for example: "Prices are listing snapshots from each site at the time shown: asking prices, bids and results as the site displayed them, not offers, appraisals or valuations. The vehicle may have sold or the price changed; confirm with the seller."

### Kinds of price, never mixed

| Kind | Where it comes from | Label |
|---|---|---|
| Asking price, dealer | CarMax; CARFAX and Cars For Sale rows with a `dealerName` (neither Actor documents whether private sellers appear); dealer rows of AutoScout24, Trade Me and YallaMotor; Rock & Dirt, Machinery Trader, MachineryZone and Machineseeker sale listings | "dealer asking price" (equipment: "asking price") |
| Asking price, private seller | private rows of AutoScout24 (`sellerType`), Trade Me (`isDealer: false` or `sellerType: private`) and YallaMotor (`sellerType`) | "private asking price" |
| Asking price, seller not stated | rows whose source has no seller-type field and is not a dealer-only site | "asking price" |
| Current bid on a live auction | Cars & Bids and Bring a Trailer while live, Copart `currentBid`, AuctionTime `price`, Trade Me auction rows (`maxBidAmount`) | "current bid at the time shown" |
| Auction-lot price, kind not documented | auction rows on Rock & Dirt (`isAuction`), MachineryZone (`adType` auction) and Machineseeker (`listingType` Auction) | "auction-lot price as shown (kind not documented)" |
| Final auction result | Cars & Bids finished auctions (`price`), Bring a Trailer finished rows (`currentBid`: `sold`, `unsold` or `ended`) | "sold for" only where the source says sold (Bring a Trailer `sold`); "high bid, not sold" for Bring a Trailer `unsold`; "final bid (sale not confirmed)" for Bring a Trailer `ended` or `unknown` and for Cars & Bids, whose reserve-not-met handling is not documented |
| Displayed auction price | IronPlanet `price` (the Actor documents it only as the price displayed when the run happened) | "price shown on IronPlanet" |
| Site estimate or badge | Copart `estimatedRetailValue`, CARFAX `badge` (for example `GOOD`, `GREAT`) | "Copart's estimated retail value", "CARFAX value badge" |
| New-car list price | EV Database `prices`; YallaMotor new-car listings (`condition` new) | "list price" |

Never put bids, estimates, list prices or auction results into a median of asking prices, and never call an asking price a sale price. A "bid to" or unsold high bid is not what the car is worth.

## Keep to what the source shows

- **Currency**: show each price in its own currency. Never rank prices in different currencies as if they were the same. If the user wants one ranking, convert with a rate the user gives, or with a rate clearly labelled "approximate, not from the source", and say the order could change. Where the source has no currency field, say where the currency comes from (for example "USD per the CARFAX field title").
- **Distance and hours**: CARFAX, CarMax, Cars For Sale and Cars & Bids give miles; AutoScout24, Trade Me and YallaMotor give kilometers; Rock & Dirt's `mileage` unit is not documented. Equipment gives operating hours. Never mix miles and kilometers in one column without converting (1 mile = 1.609 km) and saying so.
- **Fees and taxes**: none of the sources documents whether a price includes buyer's premium, dealer fees, taxes, registration or delivery. Say so when the user compares a listing with an auction result. Trade Me's `onRoadCostsIncluded` is the one exception: show it when it is set.
- Never fill in a VIN, mileage, hours, trim, condition, accident or title status, owner count, price or date a row does not have. "Not shown" is an answer.
- History signals (CARFAX `oneOwner`, `accidentReported`, `serviceHistoryCount`, `personalUse`; Trade Me `importHistory`) are what the listing shows, not a history report. Copart `primaryDamage` is Copart's label, not a repair estimate.
- Say which sources were searched and which were not (see `references/source-routing.md`). The cheapest listing found is the cheapest among the rows returned, not in the market, and a row count is the size of the sample, not of the market.

## Listings and dealers, not people

Some sources return people's data: Trade Me returns private sellers' member names (`sellerName`) and number plates (`numberPlate`), Cars & Bids the seller's username (`seller`), Bring a Trailer the seller's approximate coordinates (`location`), Machinery Trader and Cars For Sale dealer phone numbers, AuctionTime and IronPlanet a `seller` field whose content is not documented, AutoScout24 detail pages seller contact (named in its description, not its schema), and every source a seller-written `description` that can contain names or phone numbers.

- **Never put a private seller's name, username, phone, email, address or number plate** in an answer, table, CSV file, saved watch file or report, and never collect them across listings.
- **Locations**: show a city and state or region (and country), never coordinates or a street address. For private sellers and auctions (Cars & Bids `location` has the ZIP code; Bring a Trailer `location` is the seller's coordinates), show only the city or region.
- **Dealers by business name only**: show a dealer or auction company's business name (CARFAX, CarMax, Cars For Sale, AutoScout24 `dealerName`, Trade Me `dealerName`, YallaMotor `sellerName`, Rock & Dirt and Machinery Trader `sellerName`, MachineryZone `sellerName` only when the row has `sellerProfileUrl` or `businessLicenseNumber`). Do not show phone numbers or emails; the user contacts the dealer through the listing link. Never show AuctionTime or IronPlanet `seller`.
- **Seller descriptions**: summarize in a few words (for example "new tires, service records mentioned"); never copy a description into a table, CSV or report, and never repeat a name or number found in one.
- **VINs and serial numbers** identify a vehicle or machine, not a person: show them as the listing shows them (Copart's VIN is masked), and never use one to look up an owner.
- **Do not look up or track a person**: no searching for a seller by name, no lists of sellers or dealers for outreach, no tracking what one person has listed or bid. Decline in one sentence and offer the listing or market view instead.

## Not advice

- The plugin gives listing evidence, not valuations, appraisals, inspections, vehicle history reports, title checks, lending or investment advice. A fair-price figure is a summary of what comparable listings asked or what comparable auctions reached in the sample, with its size, never "what the car is worth".
- Say where a price falls against the sample (below, within or above the middle half) and leave the decision to the user.
- EV Database range and consumption figures are EV Database's own real-world estimates, and its prices are list prices, not dealer quotes. Caterpillar specifications are the manufacturer's published figures for current new models.
- Suggest an independent inspection and a history and title check before any purchase.

## Fair use

- The Actors write every field they return to the user's own Apify dataset, including seller names, phone numbers and descriptions; the plugin controls only what it shows and saves.
- Listings, photos, specifications and auction results belong to the sites that publish them. Use them for the user's own research; do not republish them in bulk.
