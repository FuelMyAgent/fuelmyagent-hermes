# Normalized property rows

Every listing or sold row, whatever the source, is shown and exported in these columns. Leave a column empty when the source does not give it; never fill it with a guess.

| Column | Meaning | Rule |
|---|---|---|
| `source` | portal or register | Compass, HAR, Trulia, Rightmove, OnTheMarket, PropertyPal, Idealista, Immobiliare.it, Immowelt, Domain, realestate.co.nz, Dubizzle, Zameen, Crexi, Land Registry, NYC DOF |
| `status` | `for sale`, `for rent`, `sold`, `under offer`, `coming soon`, `auction` | from the row's status or listing type |
| `price` | number | asking price, rent or sold price as the source gives it |
| `currency` | ISO code | USD, GBP, EUR, AUD, NZD, AED, PKR; PropertyPal per row |
| `pricePeriod` | `total`, `week`, `month`, `year` | rents: Domain and realestate.co.nz weekly; Rightmove, Idealista, Immobiliare, Compass, Trulia monthly; OnTheMarket and PropertyPal per row; Dubizzle as shown (usually yearly) |
| `priceText` | the source's wording | keep "Offers over", "Guide price", "Auction", "Price withheld", "PKR 1.65 Crore" |
| `address` | street address as published | Rightmove and Immowelt may omit the house number |
| `area` | city, suburb, borough, community | |
| `postcode` | ZIP or postcode | |
| `bedrooms`, `bathrooms` | numbers | Italian `rooms` (locali) counts all rooms, not bedrooms: keep it in `rooms` |
| `sizeSqft`, `sizeSqm` | living area | convert with 1 m² = 10.7639 sq ft and fill both; Zameen `areaSqft` is already converted |
| `pricePerSqft`, `pricePerSqm` | price divided by size | use the source's value when it has one; compute only for sale or sold prices, never for rents unless asked |
| `propertyType` | house, flat, townhouse, land, office... | translate site-language labels (Piso, Appartamento, Wohnung) into English |
| `listedDate`, `soldDate`, `daysOnMarket` | dates as YYYY-MM-DD | |
| `agentName`, `agentPhone`, `agentEmail`, `agency` | business contact on the listing | private sellers (Dubizzle `sellerType: owner`) stay on their own row only |
| `url` | the listing or record page | always keep it so the user can check |
| `latitude`, `longitude` | | |

## Field mapping

| Source | price | size | agent |
|---|---|---|---|
| Compass | `price`, `currency` | `livingAreaSqFt` | `agentName`, `agentPhone`, `brokerage` |
| HAR | `price` (cut from `originalPrice`) | `squareFeet` | `agentName`, `brokerage`, `brokeragePhone` (office) |
| Trulia | `price`, `currency` | `livingAreaSqft` | `brokerName` |
| Rightmove | `priceGbp`, `priceFrequency` | `sizeSqft` | `agentName`, `agentPhone` |
| OnTheMarket | `priceValue`, `priceFrequency` | none | `agentName`, `agentPhone` |
| PropertyPal | `price.amount`, `price.currency`, `price.rentFrequency` | none | `agent.organisation`, `agent.phone` |
| Idealista | `price`, `pricePeriod` | `size` (m²) | `agencyName` |
| Immobiliare.it | `price` | `areaSqm` | `agencyName`, `agencyPhone` |
| Immowelt | `price`, `priceType` | `livingAreaSqm` | `agencyName` (rarely) |
| Domain | `price` or `priceDisplay` | none (land: `landSize`, `landUnit`) | `agentName`, `agentPhone`, `agentEmail` |
| realestate.co.nz | `price` or `priceText` | none (`landSize` is land) | `agentName`, `agentPhone`, `agencyName` |
| Dubizzle | `price`, `currency` | `areaSqft` | `agencyName`, `sellerName`, `phone` |
| Zameen | `pricePkr`, `priceDisplay` | `areaSqft` | `agentName` (detail only) |
| Crexi | `price` or `leaseRateText` | `squareFeet` | `brokerName`, `brokerCompany`, `brokerPhone` |

## Deduplication

- Within one source, drop repeated listing IDs.
- Across sources (Rightmove and OnTheMarket, Compass and Trulia, Idealista and Immobiliare.it in Italy), treat two rows as the same home when the normalized address matches (lower case, punctuation and unit words removed) and the price is within 1 percent, or when the coordinates are within about 30 metres and bedrooms match. Keep the row with more filled columns, add the other source's URL in Notes, and count the duplicates removed.
- Never merge a listing with a sold record: they are different events even for the same house.

## Comparing homes

- Compare like with like: the same currency, the same rent period, and sale with sale. Convert a weekly rent to monthly with × 52 / 12 and say so. Do not convert currencies unless the user asks; then name the rate and its date.
- For a shortlist comparison, give one column per home and rows for price, price per sq ft or m², bedrooms, bathrooms, size, type, status, days on market, fees or tax where the source gives them (HAR `hoaFee` and `taxAmount`, Domain `stampDutyEstimate`), agent and link.
- Mark a price cut when the source shows one (HAR `originalPrice`, Idealista `priceDropPercent`, Rightmove `listingStatus: reduced`).

## CSV export

Write the columns in the order of the first table, one row per home, UTF-8 with a header row, file name `<area>-<status>-<YYYY-MM-DD>.csv` in the working folder, or as a downloadable file in chat. Add `notes` last for duplicate sources, warnings and "price withheld".
