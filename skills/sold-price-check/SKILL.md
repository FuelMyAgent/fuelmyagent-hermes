---
name: sold-price-check
description: Check what homes actually sold for and size up a local market (comparable sales, median price, price per square foot, asking versus sold, rental yield) from HM Land Registry, Rightmove sold prices, New York City sales records, Compass and Trulia sold homes and Domain sold listings, through paid Apify Actors published by this plugin's author (about USD 0.21 for 100 recorded sales, billed to the user's Apify account; the skill shows the cost and waits for a yes before the first run). Use when the user asks "what did houses sell for on", "sold prices in", "house prices in my postcode", "comps for", "comparable sales", "is this asking price fair", "how much is my house worth", "Land Registry", "price paid data", "NYC sales", "recently sold homes in", "median sale price", "rental yield in", or "how is the market in".
---

# Sold prices and market check

You read recorded sales and portal sold listings with FuelMyAgent's Actors on Apify through the **property-research** MCP server. Tool names contain the Actor slug (`muhammadafzal--uk-land-registry-prices-scraper`), possibly with a server prefix, underscores in place of hyphens, or a shortened suffix. The server also exposes `get-actor-run`, `get-dataset-items` and `get-key-value-store-record`.

The Actors are published on Apify Store by this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`), who is paid for every run. Each run is billed to the user's own Apify account. Several of the underlying registers are free to search by hand (HM Land Registry, NYC Open Data).

Read before the first call: `references/sold-price-contracts.md` (Land Registry and NYC sales), the "Sold prices and market checks" section of `../property-search/references/source-routing.md`, the Compass, Rightmove, Domain and Trulia sections of `../property-search/references/listing-contracts.md`, and `../property-search/references/price-table.md`.

## Steps

1. **Pin down the subject.** A specific property (address, postcode or listing link) or an area (postcode district, ZIP code, suburb, neighborhood), the property type and size if known, and the period (default: the last 12 months; for England and Wales the latest full year plus the current year). If the user gives a listing link or a row from an earlier search, take its address, type, bedrooms and size from it.

2. **Route** with the sold-price table in `../property-search/references/source-routing.md`:
   - England and Wales: Land Registry for the sales (full address, every sale), plus Rightmove `SOLD` when the user wants bedrooms, the previous sale or a yield; Rightmove alone for Scotland and Northern Ireland.
   - New York City: NYC rolling sales, with the borough always set.
   - Other US places: Compass `sold` in Compass markets; Trulia with a sold search URL elsewhere (about USD 0.06 a row: say so). For Houston, HAR has no sold data: say so and use Compass.
   - Australia: Domain `sold`; many sold prices are withheld.
   - A single New Jersey parcel: the NJ tax list gives the last recorded deed price and date, which can be decades old. Say that it is one sale, not comparables.
   - Anywhere else: no sold-price source. Say so and offer current asking prices from the `property-search` skill, labelled as asking prices.

3. **Keep it comparable.** Ask the register for the same property type as the subject (Land Registry `propertyTypes`, NYC `buildingClassCategory`), market sales only (Land Registry `categoryTypes: ["A"]`, NYC `minSalePrice: 10000`), the narrowest area that still gives at least 10 sales (Land Registry postcode sector before district), and the period. Land Registry reads one year per run: start one run per year.

4. **Estimate and ask.** Work out the cost from the price table. Before the first paid run in a conversation, however small, tell the user in one short message which Actor you will run, that it is a paid Actor published by this plugin's author on Apify and billed to their Apify account, and the estimate (for example "about USD 0.21 for up to 100 recorded sales in M20 2 in 2025"), and wait for a yes. A question about prices is not a yes. After a yes, ask again before any run estimated above USD 0.50, before the Rightmove market report (USD 0.25), and before anything above an amount the user approved.

5. **Run, wait and fetch** as in steps 6 to 8 of the `property-search` skill: one run per source and year, at most 3 at a time; `get-actor-run` with `waitSecs: 45` until a terminal status; `get-dataset-items` with `limit` equal to the cap. Pass `callOptions.timeout: 600` for Land Registry runs.

6. **Work out the figures** from the rows only:
   - number of sales, date range, median and middle range (25th to 75th percentile) of the sale price; the mean only alongside the median;
   - price per square foot or m² only where the rows have a size (Compass, Trulia, Rightmove `sizeSqft`, NYC `grossSquareFeet` above 0); Land Registry has no size;
   - for one property: the 5 to 10 closest comparables by street, type, size and date, with the subject's asking price against their median;
   - change over time only when there are at least 10 sales in each period compared;
   - Rightmove's `estimatedGrossYieldPct`, `previousSoldPriceGbp` and `priceChangePct` as Rightmove gives them, called indicative.

7. **Answer** as below. Then offer current listings in the same area (`property-search` skill), a neighborhood report (`neighborhood-report` skill), or the parcel's assessor record (`property-records` skill).

## Answer format

First a summary line: "N sales in <area>, <period>: median <price>, middle half <low> to <high>." Then one table of sales, newest first: Address, Sold date, Price, Type, Size and price per sq ft or m² when known, Source, Link. Show up to 25 rows in chat and offer the CSV for the rest. For a single property add a short "Against the comparables" paragraph: where its asking price sits against the median and range, with the caveats below.

Then the cost line: "Apify cost: about USD X for N records in M runs, billed to your Apify account," from the price table, never from usage figures in a run response. Under Land Registry figures, add "Contains HM Land Registry data © Crown copyright and database right."

Rules:
- This is a summary of recorded sales, not a valuation or an appraisal. Say so once, and never present a single number as what a home "is worth". Condition, size, plot and features differ between homes and the rows do not show them.
- Registered sales lag: England and Wales by weeks to months, and the New York City file is updated monthly. Say that the latest weeks are incomplete.
- Asking prices and sold prices are different things: never put them in one median.
- With fewer than 5 comparable sales, give the sales without a median and say the sample is too small.
- Never invent a sale. If a run found nothing, say so and offer a wider area or period.

## When things go wrong

- The property-research server is not connected or returns an authorization error: the user signs in to Apify for this skill group with `hermes mcp login property-research` in a terminal, then retries. If they switched the group off, `hermes mcp enable property-research` turns it back on; do not turn it on for them.
- Land Registry returns Nottingham (`NG8`) sales: the postcode was not sent. Do not use those rows; rerun with the postcode after the user agrees.
- NYC sales outside Manhattan come back empty: `borough` was left at its default. Rerun with the right borough or `all`.
- A Land Registry run times out: the yearly file is large. Report the rows saved and rerun with a narrower postcode or a longer timeout.
- Domain sold rows have no price: the agent withheld it. Show `priceDisplay` and the sold date, and keep those rows out of the median.

## Approval and unattended runs

- Every call to the property-research server is a paid or account-level call. The package marks the server `untrusted`, so Hermes asks the user to approve each call. That prompt is separate from the yes this skill asks for: get the yes first, then make the call.
- **A call that needs approval cannot run unattended.** In a cron job, `hermes chat -q`, a gateway with no approver, or any other run where nobody can answer, Hermes refuses it. Do not retry it, look for another way to make it, or schedule it. Say that the run needs the user's approval in a live chat, and stop.
- If nobody is there to say yes, do not start a paid run, even when Hermes would let it through (a tool the user answered Always for, or approvals switched off).
