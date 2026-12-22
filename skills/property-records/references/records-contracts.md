# Property record Actor contracts

Assessor, tax and permit records, read on 2026-12-17 from the Actors' live schemas; none was run through the plugin before release. Prices are in `../property-search/references/price-table.md`; sales of a New York City building or unit are in `../sold-price-check/references/sold-price-contracts.md`. Paths in this file are relative to the `property-records` skill folder. Tool names are `muhammadafzal--<slug>`, possibly with a server prefix, underscores or a shortened suffix.

---

## County assessor records: `county-property-records-api`

Parcel and assessor records from public county ArcGIS parcel layers: owner (where the county publishes it), mailing address, legal description, land and building size, assessed, appraised and taxable values, exemptions and tax area. **Two counties are built in**: Denton County, Texas (with owner names) and Los Angeles County, California (no owner names). Any other county works only through a public ArcGIS parcel layer URL, with fields matched automatically, so expect more empty columns there. No sale prices.

Input:
```json
{"source": "losAngelesCountyCa", "searchMode": "address", "query": "1600 N VERMONT AVE", "maxResults": 5}
```
- `source`: `dentonCountyTx` (**default**), `losAngelesCountyCa` or `customArcgis`.
- `searchMode`: `address` (default), `parcelNumber` or `ownerName` (only where the county publishes owners; not Los Angeles).
- `query`: the address, parcel number (APN) or owner name, 2 to 160 characters. **Default is a sample Denton address**: always send it. Send the house number and street only, without city or ZIP, in the style of the Actor's example `5 WOODHAVEN CT`; if nothing matches, try the street type spelled out or abbreviated the other way.
- `customLayerUrl`: with `customArcgis` only: a public layer URL ending in `/FeatureServer/<n>` or `/MapServer/<n>`, for example from the county GIS portal. Do not guess one: take it from the user or from the county's own GIS page.
- `maxResults`: 1 to 500 (default 25). An address search can match several parcels (units, partial matches); send 5 for one property. Unknown fields are rejected.

Dataset row: `recordId`, `county`, `state`, `parcelNumber`, `alternateParcelNumber`, `propertyAddress`, `latitude`, `longitude`, `ownerName`, `ownerMailingAddress`, `legalDescription`, `propertyUse`, `yearBuilt`, `squareFeet`, `landAreaSqFt`, `landAreaAcres`, `bedrooms`, `bathrooms`, `units`, `assessedLandValue`, `assessedImprovementValue`, `assessedTotalValue`, `appraisedValue`, `taxableValue`, `taxAmount` (usually null), `taxArea`, `exemption` (for example `HS` homestead), `rollYear`, `sourceName`, `sourceUrl`, `retrievedAt`.

`ownerName` and `ownerMailingAddress` can belong to a private person (see the skill's privacy rules).

---

## New Jersey tax list (MOD-IV): `nj-property-tax-assessment-lookup`

The State of New Jersey MOD-IV tax list for all 21 counties: assessed land and improvement values, net assessed value, last year's tax, building and land description, and the last recorded deed with its date and price. No owner names.

Input, by address inside a municipality:
```json
{"municipalityCode": "0714", "address": "N 8TH ST", "maxResults": 10}
```
Exact parcel: `{"pamsPin": "0714_702_11", "maxResults": 1}`. By names: `{"county": "ESSEX", "municipality": "NEWARK CITY", "block": "702", "lot": "11", "maxResults": 5}`.
- `pamsPin`: statewide parcel ID `<municipality code>_<block>_<lot>[_<qualifier>]`; when set, every other filter is ignored.
- `municipalityCode`: 4 digits (county 2 + municipality 2), for example `0714` Newark City. Or `county` (`ESSEX`) plus `municipality` in the official MOD-IV spelling (`NEWARK CITY`, `MONTCLAIR TWP`, `HOBOKEN CITY`). One of the two is needed: there is no default place, and `address` alone is refused.
- `address`: text contained in the official property location (`N 8TH ST`, `12 MAIN`); street-address search, not owner or mailing address.
- `block`, `lot` (lot needs block), `qualifier` (condos, for example `C0001`).
- `propertyClass`: MOD-IV class code (`1` vacant land, `2` residential, `4A` commercial, `4B` industrial, `4C` apartment, `15F` other exempt).
- `maxResults`: 1 to 1,000 (default 100). `includeGeometry` (default false): add the parcel polygon. Unknown fields are rejected.

Dataset row: `objectId`, `pamsPin`, `parcelGuid`, `municipalityCode`, `county`, `municipality`, `block`, `lot`, `qualifier`, `additionalLots[]`, `propertyLocation`, `propertyClass`, `propertyUse`, `buildingDescription` (compact assessor code such as `2SF2UG`; show it as given and do not decode it unless the user's town publishes the key), `landDescription` ("50 X 100"), `calculatedAcres`, `facilityName`, `buildingClass`, `yearBuilt`, `dwellings`, `commercialDwellings`, `landValue`, `improvementValue`, `netAssessedValue`, `priorYearTax` (USD), `deedBook`, `deedPage`, `deedDate`, `salePrice` (last recorded deed, possibly decades old), `saleCode`, `parcelLastUpdated`, `parcelPublicationDate`, `geometry`, `sourceUrl`, `retrievedAt`. Assessed values in New Jersey follow each town's assessment ratio and are not market values.

---

## Building permits: `building-permit-lead-scraper`

Recent building permits from the open-data portals of Chicago, San Francisco, Austin, Seattle and New York City, or any public Socrata permit dataset URL: permit type and status, work description, project value, address and dates, with contractor and owner contacts when switched on.

Input, development activity in a ZIP code:
```json
{"jurisdictions": ["austin-tx"], "postalCodes": ["78704"], "lookbackDays": 90, "minProjectValue": 50000, "maxResults": 20, "includeContactDetails": false}
```
- `jurisdictions`: up to 5 of `chicago-il`, `san-francisco-ca`, `austin-tx`, `seattle-wa`, `new-york-city-ny`. Without it (and no `customDatasetUrls`) the Actor reads Chicago.
- `customDatasetUrls`: up to 10 public Socrata dataset URLs (`https://data.<city>.gov/resource/<id>.json`); only when the user gives one.
- `postalCodes`: exact ZIP codes (up to 100); works in all five cities. `keywords`: any-term match on description, type, address or company (`"new construction"`, `"demolition"`, `"ADU"`). `permitTypes`, `statuses`: phrase match; the words differ by city.
- `lookbackDays`: 1 to 3,650 (default 30), or `startDate` and `endDate` (YYYY-MM-DD).
- `minProjectValue`: USD; 0 (default) keeps permits with no value.
- `maxResults`: 1 to 5,000 (default 100).
- `includeContactDetails`: **default true**. Send `false` for research about a place; send `true` only when the user asks who the contractor on a permit is.
- `includeRawData` (default false) and `maxRequestRetries`: leave at their defaults. Unknown fields are rejected.

Dataset row: `leadId`, `permitNumber`, `jurisdiction`, `permitType`, `permitStatus`, `issueDate`, `applicationDate`, `expirationDate`, `workDescription`, `projectValue` (USD), `fees`, `address`, `city`, `state`, `postalCode`, `latitude`, `longitude`, `propertyUse`, `housingUnits`, `contactName`, `contactCompany`, `contactRole`, `contactPhone`, `ownerName` (contact fields only with `includeContactDetails: true`), `sourceDatasetId`, `sourceDatasetName`, `sourceUrl`, `scrapedAt`, `rawData`.
