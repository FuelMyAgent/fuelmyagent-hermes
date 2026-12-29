# Professional and business license Actor contracts

Professional boards, regulated businesses and city business licenses, read on 2026-12-17 from the Actors' live schemas and compared with them again on 2026-12-24. Each had one small test run through these contracts on 2026-12-17, and Virginia had more on 2026-12-24; notes that say "seen in a test run" come from those runs. Paths in this file are relative to the `professional-license-check` skill folder. Prices are in `../vendor-due-diligence/references/price-table.md`; Texas TDLR programs (electricians, cosmetologists, tow trucks, auctioneers and others) are in `../contractor-license-check/references/contractor-contracts.md`. Tool names are `muhammadafzal--<slug>`, possibly with a server prefix, underscores or a shortened suffix. Never add fields an input does not list.

---

## California boards and bureaus: `california-dca-professional-license-scraper`

The California Department of Consumer Affairs monthly public licensee file of **one board or bureau per run**, filtered by the Actor. 32 agencies; contractors (CSLB) are not among them. The file is a monthly snapshot, so a status can be up to a month old. No discipline data.

Input:
```json
{"agency": "registeredNursing", "licenseNumber": "123456", "includeInactive": true, "maxResults": 5}
```
By name: `{"agency": "accountancy", "firstName": "Maria", "lastName": "Lopez", "city": "Fresno", "includeInactive": true, "maxResults": 5}`. A firm: `{"agency": "structuralPest", "businessName": "Golden State Termite", "includeInactive": true, "maxResults": 5}`.
- `agency`: **default `professionalFiduciaries`**, so always send the right key: `professionalFiduciaries`, `accountancy`, `acupuncture`, `architects`, `automotiveRepair`, `barberingCosmetology`, `behavioralSciences`, `cemetery`, `chiropractic`, `dentalHygiene`, `dental`, `electronicApplianceRepair`, `funeral`, `hearingAidDispensers`, `landscapeArchitects`, `medicalBoard`, `naturopathicMedicine`, `occupationalTherapy`, `optometry`, `osteopathic`, `pharmacy`, `physicalTherapy`, `physicianAssistant`, `podiatricMedicine`, `professionalEngineers`, `psychology`, `registeredNursing`, `respiratoryCare`, `securityInvestigativeServices`, `structuralPest`, `veterinaryMedicine`, `vocationalNursing`.
- `licenseNumber`: exact, within the agency. `firstName`, `lastName` (also matches organization names), `businessName`, `city`, `county`, `licenseStatus` (text such as `Active`, `Expired`): partial, case-insensitive.
- `includeInactive`: default **false** (only active and current records); send `true`.
- `maxResults`: default 100, maximum 1,000; the whole file is scanned either way.

Dataset row: `agencyName`, `licenseType`, `specialtyCode`, `licenseNumber`, `entityType`, `organizationOrLastName`, `firstName`, `middleName`, `suffix`, `addressLine1`, `addressLine2`, `city`, `county`, `state`, `zip`, `country`, `originalIssueDate`, `expirationDate` (MM-DD-YYYY), `school`, `yearGraduated`, `degree`, `licenseStatus`, `sourceAgency`, `sourceFile`, `sourceUrl`, `scrapedAt`. Do not show `school`, `yearGraduated`, `degree` or the street address of an individual unless the user asks to confirm a match with them.

---

## Illinois professions: `illinois-license-scraper`

Illinois Department of Financial and Professional Regulation licenses (nursing, medicine, real estate and other IDFPR professions) by name, number, profession and city. Up to 100 records a run. Its start fee (USD 0.026) is about nine times its record price. Roofing contractors with discipline records are better served by `illinois-roofing-contractor-directory-leads-scraper` (see the contractor contracts).

Input:
```json
{"licenseNumber": "004001061", "maxResults": 3}
```
By name: `{"lastName": "Garcia", "firstName": "Elena", "profession": "REGISTERED PROFESSIONAL NURSE", "city": "Chicago", "maxResults": 5}`.
- `licenseNumber`: matches exactly **or as part of the number**; keep only the row whose number equals the one asked for.
- `lastName`: last names equal to or starting with the text, and business names containing it (business records first). `firstName` narrows.
- `profession`: text that must appear in the State's own wording, in order (`REGISTERED PROFESSIONAL NURSE`, `PHYSICIAN AND SURGEON`, `REAL ESTATE`); "Registered Nurse" does not match.
- `city`. `maxResults`: default 10, maximum 100. `maxRequestRetries`: default 2.

Dataset row: `name` ("SMITH, AARON"), `licenseNumber`, `licenseType`, `status`, `issueDate`, `expirationDate`, `city`, `sourceUrl` (the IDFPR lookup page), `scrapedAt`.

---

## Virginia, every DPOR profession: `virginia-dpor-professional-license-scraper`

Virginia Department of Professional and Occupational Regulation live license lookup: contractors, real estate, appraisers, architects, engineers, surveyors, cosmetologists, barbers and the other DPOR boards. Returns current, expired **and** revoked licenses. **`status` is DPOR's own word and is null on most licenses**: in test runs contractor licenses showed `REVOKED` or `TERMINATED`, appraiser licenses `Active` or `Inactive`, and all others nothing. `REVOKED` or `TERMINATED` means the license is not valid, whatever `expirationDate` says; a revoked license can still show a future date. When `status` is null, use `expirationDate` (past = expired). Disciplinary cases are not included: `hasComplaintsTab` only says that the record has a Complaints tab.

Input:
```json
{"licenseNumbers": ["0401002296"], "includeDetails": true, "maxResults": 1}
```
By name: `{"searchQueries": ["Blue Ridge Builders"], "includeDetails": true, "maxResults": 10}`.
- **Send at most 10 `licenseNumbers` per run, one Virginia run after another, with a few minutes between them.** DPOR often refuses further requests after about 10 records (between 7 and 16 in test runs) and can refuse a run from the start.
- **Read the status message of every run.** "DPOR refused further requests": the rows are complete, but the numbers without a row were not checked. A message that starts "Blocked": nothing was checked, and the start fee was charged. Report those numbers as not checked, never as "not found", and offer another run after a few minutes. Only after "all matching records processed" does a number without a row mean that DPOR has no such license.
- `licenseNumbers`: exact. `searchQueries`: DPOR's free-text search over names, addresses and license types; up to about 200 matches per term, across every board, so check the name, `board` and `licenseType` in each row. The first match can be a different business whose name or DBA contains the words (seen in a test run).
- `includeDetails`: default true; keep it, because `false` drops `expirationDate`, `rank` and `dbaNames` without saving anything (`status` stays).
- `maxResults`: default 25. `requestDelayMs`: default 750.

Dataset row: `licenseNumber`, `name`, `address` (as DPOR shows it, often city, state and ZIP), `licenseType`, `board` (null for a number search and for a name search with one match), `dbaNames[]`, `rank` (as DPOR shows it), `status`, `expirationDate`, `hasComplaintsTab`, `sourceUrl` (DPOR's search page: the user enters the number there, because DPOR has no link to one record), `sourceSearchUrl`, `scrapedAt`, `warnings[]`.

---

## CPAs, all states: `nasba-cpa-directory-scraper`

NASBA CPAverify, the national CPA directory with data from participating state boards of accountancy: status, dates, license type and the board's disciplinary note. **Individuals only**; there is no firm search. Some boards do not take part or publish only part of their data.

Input:
```json
{"lastName": "Smith", "firstName": "Aaron", "jurisdiction": "NY", "licenseNumber": "122833", "includeDetails": true, "maxResults": 5, "maxPages": 1}
```
- `lastName`: **default "Smith"**, and the source needs a surname even for a license-number check; always send the real surname. `firstName`, `middleName`, `maidenName` narrow.
- `licenseNumber`: narrows a name search to a known CPA license; it cannot be used alone.
- `jurisdiction`: one of `AK`, `AL`, `AR`, `AZ`, `CA`, `CNMI`, `CO`, `CT`, `DC`, `DE`, `FL`, `GA`, `GU`, `IA`, `ID`, `IL`, `IN`, `KS`, `KY`, `LA`, `MA`, `MD`, `ME`, `MI`, `MN`, `MO`, `MS`, `MT`, `NC`, `ND`, `NE`, `NH`, `NJ`, `NV`, `NY`, `OH`, `OK`, `OR`, `PA`, `PR`, `RI`, `SC`, `SD`, `TN`, `TX`, `UT`, `VA`, `VI`, `VT`, `WA`, `WI`, `WV`, `WY`, or `""` (default) for a national search.
- `includeDetails`: default true (dates, license type, addresses, disciplinary note); keep it. `maxResults`: default 10, maximum 250. `maxPages`: default 1 (25 rows a page). `maxRequestRetries`: default 2.

Dataset row: `licenseeName`, `maidenName`, `jurisdiction`, `licenseNumber`, `licenseStatus` (the board's word, for example "Registered"), `disciplinaryAction` (for example "None reported to this site by the board."), `cpeId`, `registrationNumber`, `licenseType`, `basisForLicense`, `issueDate`, `expirationDate`, `yearsLicensed`, `canPracticePublicAccounting`, `recordLastUpdated`, `homeAddress`, `businessAddress`, `mailingAddress`, `otherInformation`, `detailFetched`, `detailError`, `detailUrl`, `sourceUrl`, `scrapedAt`. Never show `homeAddress`.

---

## Brokers and broker-dealer firms: `finra-brokercheck-scraper`

FINRA BrokerCheck: registration status, current firm and a disclosure flag for individual brokers and broker-dealer firms, by name or CRD number. Investment advisers registered only with the SEC or a state (IAPD) are not covered. Disclosure details and registration dates are not included: link to the BrokerCheck page for them.

Input:
```json
{"searchTerms": ["3081088"], "recordType": "individual", "maxResultsPerSearch": 1, "includeProfilePage": false}
```
A firm: `{"searchTerms": ["Summit Brokerage Services"], "recordType": "firm", "maxResultsPerSearch": 5}`.
- `searchTerms`: required; names or CRD numbers, 2 to 120 characters each, first 20 used. Never enter a Social Security number or date of birth.
- `recordType`: `individual` (**default**; a firm name finds nothing), `firm`, `both`.
- `maxResultsPerSearch`: default 10 **per term**, maximum 50. `includeProfilePage` (default false): adds the summary page's title and a text preview. `requestDelayMs`: default 1200.

Dataset row: `recordType`, `crdNumber`, `name`, `status` (registration status text, for example "Previously Registered"), `firmName`, `disclosureCount` (**only for CRD-number lookups**; null for name searches), `hasDisclosures`, `profileUrl`, `sourceQuery`, `profileTitle`, `profileTextPreview`, `scrapedAt`.

---

## Child care providers: `daycare-license-lookup-scraper`

State child-care licensing data of **New York, Texas, Washington, Pennsylvania, Delaware and Colorado** only. Search by provider name (contains) and place; **there is no license-number search**. Fields vary by state: license numbers only for TX, PA and CO, expiry only for NY, PA and some WA, inspection and deficiency counts only for Texas, and Pennsylvania and Colorado list open programs only (no status). Washington lists centers and school-age programs, not family homes.

Input:
```json
{"states": ["TX"], "providerName": "Little Stars", "city": "Houston", "facilityType": "any", "status": "all", "maxItems": 10}
```
- `states`: `NY`, `TX`, `WA`, `PA`, `DE`, `CO`; empty means all six (NY first). Always send the one state.
- `providerName`: contains, case-insensitive. `city` (exact; New York City programs are under the borough name), `zipCodes` (up to 25), `county` (without "County").
- `facilityType`: `any` (default), `center`, `family_home`, `school_age`, `other`. `status`: `all` (default; keep it) or `active`.
- `maxItems`: default 50, maximum 50,000; `maxItemsPerState`: no default.

Dataset row: `state`, `stateName`, `providerName`, `operatorName`, `licenseNumber`, `facilityType`, `facilityCategory`, `licenseStatus`, `licenseType`, `isActive`, `capacity`, `ageRange`, `capacityDescription`, `address`, `addressOmitted`, `city`, `postalCode`, `county`, `phone`, `email`, `website`, `latitude`, `longitude`, `firstLicensedDate`, `licenseIssueDate`, `licenseExpirationDate`, `hoursOfOperation`, `acceptsSubsidy`, `qualityRating`, `enforcementAction`, `totalInspections`, `deficienciesHigh`, `deficienciesMediumHigh`, `deficienciesMedium`, `deficienciesMediumLow`, `deficienciesLow`, `sourceAgency`, `sourcePortal`, `sourceDataset`, `sourceDatasetId`, `sourceRecordId`, `sourceRecordUrl`, `detailUrl`, `sourceUpdatedAt`, `scrapedAt`. A family home is often a person's home: give the city, not the street address, unless the user is confirming the provider they already use.

---

## California cannabis licenses: `california-cannabis-license-scraper`

California Department of Cannabis Control license directory: status and status date, license type, designation (adult-use, medicinal), term, dates, legal and DBA names, owners and premises. State licenses only, not city or county permits.

Input:
```json
{"searchQuery": "C10-0000007-LIC", "licenseStatus": "All statuses", "maxResults": 3}
```
By business: `{"searchQuery": "Blue Mountain", "licenseStatus": "All statuses", "maxResults": 5}`.
- `searchQuery`: free text matched by the portal against license number, business name, owner, address, city, ZIP and more, so a number search can return neighbours; keep the exact match.
- `licenseStatus`: **default `Active`**; send `"All statuses"`. Other values: `Limited Operations`, `Canceled`, `Expired`, `Revoked`, `Suspended`, `Surrendered`.
- `licenseType` (exact DCC type text, for example `Commercial - Retailer`), `licenseDesignation` (`Adult-Use`, `Medicinal`, `Adult-Use and Medicinal`, `Other`), `licenseTerm` (`Annual`, `Provisional`, `Interim`), `premiseCounty`: filters.
- `maxResults`: default 100, maximum 25,000.

Dataset row: `licenseRecordId`, `licenseNumber`, `licenseStatus`, `licenseStatusDate`, `licenseTerm`, `licenseType`, `licenseDesignation`, `issueDate`, `expirationDate`, `licensingAuthorityId`, `licensingAuthority`, `businessLegalName`, `businessDbaName`, `businessOwnerName`, `businessStructure`, `activity`, `premiseStreetAddress`, `premiseCity`, `premiseState`, `premiseCounty`, `premiseZipCode`, `businessEmail`, `businessPhone`, `parcelNumber`, `premiseLatitude`, `premiseLongitude`, `dataRefreshedDate`, `localJurisdictionType`, `localJurisdictionName`, `sourceUrl` (the portal, not the record), `scrapedAt`.

---

## Trucking companies and freight brokers: `fmcsa-carrier-safety-scraper`

FMCSA SAFER company snapshots by USDOT number, MC/MX/FF docket number or carrier name: USDOT status, operating authority status, out-of-service date, safety rating, fleet size, cargo, inspections and crashes (US and Canada). Insurance filings and authority grant dates are not included. SAFER data lags FMCSA's live systems (`dataAsOfDate`).

Input:
```json
{"usdotNumbers": ["704723"], "maxResults": 1}
```
By docket: `{"docketNumbers": ["MC-120675"], "maxResults": 1}`. By name: `{"carrierNames": ["Blue Line Trucking"], "maxResults": 5}`.
- `usdotNumbers` (1 to 8 digits), `docketNumbers` (`MC`, `MX` or `FF` prefix, space or hyphen accepted), `carrierNames` (legal or DBA name **contains** the text; broad names match many carriers). Up to 1,000 lookups per run in total.
- `maxResults`: default 100; lookups that find no carrier are not counted. `maxConcurrency`: default 3 (SAFER allows 30 requests a minute).

Dataset row: `usdotNumber`, `legalName`, `dbaName`, `entityType`, `usdotStatus`, `operatingAuthorityStatus`, `outOfServiceDate`, `docketNumbers[]`, `stateCarrierId`, `physicalAddress`, `mailingAddress`, `phone`, `powerUnits`, `nonCmvUnits`, `drivers`, `mcs150FormDate`, `mcs150Mileage`, `mcs150MileageYear`, `operationClassification[]`, `carrierOperation[]`, `cargoCarried[]`, `usInspections` and `canadianInspections` {asOfDate, totalInspections, inspections, outOfService, outOfServicePercent, each with vehicle, driver, hazmat, iep}, `usCrashes` and `canadianCrashes` {asOfDate, fatal, injury, tow, total}, `safetyRating`, `ratingDate`, `reviewDate`, `reviewType`, `dataAsOfDate`, `sourceUrl`, `scrapedAt`. The output schema gives field names without descriptions; the meanings above come from the README.

---

## City business licenses on HdL portals: `hdl-municipal-business-license-lookup`

Public business-license searches of cities that use an HdL Companies portal (`https://<city>.hdlgov.com`, for example `https://pomona.hdlgov.com`), up to 10 cities per run. The Actor's documentation names no list of cities. **There is no status field**: the record gives start and expiry dates, and the schema says the expiry date alone is not a current-status determination. The account number is a city license or tax account, not a state license.

Input:
```json
{"portalUrls": ["https://pomona.hdlgov.com"], "searchType": "businessName", "query": "Starbucks", "maxResults": 5}
```
- `portalUrls`: required; official HdL portal base URLs. Use a URL the user gives or one you have seen on the city's own website. Building `https://<city>.hdlgov.com` from a city name is a guess: say so, and if the run finds no portal or no records, report that the city may not use HdL.
- `searchType`: `businessName` (default), `businessAddress`, `businessType` (must match a category the city lists exactly). `query`: required; name or type up to 50 characters, address up to 255.
- `maxResults`: default 5, maximum 1,000. No account-number search.

Dataset row: `licenseAccountNumber`, `businessName`, `startDate`, `expirationDate`, `address`, `portalHost`, `sourceUrl` (the portal's search page), `scrapedAt`.
