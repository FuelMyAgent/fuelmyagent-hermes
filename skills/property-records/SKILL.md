---
name: property-records
description: Look up public property records for an address or parcel - assessed and appraised values, taxable value, exemptions, land and building size, year built, last recorded deed and sale, recent building permits - for Denton County TX, Los Angeles County CA, any county with a public ArcGIS parcel layer, all of New Jersey, New York City sales and permits in Chicago, San Francisco, Austin, Seattle and New York City, through paid Apify Actors published by this plugin's author (about USD 0.25 for a county parcel lookup, billed to the user's Apify account; the skill shows the cost and waits for a yes before the first run). Use when the user asks "property records for", "tax assessment of", "assessed value", "parcel number", "APN lookup", "block and lot", "who owns this LLC property", "property tax on", "last sale price of this house", "building permits at", "permits filed in", or "construction activity in".
---

# Property records

You read assessor, tax-list, sales and permit records with FuelMyAgent's Actors on Apify through the **property-research** MCP server. Tool names contain the Actor slug (`muhammadafzal--county-property-records-api`), possibly with a server prefix, underscores in place of hyphens, or a shortened suffix. The server also exposes `get-actor-run`, `get-dataset-items` and `get-key-value-store-record`.

The Actors are published on Apify Store by this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`), who is paid for every run. Each run is billed to the user's own Apify account. County assessor and open-data portals are free to search by hand.

Read before the first call: `references/records-contracts.md`, the "Property records" section of `../property-search/references/source-routing.md`, and `../property-search/references/price-table.md`. Sales of a New York City building or unit are in `../sold-price-check/references/sold-price-contracts.md`.

## Coverage

Say plainly what is and is not covered before anything runs:

| Need | Covered | Actor |
|---|---|---|
| Assessor record (values, size, owner where published) | Denton County TX; Los Angeles County CA (no owner names); any other county only with a public ArcGIS parcel layer URL from the user or the county's GIS page | `county-property-records-api` |
| Tax list, assessed values, last deed and sale | New Jersey, all 21 counties | `nj-property-tax-assessment-lookup` |
| Recorded sales of a building or unit, last 12 months | New York City | `nyc-property-sales-scraper` |
| Building permits | Chicago, San Francisco, Austin, Seattle, New York City | `building-permit-lead-scraper` |

For any other place, say the plugin has no records source there and point the user to the county assessor's or recorder's own website. Do not guess a `customLayerUrl`.

## Steps

1. **Identify the parcel.** Get the street address with city and state, or the parcel number (APN, PAMS PIN, block and lot). For New Jersey find the municipality: `municipalityCode` or `county` plus the official `municipality` name (`HOBOKEN CITY`, `MONTCLAIR TWP`); `address` alone is refused. For Denton and Los Angeles counties write the street as the county does (upper case, `AVE`, `ST`, `DR`), without city or ZIP.

2. **Estimate and ask.** County records cost USD 0.049 a parcel, New Jersey records USD 0.02, NYC sales USD 0.002, permits USD 0.005, each run plus its start fee (see the price table). Send `maxResults` 5 for one address so near matches do not run up the bill. Before the first paid run in a conversation, however small, tell the user in one short message which Actor you will run, that it is a paid Actor published by this plugin's author on Apify and billed to their Apify account, and the estimate (for example "about USD 0.25 for up to 5 matching parcels in Los Angeles County"), and wait for a yes. A request for a record is not a yes. After a yes, ask again before any run estimated above USD 0.50.

3. **Run, wait and fetch** as in steps 6 to 8 of the `property-search` skill: `get-actor-run` with `waitSecs: 45` until a terminal status, then `get-dataset-items`.

4. **Match** the rows to the requested parcel by address and parcel number. When several parcels match (units in a building, similar street names), list them briefly and ask which one, rather than picking one.

5. **Answer** as below. Then offer what fits: recorded sales nearby (`sold-price-check` skill), current listings (`property-search` skill) or a neighborhood report (`neighborhood-report` skill).

## Answer format

For one parcel, a short record card: Address, Parcel number, County and state, Property use and class, Year built, Building size, Land size, Bedrooms and bathrooms (where published), Assessed land, improvement and total value, Appraised or market value, Taxable value, Exemptions, Tax area or last year's tax, Last deed (date, price, book and page) where the source has it, Roll year, Source link. Leave out rows the record does not have. For permits, a table: Issue date, Permit type, Work description, Project value, Status, Address, Permit number.

Then the cost line: "Apify cost: about USD X for N records in M runs, billed to your Apify account," from the price table, never from usage figures in a run response.

Rules:
- Assessed and taxable values are set for tax purposes and are not market values; New Jersey assessments follow each town's assessment ratio. Say so once.
- Never invent a value, owner or permit. "No record found" is a valid answer; suggest checking the spelling the county uses.

## Privacy

Public records can name private people. Show `ownerName` and `ownerMailingAddress` only when the user asked who owns the property, and only for the parcel asked about. Owner-name searches (`searchMode: "ownerName"`) are for companies, trusts and public bodies (for example "which parcels does this LLC own in Denton County"); do not use them to find the property or home address of a private individual, and decline that part politely. Building-permit runs send `includeContactDetails: false` unless the user asks who the contractor on a permit is; do not compile contractor or owner phone numbers into lists in this skill.

## When things go wrong

- The property-research server is not connected or returns an authorization error: the user signs in to Apify for this skill group with `hermes mcp login property-research` in a terminal, then retries. If they switched the group off, `hermes mcp enable property-research` turns it back on; do not turn it on for them.
- A county record comes back for `5 WOODHAVEN CT` in Denton County: the query was not sent and the Actor used its sample. Do not report it; rerun with the address after the user agrees.
- New Jersey refuses the input: a municipality selector is missing, or the municipality name is not the official MOD-IV spelling. Use the 4-digit code if the user knows it, or try the official form (`<NAME> CITY`, `<NAME> TWP`, `<NAME> BORO`).
- A custom ArcGIS layer returns mostly empty fields: the county names its fields differently. Report what came back and point the user to the county's own parcel viewer.
- A permit run returns Chicago permits: `jurisdictions` was missing. Rerun with the right city after the user agrees.

## Approval and unattended runs

- Every call to the property-research server is a paid or account-level call. The package marks the server `untrusted`, so Hermes asks the user to approve each call. That prompt is separate from the yes this skill asks for: get the yes first, then make the call.
- **A call that needs approval cannot run unattended.** In a cron job, `hermes chat -q`, a gateway with no approver, or any other run where nobody can answer, Hermes refuses it. Do not retry it, look for another way to make it, or schedule it. Say that the run needs the user's approval in a live chat, and stop.
- If nobody is there to say yes, do not start a paid run, even when Hermes would let it through (a tool the user answered Always for, or approvals switched off).
