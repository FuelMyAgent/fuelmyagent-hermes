# Fair-price method

How to turn comparable listings and auction results into a price range and say where one vehicle or machine falls in it. Paths in this file are relative to the `fair-price-check` skill folder. Kinds of price and the people rules are in `../used-car-search/references/market-rules.md`; columns and normalization are in `../used-car-search/references/listing-format.md`.

The numbers below (year window, mileage and hours bands, minimum sample sizes, the 15-row line) are **this plugin's own rules of thumb**, not industry standards. Say so when the user asks how the range was worked out.

## What the result is, and what it is not

The result is "what comparable cars or machines were listed for, or reached at auction, in this sample, at the time shown". It is not a valuation, an appraisal, a trade-in or instant-offer value, or a price the user will get or pay. Never write "worth", "market value" or "you should pay".

## Pick the comparables

A row is a comparable when all of these hold:

1. **Same make and model** (and same body where the model has several, for example a pickup's cab style when rows show it). Trim must match when the user gave one and the row shows one; rows without trim are kept and counted.
2. **Model year within one year** of the target (cars) or **within two years** (equipment). AutoScout24 gives `firstRegistration`, a registration date: use its year and say so.
3. **Mileage within ±25 percent** of the target's, but never a band narrower than ±10,000 miles or ±15,000 km (cars); **hours within ±30 percent**, never narrower than ±500 hours (equipment). Rows without mileage or hours are kept only when there are fewer than 10 rows with them, and counted.
4. **Same country and currency.** Never mix US and European rows, or NZD and AUD.
5. **Same condition**: used with used; leave out new and certified rows for a used target unless the target is new or certified.
6. **A real price of the kind being summarized** (see below): drop rows with no price, "call for price" or "price on request", and say how many.

When fewer than 10 rows match, widen one step at a time and say which: the year window to ±2 (equipment ±3), then the mileage or hours band to ±40 percent, then trim. Never widen make, model, country or currency.

## Kinds of price, summarized separately

| Kind | Rows | Use |
|---|---|---|
| Asking prices, dealers | dealer rows (see `../used-car-search/references/market-rules.md`) | main range |
| Asking prices, private sellers | private rows where the source tells them apart | separate range when there are at least 5 |
| Finished auction prices | Cars & Bids finished rows; Bring a Trailer `sold` rows | separate range, labelled with what the source says (Cars & Bids "final bid, sale not confirmed") |
| High bids on unsold cars | Bring a Trailer `unsold` | listed, never in a range |
| Live bids, estimates, badges, list prices | live auctions, Copart `estimatedRetailValue`, CARFAX `badge`, EV Database and YallaMotor new prices | shown beside the ranges as the site's own signal, never in a range |

When the source does not say whether a seller is a dealer, put the row in "asking prices, seller not stated" and keep it out of the dealer and private ranges.

## Figures for each kind

1. **Sample**: count the rows used, and say how many of all rows were dropped and why ("40 listings returned; 26 comparable; 6 another trim, 5 outside the mileage band, 3 no price").
2. **With fewer than 5 comparables**: list them (price, year, mileage or hours, link) and say the sample is too small for a range.
3. **With 5 or more**: the median price, and the lowest and highest.
4. **With 10 or more**: also the middle half (25th to 75th percentile).
5. **Mileage or hours effect, with 15 or more rows that have both price and mileage or hours**: fit a straight line of price against mileage (or hours) by least squares, and give the slope as "about <currency> X less per 10,000 miles (or 10,000 km, or 1,000 hours) in this sample" and the line's price at the target's mileage as "rough mileage-adjusted figure from this sample". Leave it out when the slope is positive or the rows span less than 20,000 miles, 30,000 km or 1,000 hours, and say why.
6. **Where the target falls**: when the user gives a price for the target (a listing they found or an offer they have), say whether it is below the middle half, within it, or above it, and by how much from the median. With only 5 to 9 rows, compare with the median and the lowest and highest only.

## Equipment

Use the same steps with make, model, year (±2) and hours (±30 percent). Keep machines with different attachments or configurations apart when the rows show them (for example a mini excavator with or without a cab, when `specifications` says so). Machineseeker has no hours field: compare its rows by year and condition only, and say so. IronPlanet and AuctionTime rows are auction lots with current or displayed prices: show them beside the asking-price range, never in it.

## Caveats to state, in two or three sentences

- Asking prices are what sellers asked, often above what cars sell for; auction prices depend on the day, the reserve and the fees, which the sources do not document.
- Condition, options, history, color and location are not fully visible in the rows; a sample from one or two sites, capped at the rows requested, is indicative, not a survey.
- The figures are listing snapshots from the fetched time; the market and the listings change.

## Answer layout

```
## <Year make model trim>, about <mileage or hours>: fair-price check (<date>)

Sample: <n> comparables from <sources> (<rule used: years, mileage band, country>); <m> other rows left out (<reasons>).

| Kind | Comparables | Median | Middle half | Lowest to highest |
| Dealer asking prices (<currency>) | ... |
| Private asking prices (<currency>) | ... |
| Finished auctions on Cars & Bids (final bid, sale not confirmed) | ... |

Mileage effect in this sample: about <currency> X less per 10,000 miles; rough figure at <target mileage>: <currency> Y.
Your price <currency> Z is <below / within / above> the middle half of dealer asking prices (<n> listings).
Site signals: <CARFAX badges seen, Copart estimates, list prices>, shown as the site's own.

Fetched <first> to <last, with zone>. Listing snapshots, not offers or valuations.
Apify cost: about USD X for N rows in M runs, billed to your Apify account.
```
