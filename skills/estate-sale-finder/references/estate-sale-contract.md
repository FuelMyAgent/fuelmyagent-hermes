# Estate sale contract

What to send to, and read from, `estate-sale-garage-sale-finder`. Paths in this file are relative to the `estate-sale-finder` skill folder. Field names are the Actor's own, read from its input and dataset schemas on 2026-12-17. Prices are in `../classifieds-search/references/price-table.md`; what may be shown is in `../classifieds-search/references/resale-rules.md`.

The Actor lists upcoming and in-progress US sales from EstateSales.NET city pages: estate sales, moving sales, garage and tag sales, and, when asked, online auctions. One row is one sale. **It returns no items and no prices**: it is for finding sales to visit or browse, not for pricing.

## Input

```json
{
  "locations": [{ "city": "Columbus", "state": "OH" }],
  "saleTypes": ["EstateSales", "MovingSales", "GarageSales", "TagSales"],
  "maxResults": 25,
  "includeSourceAddress": false
}
```

- `locations`: up to 10 `{city, state}` pairs, with a two-letter US state code. **Always send it**: the default is New York, NY, billed up to 25 sales. Use the user's city; there is no ZIP code or radius search. **Sales far from the city come back too**: a test run for Columbus, OH on 2026-12-29 returned a sale in Dayton, 62 miles away. Use `distanceMiles` to keep the sales within the distance the user wants (30 miles when they give none; this is the plugin's own choice), and say how many were farther away.
- `startUrls` (EstateSales.NET city pages such as `https://www.estatesales.net/NY/New-York`) is accepted, but whether the default `locations` also runs when only `startUrls` is sent is not documented. The plugin sends `locations` only.
- `saleTypes`: the source's labels, `EstateSales`, `GarageSales`, `MovingSales`, `TagSales`, `OnlineOnlyAuctions`. The default leaves auctions out. Send `[]` for every type, including auctions, when the user wants them. Garage and tag sales appear only when EstateSales.NET lists them, and the runs the README describes had none.
- `maxResults`: 1 to 100, shared across all cities. Duplicates across city pages count once.
- **Keep `includeSourceAddress` false.** The user opens the sale link for the address.

## Output fields to read

| Field | Meaning |
|---|---|
| `saleId` | EstateSales.NET sale ID |
| `title` | the organizer's sale title (free text; may be shown, since it is the public name of the sale) |
| `saleType` | the source's label, for example `EstateSales` |
| `city`, `state` | where the sale is |
| `distanceMiles` | distance from the searched city, as the source reports it |
| `startDate`, `endDate` | start and end times; UTC (`Z`) in the README and in a test run on 2026-12-29, an offset such as `-04:00` in the schema. Convert UTC to the sale's local time and name the zone |
| `sourceUrl` | the sale's page on EstateSales.NET (address, photos, hours and terms are there) |
| `imageUrl` | a cover photo |
| `fetchedAt` | fetched time |

Never show `streetAddress` (empty with `includeSourceAddress` false) or `postalCode` (always returned; the Actor does not document whether a sale is at a private home, so the plugin shows city and state only).

## Columns in chat

| Column | From |
|---|---|
| Dates | `startDate` to `endDate`, in the sale's local time with the zone named; "zone not stated" when there is none |
| Sale | `title` |
| Type | `saleType` as words (estate sale, moving sale, garage sale, tag sale, online auction) |
| Place | `city`, `state` |
| Distance | `distanceMiles` from the searched city |
| Link | `sourceUrl` |

Sort by `startDate`, soonest first, unless the user asks for distance order. There is no date filter: the run includes sales that have already started. Leave out sales whose `endDate` is before the fetched time, and mark sales in progress.

## What it cannot give

- No item lists, prices or photos beyond the cover; no organizer names or contacts. The sale page on EstateSales.NET has the address and photos; whether it lists organizer contacts is not documented.
- Only the US, by city.

Summary record: key-value store `SUMMARY` (outcome `DATA`, `EMPTY`, `BLOCKED`, `REJECTED` or `FAILED`; records delivered; pages processed and failed; warnings).
