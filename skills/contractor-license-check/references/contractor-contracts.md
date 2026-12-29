# Contractor license Actor contracts

State contractor-board Actors, read on 2026-12-17 from the Actors' live schemas and compared with them again on 2026-12-24. All of them except Arizona and California CSLB had one small test run through these contracts on 2026-12-17, and Nevada, Oregon and Tennessee had more on 2026-12-24; notes that say "seen in a test run" come from those runs. Paths in this file are relative to the `contractor-license-check` skill folder. Prices are in `../vendor-due-diligence/references/price-table.md`; Virginia (all DPOR professions, contractors included) is in `../professional-license-check/references/professional-contracts.md`. Tool names are `muhammadafzal--<slug>`, possibly with a server prefix, underscores or a shortened suffix.

Every input below rejects or ignores fields it does not list; never add fields. Dates are shown as each source gives them; several keep `MM/DD/YYYY`.

---

## Arizona: `az-roc-contractor-license-scraper`

Arizona Registrar of Contractors (roc.az.gov), live portal through a browser. One record per license. **USD 0.134 per record**, the most expensive source in the plugin: send `maxResults` 1 for a number and at most 3 for a name, and say the price before the run.

Input, one license with the detail page:
```json
{"licenseNumbers": ["333282"], "scrapeDetailPage": true, "maxResults": 1}
```
By business name: `{"companyNames": ["Desert Sun Roofing"], "scrapeDetailPage": true, "maxResults": 3}`.
- `licenseNumbers`: direct single-record lookup (leading zeros handled). `companyNames`: business names, partial match, each a separate search. `qualifyingPartyNames`: qualifying party, "First Last". `cities`: Arizona cities; can match thousands, so never use for a verification.
- `scrapeDetailPage` (default **false**): must be `true` for a verification; without it, issue and renewal dates, bond, complaints, classifications list and personnel are empty.
- `scrapeComplaints` (default false, needs the detail page): per-complaint records (date, type, status, summary); the portal shows only the prior two years.
- `licenseStatus` (`ALL` default, `ACTIVE`, `SUSPENDED`, `EXPIRED`, `REVOKED`, `CANCELLED`), `licenseType` (`ALL` default, `RESIDENTIAL`, `COMMERCIAL`, `DUAL`), `licenseClassification` (code such as `B-1`, `R-11`, `C-37`): `licenseType` is chosen in the portal's search form when offered; `licenseStatus` and `licenseClassification` are applied after the search. Leave all three at the defaults for a verification.
- `maxResults`: default **100**; 0 means no limit. `resultsPerPage` (`10`, `20`, `50`), `maxConcurrency` (1 to 20, default 3): leave as they are.

Dataset row: `license_number`, `business_name`, `dba_name`, `qualifying_party`, `license_status` (Active, Suspended, Expired, Revoked, Cancelled), `license_type` (inferred), `entity_type`, `primary_classification`, `classification_description`, `classifications[]` {code, description}, `city`, `state`, `zip`, `business_phone`, `issued_date`, `renewed_through_date`, `bond_company`, `bond_number`, `bond_type`, `bond_amount`, `bond_status`, `bond_effective_date`, `bond_expiration_date`, `complaint_count`, `open_cases`, `resolved_cases`, `disciplined_cases`, `complaints[]` {date, type, status, summary}, `personnel[]` {name, position}, `profile_url`, `scraped_at`, `source_url`.

---

## California: `cslb-california-scraper`

California Contractors State License Board (cslb.ca.gov), live license detail pages: status, dates, classifications, bonds, workers' compensation, personnel, disciplinary and administrative actions. About 10 to 15 seconds per license.

Input:
```json
{"licenseNumbers": ["1000001"], "maxResults": 1}
```
By name: `{"businessName": "Pacific Coast Builders", "maxResults": 3}`. By a person: `{"personnelLastName": "Nguyen", "personnelFirstName": "Anh", "maxResults": 3}`.
- `licenseNumbers`: direct lookup. `businessName`: full or partial; **CSLB also matches owners' and officers' names**, so a company search can return unrelated businesses owned by someone with that name; check the business name in each row. `personnelLastName` (+ `personnelFirstName`).
- `zipCodes`: **does not work** (CSLB now redirects the ZIP search; a ZIP-only run returns nothing). Do not use.
- `city` and `classification` (for example `B`, `C-10`, `C-36`, `C-39`): filters on top of a search, not searches.
- `status`: `any` (default), `active`, `expired`, `suspended`, `revoked`, `canceled`, `inactive`. Keep `any`.
- `maxResults`: default 100.

Dataset row: `license_number`, `business_name`, `license_status` (Active, Expired, Suspended, Revoked, Canceled, Inactive), `entity_type`, `issue_date`, `expiration_date`, `business_address`, `city`, `county`, `zip_code`, `business_phone`, `classifications[]` {code, description}, `bonds[]` {type, company, amount_usd, bond_number, effective_date, cancellation_date}, `workers_comp` {carrier, policy_number, effective_date, expiration_date, exempt} or null, `qualifiers[]` {name, association}, `personnel[]` {name, classification, license_number, status}, `disciplinary_actions[]` {date, type, summary}, `administrative_actions[]` {date, type, summary}, `detail_url`, `scraped_at`, `source_url`.

---

## Colorado (electrical and plumbing): `colorado-contractor-leads`

Colorado DORA open dataset of state-licensed **electrical (EC) and plumbing (PC) contractors only**; general contractors are licensed locally (municipal) in Colorado and are not here. Optionally matched to the Colorado Secretary of State business-entity record by name.

Input:
```json
{"licenseNumbers": ["102804"], "licenseStatus": "ALL", "verifyBusinessRecords": true, "maxResults": 1}
```
By company: `{"companyNames": ["Front Range Electric"], "licenseStatus": "ALL", "maxResults": 3}`.
- `licenseNumbers` (exact, up to 100), `companyNames` (partial legal or trade name, up to 50). No person-name search.
- `licenseStatus`: `ACTIVE` (**default**, hides lapsed licenses) or `ALL`. Send `"ALL"`.
- `trades`: `ELECTRICAL_CONTRACTOR`, `PLUMBING_CONTRACTOR` (default both). `cities` (exact), `zipCodes`, `issuedAfter`, `expiresBefore` (YYYY-MM-DD): list filters, not needed for a check.
- `verifyBusinessRecords` (default true): Secretary of State match. `businessStanding`: `ANY` (default), `MATCHED_ONLY`, `GOOD_STANDING`; keep `ANY`. `sortBy`: `NEWEST_LICENSE` (default), `EXPIRING_SOON`, `BUSINESS_NAME`.
- `maxResults`: default 25.

Dataset row: `licenseNumber`, `licenseTypeCode` (EC or PC), `trade`, `businessName`, `licenseHolderName`, `licenseStatus`, `licenseFirstIssuedDate`, `licenseLastRenewedDate`, `licenseExpirationDate`, `city`, `state`, `zipCode`, `licenseVerificationUrl` (record-specific DORA page), `businessVerified`, `businessMatchConfidence` (`EXACT`, `NORMALIZED`, `NONE`, `NOT_REQUESTED`), `businessEntityId`, `businessEntityName`, `businessEntityStatus`, `businessEntityType`, `businessFormationDate`, `businessJurisdiction`, `principalAddress`, `principalCity`, `principalState`, `principalZipCode`, `registeredAgentName`, `businessRecordUrl`, `sourceDatasetUpdatedAt`, `scrapedAt`, `sourceUrl`.

---

## Connecticut: `connecticut-contractor-directory-leads-scraper`

Connecticut Department of Consumer Protection eLicense open dataset: contractor credentials in 17 trades (home improvement, new home, electrical, plumbing, heating and cooling and others).

Input:
```json
{"contractorTypes": ["ALL"], "licenseNumber": "HIC.0123456", "licenseStatus": "ALL", "maxResults": 3}
```
By name: `{"contractorTypes": ["ALL"], "name": "Shoreline Remodeling", "licenseStatus": "ALL", "maxResults": 5}`.
- `licenseNumber`: exact number or full credential code (`123456` or `HIC.0123456`). `name`: partial match on licensee, legal business name and DBA.
- `contractorTypes`: **default `["HOME_IMPROVEMENT"]`**, which hides every other trade; send `["ALL"]`, or the trade: `HOME_IMPROVEMENT`, `NEW_HOME`, `MAJOR`, `ELECTRICAL`, `PLUMBING`, `HEATING_COOLING`, `FIRE_PROTECTION`, `SHEET_METAL`, `GLASS`, `ELEVATOR`, `MECHANICAL`, `SOLAR_THERMAL`, `WATER_WELL`, `DEMOLITION`, `ASBESTOS`, `LEAD_ABATEMENT`, `LEAD_CONSULTANT`, `ALL`.
- `licenseStatus`: `ACTIVE_ONLY` (**default**), `APPROVED`, `ACTIVE`, `INACTIVE`, `PENDING`, `ALL`. Send `"ALL"`.
- `city`, `state`, `zipCode`, `issuedFrom`, `expiresThrough`: list filters. `maxResults`: default 25.

Dataset row: `credentialId`, `licenseeName`, `entityType`, `businessName`, `dba`, `fullCredentialCode`, `credentialType` (prefix such as HIC), `credentialNumber`, `credentialSubcategory`, `contractorType`, `status`, `statusReason`, `isActive`, `issueDate`, `effectiveDate`, `expirationDate`, `address`, `city`, `state`, `zipCode`, `recordRefreshedOn`, `sourceDatasetId`, `sourceUrl` (dataset page, not the license page), `scrapedAt`.

---

## Florida: `florida-dbpr-contractor-directory`

Florida DBPR Construction Industry license extract (weekly file from myfloridalicense.com), filtered by the Actor. Construction board only. **Four defaults narrow every search**: `cities` ["Miami"], `licenseTypes` ["CGC"], `statuses` ["active"] and `onlyBusinessLeads` true. Override all four every time.

Input:
```json
{"licenseNumbers": ["CGC012345"], "cities": [], "licenseTypes": [], "statuses": [], "onlyBusinessLeads": false, "maxResults": 5}
```
By name: `{"searchTerms": ["Gulf Breeze Roofing"], "cities": [], "licenseTypes": [], "statuses": [], "onlyBusinessLeads": false, "maxResults": 5}`.
- `licenseNumbers`: exact (spaces and hyphens ignored). `searchTerms`: partial text in licensee name, business name, license number, city or address; any term matches.
- `cities`, `counties`: mailing-address filters; send `[]` unless the user gives a city to tell several matches apart.
- `licenseTypes`: occupation codes `CGC`, `CBC`, `CRC`, `CCC`, `CAC`, `CFC`, `CMC`, `CPC`, `CUC`, `CVC`, `CSC`, `SCC`, `RG`, `RB`, `RR`, `RC`, `RA`, `RF`, `RM`, `RP`, `RU`, `RV`, `RS`, `RX`. The Actor's schema lists the codes without explaining them; the row's `licenseType` gives DBPR's own name for the code. Send `[]`.
- `statuses`: `active`, `inactive`, `probation`, `suspended`, `expired`, `unknown`. Send `[]`.
- `onlyBusinessLeads` (default true) drops individual licenses without a business name; send `false`.
- `useBrowserFallback` (default true): leave it; it never solves CAPTCHAs. `maxResults`: default 100.
- An empty array clears a default. In a test run, `cities`, `licenseTypes` and `statuses` sent as `[]` returned a Certified Building Contractor (CBC) license outside Miami. If a run still returns Miami CGC rows only, report it as a failed check.

Dataset row: `licenseNumber`, `rawLicenseNumber`, `licenseTypeCode`, `licenseType`, `licenseClassCode`, `licenseClass`, `licenseeName` ("LAST, FIRST" for a qualifier), `businessName`, `isBusinessLead`, `status`, `isCurrent`, `primaryStatusCode`, `primaryStatus`, `secondaryStatusCode`, `secondaryStatus`, `originalLicensureDate`, `effectiveDate`, `expirationDate`, `renewalPeriod`, `addressLine1`, `addressLine2`, `addressLine3`, `city`, `state`, `postalCode`, `county`, `countyCode`, `fullAddress`, `sourceUrl` (the weekly file), `sourceLastModifiedAt`, `scrapedAt`.

---

## Illinois (roofing): `illinois-roofing-contractor-directory-leads-scraper`

Illinois IDFPR professional-licensing open dataset, roofing contractor business licenses only, merged to one record per license, with public discipline. Other Illinois professions are in `../professional-license-check/references/professional-contracts.md` (`illinois-license-scraper`).

Input:
```json
{"licenseNumber": "104000018", "includeInactiveStatuses": true, "maxResults": 1}
```
By name: `{"businessNameContains": "Prairie Roofing", "includeInactiveStatuses": true, "maxResults": 5}`.
- `licenseNumber`: exact (dots, spaces, hyphens ignored). `businessNameContains`: business name or DBA. No person search (individual qualifying-party rows are excluded).
- `includeInactiveStatuses`: default **false** (hides suspended, expired, revoked, not renewed); send `true`.
- `city`, `county`, `state`, `zip`: exact filters. `maxResults`: default 50. `pageSize` (default 500), `maxRetries` (default 2): leave.

Dataset row: `businessName`, `doingBusinessAs`, `licenseNumber` (can be null on old records; seen in a test run), `licenseStatus`, `licenseType` ("ROOFING CONTRACTOR"), `licenseDescription`, `city`, `state`, `zip`, `county`, `originalIssueDate`, `effectiveDate`, `expirationDate`, `lastModifiedDate`, `everDisciplined`, `disciplineRecords[]` {caseNumber, action, startDate, endDate, reason}, `sourceTransactionRowsMerged`, `sourceUrl`, `licenseLookupUrl` (generic IDFPR lookup page), `scrapedAt`.

---

## Louisiana: `louisiana-contractor-license-lookup`

Louisiana State Licensing Board for Contractors public registry, one search mode per run, up to 20 detail pages.

Input:
```json
{"searchMode": "licenseNumber", "searchQuery": "CL.45183", "maxResults": 1}
```
By company: `{"searchMode": "companyName", "searchQuery": "Bayou Builders", "maxResults": 5}`.
- `searchMode`: `licenseNumber` (default), `companyName`, `qualifyingParty`, `phoneNumber`, `location`.
- `searchQuery`: **default "45183"**, a real license that is billed when the field is missing; always send it. License as digits or with the board prefix (`CL.45183`); a person as "First Last" or "Last, First".
- `licenseType`: `""` (all, default), `commercial`, `homeImprovement`, `moldRemediation`, `residential`.
- Location mode only: `city`, `postalCode`, `stateCode`, `streetAddress`. `includeLikeSoundingNames` (default false): qualifying-party mode only.
- `maxResults`: default 1, maximum 20. Raise to 5 for a name search.

Dataset row: `licenseNumber`, `licenseType`, `licenseStatus`, `expirationDate` (MM/DD/YYYY), `licenseHolderName`, `otherBusinessNames[]`, `searchResultOwner`, `searchResultMarkedNotActive`, `address` {streetAddress, streetAddress2, city, state, postalCode}, `phoneNumber`, `emailAddress`, `searchMode`, `searchQuery`, `sourceUrl` (license detail page), `sourceSearchUrl`, `retrievedAt`. No issue date and no discipline.

---

## Massachusetts (construction supervisors): `massachusetts-construction-license-lookup`

Massachusetts Construction Supervisor Licenses (CSL) on the state's license verification site. **CSL only**: Home Improvement Contractor (HIC) registrations and other trades are not covered. CSL is a personal license, so every record is an individual.

Input:
```json
{"queries": ["CS-067262"], "searchMode": "licenseNumber", "includeDetails": true, "maxResults": 3}
```
By surname: `{"queries": ["Sullivan"], "searchMode": "lastName", "includeDetails": true, "maxResults": 10}`.
- `queries`: **default ["CS-067262"]**, billed when missing; always send. 1 to 10 CSL numbers or surnames.
- `searchMode`: `licenseNumber` (default) or `lastName` (surname only, no first name, no business name).
- `licenseType`: `any` (default), `unrestricted`, `oneTwoFamily`, `specialty`. `licenseStatus`: `any` (default) or one of the state's 28 status labels; keep `any`.
- `includeDetails` (default true): issue, expiry and renewal dates and city; keep true. `maxResults`: default 20, maximum 50.

Dataset row: `state`, `licenseNumber`, `licenseeName`, `licenseType`, `licenseStatus`, `profession`, `secondaryLicenseType`, `issueDate`, `lastRenewalDate`, `expirationDate`, `doingBusinessAs`, `city`, `stateCode`, `zipCode`, `detailAvailable`, `searchMode`, `matchedQuery`, `sourceName`, `sourceUrl` (search page), `checkedAt`.

---

## Michigan: `michigan-contractor-license-lookup`

Michigan LARA licensee lookup: residential builders, maintenance and alteration contractors, electrical, mechanical, plumbing, elevator and manufactured-home installers. **One license type per run, and the type must match the credential**.

Input:
```json
{"searchMode": "LICENSE_NUMBER", "licenseNumber": "2101209706", "licenseType": "Residential Builder Individual", "maxResults": 1}
```
By business: `{"searchMode": "BUSINESS_NAME", "businessName": "Great Lakes Homes", "licenseType": "Residential Builder Company", "maxResults": 5}`.
- `searchMode`: `LICENSE_NUMBER` (default), `BUSINESS_NAME`, `PERSON_NAME`. `licenseNumber` (**default "2101209706"**, a sample license that is billed when missing), `businessName` (partial), `lastName` (+ `firstName`).
- `licenseType` (default "Residential Builder Individual"): `Electrical Contractor`, `Electrical Fire Alarm Contractor`, `Electrical Registered Fire Alarm Cont`, `Electrical Registered Sign Contractor`, `Electrical Sign Contractor`, `Elevator Contractor`, `Manufactured Home Installer Servicer`, `Mechanical Contractor`, `Plumbing Contractor`, `Residential Builder Branch Office`, `Residential Builder Company`, `Residential Builder Individual`, `Residential Builder M and A Company`, `Residential Builder M and A Individual`, `Residential Builder Temp Mil Spouse Individual`, `Residential Builder Temp Mil Spouse M and A Individual`. For a builder company, try `Residential Builder Company` first (this plugin's suggestion, not the Actor's documentation); if the type is unknown and the first run finds nothing, ask the user before trying a second type (each try is a paid run).
- `maxResults`: default 10, which is also the maximum; name searches read only the first result page.

Dataset row: `recordId`, `licenseeName`, `businessName`, `licenseNumber`, `licenseType`, `licenseStatus` (LARA text, for example "Issued"), `isActive` (true, false or null), `issueDate`, `expirationDate`, `sourceUrl` (license detail page), `sourceSearchUrl`, `scrapedAt`.

---

## North Carolina: `nc-licensing-board-general-contractors-scraper`

North Carolina Licensing Board for General Contractors verify-license portal: license and qualifier accounts with status, limitation (Limited, Intermediate, Unlimited), classifications and qualifiers. General contractors only (electrical and plumbing boards are separate and not covered).

Input:
```json
{"licenseNumber": "L.03194", "maxResults": 1, "maxPages": 1}
```
By company: `{"companyName": "Barnhill Contracting Company", "maxResults": 5, "maxPages": 1}`. By qualifier number: `{"qualifierNumber": "Q.00286", "maxResults": 5}`.
- `licenseNumber` (digits such as 3194 or `L.03194`), `qualifierNumber` (`Q.00286`), `companyName` (or its legacy alias `licenseName`), `firstName` and `lastName` (qualifiers; `includeSoundex` default false), `phoneNumber`, `streetAddress` (or legacy `address`), `postalCode`, `city`.
- `classificationType` and `stateCode` only together with another field. `county` is accepted but **ignored**.
- `maxResults`: default 25. `maxPages`: default 5 (10-row pages of one table). `requestDelayMs`: default 1200; leave.

Dataset row: `accountType` (`License` or `Qualifier`), `accountNumber`, `accountName`, `licenseName`, `alternateName`, `licenseNumber`, `qualifierNumber`, `status`, `issuedDate`, `expirationDate` (MM/DD/YYYY), `renewalDate` (legacy copy of the expiry), `address1`, `address2`, `city`, `state`, `zip`, `county` (always null), `telephone`, `limitation`, `classifications[]`, `qualifiers[]`, `qualifierDetails[]` {qualifierName, qualifierNumber, status}, `qualifiedLicenses[]` {licenseName, licenseNumber, status}, `sourceUrl`, `sourceSearchUrl`, `scrapedAt`. A license search may also return linked qualifier accounts as separate billed rows.

---

## Nevada: `nevada-contractor-license-lookup`

Nevada State Contractors Board license search: status, dates, classifications, monetary limit, principals, qualified individuals and surety bonds.

Input:
```json
{"searchMode": "licenseNumber", "searchQuery": "0014202", "maxResults": 1}
```
By company: `{"searchMode": "companyName", "searchQuery": "Silver State Electric", "maxResults": 5}`.
- `searchMode`: `licenseNumber` (default), `companyName`, `principalName`. `searchQuery`: **default "0014202"**, billed when missing; always send.
- `nvBusinessId` (company mode only), `principalCompanyName` (principal mode only): refinements.
- `maxResults`: default **1**, maximum 25. A name search with 1 returns only the first match: send 5.
- On 2026-12-17 the board changed its search page, and a run finished `SUCCEEDED` with no rows and the status message "Failed: the NSCB response could not be parsed or the request failed". The Actor has been repaired since: searches by number, company and principal returned records on 2026-12-24. Still read the status message before reporting "not found": a "Failed" message is a failed check.

Dataset row: `licenseNumber`, `businessName`, `dbaName`, `nvBusinessId`, `licenseStatus`, `statusReason`, `statusDate`, `originDate`, `expirationDate`, `businessType`, `monetaryLimit` (text such as "$40,000.00"), `classifications[]`, `limitation`, `mailingAddress` and `physicalAddress` {street1, street2, city, state, postalCode, phone}, `principals[]` {name, relationship}, `qualifiedIndividuals[]` {name, qualifierType}, `bondDetails[]` {bondType, bondNumber, bondAgent, suretyCompany, amount, effectiveDate}, `searchMode`, `searchQuery`, `sourceUrl`, `sourceSearchUrl`, `retrievedAt`.

---

## Oregon: `oregon-ccb-contractor-directory-leads-scraper`

Oregon Construction Contractors Board **Active Licenses** open dataset: bond, liability insurance and workers' compensation details. Only active licenses are in the source: `licenseStatus` is always `ACTIVE`, and an expired, suspended or revoked license simply returns nothing. Report results as "on the CCB active list as of `sourceUpdatedAt`".

Input:
```json
{"licenseNumber": "1441", "maxResults": 5}
```
By name: `{"name": "Cascade Roof", "maxResults": 5}`.
- `licenseNumber` (exact), `name` (partial legal name). `licenseTypes` (18 codes such as `RGC` residential general, `RSC` residential specialty, `CGC1`, `CGC2`, `CSC1`, `CSC2`, `RLC`, `RHSC`, `OCHI`), `city`, `county`, `state`, `zipCodePrefix`, `endorsementKeyword`, `workersCompensationExempt` (`EXEMPT`, `NOT_EXEMPT`): list filters.
- `maxResults`: default 100. **An input with no filter returns 100 statewide licenses and bills them**: always send `licenseNumber` or `name`. One number can produce several rows (one per license type and holder), each billed, and the same number can belong to someone else under another type, such as a home inspector (`OCHI`): check `licenseHolderName`.
- `bondExpirationDate` **is not the bond's end date.** In the state's dataset it always repeats `licenseExpirationDate` (all 50,891 rows that had one on 2026-12-24). Report the bond company and amount, and leave this date out.

Dataset row: `recordKey`, `licenseNumber`, `licenseTypeCode`, `licenseType`, `relatedLicenseNumber`, `relatedLicenseType`, `licenseHolderName`, `endorsement`, `licenseStatus` (`ACTIVE`), `licenseExpirationDate`, `originalRegistrationDate`, `address`, `city`, `state`, `zipCode`, `county`, `phoneNumber`, `faxNumber`, `responsibleManagingIndividual`, `workersCompensationExempt`, `bondCompany`, `bondAmount`, `bondExpirationDate`, `insuranceCompany`, `insuranceAmount`, `insuranceExpirationDate`, `sourceDatasetId`, `sourceUpdatedAt`, `sourceUrl` (dataset page), `scrapedAt`.

---

## Texas: `tdlr-texas-scraper`

Texas Department of Licensing and Regulation license search with detail pages, for every TDLR program: electricians, air conditioning contractors and technicians, elevator contractors, cosmetologists, tow truck operators, auctioneers and others. Not every trade is a TDLR program: when the trade the user names is not among TDLR's programs, tell the user the plugin has no Texas source for it rather than running a search that cannot match. **USD 0.025 per record**.

Input:
```json
{"licenseType": "Air Conditioning Contractors", "licenseNumber": "TACLA00028749C", "maxResults": 1}
```
By business: `{"licenseType": "Air Conditioning Contractors", "businessName": "NUVO HVAC", "maxResults": 5}`.
- `licenseType`: the TDLR program, in TDLR's wording. The Actor accepts a long fixed list that its schema does not publish in full; documented values include `Electricians`, `Air Conditioning Contractors`, `A/C Technicians`, `Elevator Contractors`, `Cosmetologists`, `Tow Truck Operators`, `Auctioneers`, `Associate Auctioneers`, `Athletic Trainers`, `Audiologist`. Send it with every search. Several programs (Barbers, Massage Therapist, Mold Remediation) currently return nothing and cost only the start fee. Whether a license-number search works without a program is not documented.
- `licenseNumber`: single-license verification, in TDLR's own format with its prefix (an air conditioning contractor license looks like `TACLA00028749C`); a test run with that number returned the full record. A test run with the Actor schema's example, Electricians `80019`, returned no license, so a bare number may not match: when a number search finds nothing, offer a business-name search before saying "not found". `businessName` or `ownerName` ("LAST, FIRST" or last name), never both: **"starts with"** matches, so send the beginning of the legal name.
- `city`, `county` (the 254 Texas counties plus `Out Of State`), `zipCode`: filters. `technicianType` (`All` default, `Registered`, `Certified`): A/C Technicians only.
- `maxResults`: default **50**; send 1 for a number and up to 5 for a name.

Dataset row: `licenseNumber`, `licenseType`, `licenseClass` (Master, Journeyman, Apprentice and so on), `licenseDescription`, `businessName`, `contactName`, `dbaName`, `address`, `city`, `state`, `zipCode`, `county`, `phone`, `email`, `status`, `issueDate`, `expirationDate`, `renewalDate`, `bondAmount`, `insuranceAmount`, `sponsor`, `sponsorLicenseNumber`, `sponsorExpiration`, `discipline`, `violations` (free text, null when none), `detailUrl`, `scraped_at`, `source_url`.

---

## Tennessee: `tennessee-contractor-license-lookup`

Tennessee Department of Commerce and Insurance license search, **general Contractor program only**: status, expiry, classification codes, monetary limit and an "active and unexpired" check.

Input:
```json
{"searchType": "license_number", "query": "85359", "maxResults": 1}
```
By business: `{"searchType": "business_name", "query": "Doe River Construction", "maxResults": 3}`.
- `searchType`: `business_name` (**default**), `license_number`, `individual_last_name` (+ `firstName`). A license number sent without `searchType: "license_number"` is searched as a business name. A number search returns only the exact number.
- **A business-name search matches any word of the name.** "Doe River Construction" found 16,670 records on 2026-12-24. The closest name came first in the test runs, and the rows after it were other companies, each billed. Send 3, and check the name in each row.
- `query`: **default "Doe"**, billed when missing; always send.
- `maxResults`: default 10, maximum 25; reads the first result page only (`sourceResultsTruncated` says when there were more). A name search with 25 can reach the run's time limit of 300 seconds: two test runs stopped at 19 and 21 rows, and the status message said so.
- `monetaryLimitUsd` is null when the board shows no amount. When `publicModifiers` has the line "Monetary Limit - Value: UNLIMITED", report an unlimited monetary limit, not a missing one.

Dataset row: `licenseeName`, `entityType`, `licenseNumber` (null on records such as "Application Expired"), `licenseType`, `boardProgram`, `status`, `expirationDate`, `originalLicensureDate`, `appearsActiveAndUnexpired`, `classificationCodes[]` (for example `BC-A`), `monetaryLimitUsd`, `publicModifiers[]`, `city`, `state`, `postalCode`, `county`, `sourceRetrievedAt`, `checkedAt`, `searchType`, `searchQuery`, `sourceDetailUrl`, `detailAvailable`, `sourceUrl`, `sourceResultPosition`, `sourceResultCount`, `sourcePageRecordCount`, `sourceResultsTruncated`.

---

## Washington: `washington-contractor-directory-leads-scraper`

Washington Department of Labor & Industries contractor registry (L&I Verify): registration status, suspension, bond and insurance history, workers' compensation, violation flags, owners and UBI. When Verify is unavailable it falls back to L&I's daily license data (`dataSource: "LNI_LICENSE_DATA"`), where county, owner roles, workers' comp and violation flags are null and only Construction, Electrical, Plumbing and Elevator Contractors are covered, so a tradesperson search (Electrician, Plumber, trainees, Asbestos Worker and others) returns nothing then.

Input:
```json
{"searchType": "LICENSE", "searchTerm": "CASCAAL962RW", "contractorTypes": ["Construction Contractor"], "activeRegistrationOnly": false, "maxResults": 1}
```
By name: `{"searchType": "NAME", "searchTerm": "Cascade", "activeRegistrationOnly": false, "maxResults": 5}`. By UBI: `{"searchType": "UBI", "searchTerm": "602156869", "activeRegistrationOnly": false, "maxResults": 3}`.
- `searchType`: `NAME` (default; business or owner name), `LICENSE` (contractor registration or tradesperson license), `UBI` (9 digits). `searchTerm`: required, 2 to 32 characters.
- `activeRegistrationOnly`: default **true** (hides expired and suspended contractors); send `false`.
- `contractorTypes`: default ["Construction Contractor"]; for an electrician, plumber or others send the type: `Construction Contractor`, `Electrical Contractor`, `Electrical Administrator`, `Electrician`, `Master Electrician`, `Modified Trainee`, `Asbestos Contractor`, `Asbestos Supervisor`, `Asbestos Worker`, `Plumbing Contractor`, `Medical Gas`, `Plumber`, `Plumber Trainee`, `Modified Plumber Trainee`, `Elevator Primary Contact`, `Elevator Contractor`, `Elevator Mechanic`, `Elevator Mechanic Temporary`, `Manufactured Home Installer`.
- `activeWorkersCompOnly` (default false): leave false; it stops the run when Verify is down. `city`, `zipCode`: filters on top of the search. `maxResults`: default 10, maximum 100. `maxPages`: default 10.

Dataset row: `recordId`, `businessName`, `licenseNumber`, `ubi`, `contractorType`, `licenseType`, `licenseTypeCode`, `registrationStatus`, `isActiveRegistration`, `effectiveDate`, `expirationDate`, `suspendDate`, `businessPhone`, `address1`, `address2`, `city`, `state`, `zipCode`, `county`, `businessOwners[]` {name, role, endDate}, `bondHistory[]` {suretyName, amountUsd, effectiveDate, expirationDate, cancelDate, impaired}, `insuranceHistory[]` {insurerName, amountUsd, effectiveDate, expirationDate, cancelDate, impaired}, `workersCompAccountCurrent`, `hasSafetyViolation`, `hasLicenseViolation`, `detailFetched`, `dataSource` (`LNI_VERIFY` or `LNI_LICENSE_DATA`), `sourceUrl`, `sourceSearchUrl`, `scrapedAt`. With the fallback source, county, owner roles, workers' compensation and violation flags are null: say so.
