# Listing format

How listing rows are normalized, shown and saved. Paths in this file are relative to the `used-car-search` skill folder; the other skills read it as `../used-car-search/references/listing-format.md`. The rules on fetched times, kinds of price and people are in `references/market-rules.md`.

## Columns for cars

One row per listing or auction, in this order. Leave out a column that is empty for every row.

| Column | From |
|---|---|
| Source | CARFAX, CarMax, Cars For Sale, AutoScout24, Trade Me, YallaMotor, Cars & Bids, Bring a Trailer, Copart |
| Vehicle | year, make, model and trim: `year`/`make`/`model`/`trim` (CARFAX, Cars For Sale, YallaMotor), `model` with trim text (CarMax), `modelDetail` (Trade Me), `firstRegistration` plus `make`/`model` (AutoScout24; registration date, not model year), `title` where the parts are missing |
| Price | the price with its currency, as `references/market-rules.md` describes |
| Kind | dealer asking / private asking / asking (seller not stated) / current bid / final bid / sold / high bid, not sold / estimate / list price |
| Mileage | `mileage` (miles: CARFAX, CarMax, Cars For Sale, Cars & Bids), `mileageKm` (AutoScout24, YallaMotor), `odometerKm` (Trade Me), with the unit |
| Details | a few of: fuel, transmission, body, drive, color, power, engine, as the row has them |
| History signals | CARFAX `oneOwner`, `accidentReported`, `serviceHistoryCount`; Trade Me `importHistory` (show `1` or `NZ New` as "NZ new" and `0` as "imported", other values as given); Copart `primaryDamage` |
| Seller | "dealer: <business name>" or "private seller" (never a private name); empty when not stated |
| Location | city and state or region; CARFAX `distanceMiles` from the ZIP code |
| VIN | `vin` as shown (Copart's is masked) |
| Link | `listingUrl` (CARFAX, AutoScout24), `url` (CarMax, Cars For Sale, Trade Me, YallaMotor, Cars & Bids, Bring a Trailer), `lotUrl` (Copart) |
| Fetched | `scrapedAt`; one line under the table when every row of a source came from one run |

## Columns for equipment

| Column | From |
|---|---|
| Source | Rock & Dirt, Machinery Trader, MachineryZone, Machineseeker, IronPlanet, AuctionTime |
| Machine | `year`, `make` or `manufacturer`, `model`, `category` or `machineType`; `title` where make and model are missing (IronPlanet and AuctionTime usually) |
| Price | `price` with `currency` (Rock & Dirt, Machinery Trader, Machineseeker) or `priceCurrency` (MachineryZone); IronPlanet and AuctionTime `priceDisplay` as shown; "price on request" or "call for price" when `price` is null |
| Kind | asking / current bid / auction lot / price shown on IronPlanet |
| Hours | `hoursUsed` (Rock & Dirt), `hours` (others); Machineseeker has no hours field |
| Condition | `condition` as given (new, used, or the seller's text) |
| Location | city, state or region, country |
| Serial or VIN | `serialNumber`, `vin`, `stockNumber` as shown |
| Seller | dealer business name as `references/market-rules.md` allows |
| Auction date | `auctionDate` (AuctionTime, IronPlanet) as shown; Rock & Dirt `isAuction` |
| Link | `listingUrl` (Rock & Dirt, MachineryZone, IronPlanet, AuctionTime), `url` (Machinery Trader, Machineseeker) |
| Fetched | `scrapedAt` |

## Normalize

- **Duplicates**: within one source, keep one row per listing ID. Across sources, treat two rows as the same vehicle or machine only when their VIN or serial number match exactly; never merge on title, price or photos alone.
- **Out-of-scope rows**: drop rows that do not match what the user asked (another make or model, another country, a sample search the Actor ran because a field was missing) and say how many were dropped and why. Do not drop rows only because they look expensive or cheap.
- **Listing types**: keep sale listings, auction lots, rental and wanted ads apart. Label Rock & Dirt `isAuction: true` rows, MachineryZone `adType` other than sale, Machineseeker `listingType` "Auction" and Trade Me auction rows (`listingFormat`), and leave them out of asking-price figures. Leave Rock & Dirt `type` Parts, Attachments and Dismantled out when the user asked for whole machines, and say so.
- **Numbers**: use the numeric `price` field, never a parsed `priceText` when a number exists (MachineryZone's `priceText` can be in another currency than `price`). IronPlanet and AuctionTime have no numeric currency field: read the currency from `priceDisplay` only when it shows one (for example "US $2,750"), otherwise say "currency not shown".
- **Years**: AutoScout24 gives `firstRegistration` (for example `2019-03`, or `03/2022` as in the README), which is the registration date, not necessarily the model year; label it "first registered". Bring a Trailer's `year` is text.
- **Times**: keep `scrapedAt` as given; convert to the user's time zone only when it is known and the value carries a zone.

## Layout in chat

```
## <What was searched>: <n> listings from <sources> (<date>)

Cheapest / median / highest asking price in this sample: <figures per currency and kind>
| Source | Vehicle | Price | Kind | Mileage | Seller | Location | Link |
<first 15 rows, cheapest first unless the user asked for another order>

Fetched <time and zone> (<source>), <time and zone> (<source>). Prices are listing snapshots, not offers or valuations; confirm with the seller.
Not searched: <sources or places not covered>
Apify cost: about USD X for N rows in M runs, billed to your Apify account.
```

## CSV file

When the user wants a file, or there are more than 15 rows, write `listings-<subject>-<YYYY-MM-DD>.csv` in the working folder (in a chat app, offer it as a download) with these columns:

`source, fetched_at, kind, price, currency, year, make, model, trim, mileage, mileage_unit, hours, condition, fuel, transmission, body, seller_type, dealer_name, city, region, country, vin_or_serial, listing_url`

Leave out descriptions, private seller names or usernames, phone numbers, emails, street addresses and number plates. Put the snapshot sentence from `references/market-rules.md` in the chat answer next to the file.
