# Company record Actor contracts

Business registries, SEC filings, nonprofit records, Polish court-register data, EU legal notices, franchise registrations and published court opinions, read on 2026-12-17 from the Actors' live schemas, and each had one small test run through these contracts the same day; notes that say "seen in a test run" come from those runs. Paths in this file are relative to the `company-records-check` skill folder. Prices are in `../vendor-due-diligence/references/price-table.md`. Tool names are `muhammadafzal--<slug>`, possibly with a server prefix, underscores or a shortened suffix. Never add fields an input does not list.

---

## Florida companies: `sunbiz-florida-business-scraper`

Florida Division of Corporations (Sunbiz): status, filing date, last event, principal and mailing addresses, registered agent, officers and, optionally, annual reports. **USD 0.016 per record**, the most expensive registry in the plugin.

Input, by name:
```json
{"searchTerms": ["Sunshine Holdings LLC"], "searchType": "entityName", "maxResults": 3, "includeFilingHistory": false}
```
By FEI/EIN: `{"searchTerms": ["123456789"], "searchType": "feiNumber", "maxResults": 1}`. By document number: there is no search type for it; pass the Sunbiz detail page URL instead, `{"startUrls": [{"url": "https://search.sunbiz.org/Inquiry/CorporationSearch/..."}], "maxResults": 2}`, using a URL the user gives. In a test run, a `startUrls` lookup with `maxResults` 2 returned only that company, with `searchTerm` null and no "Disney" rows. Still keep only the row whose `sourceUrl` matches the URL given, and prefer a `feiNumber` or exact name search when the user has the FEI/EIN or the name.
- `searchTerms`: always send. When missing, the Actor falls back to "Disney" (stated in the field description) and bills it. Each term is cut to Sunbiz's 45-character limit.
- `searchType`: `entityName` (default), `officerOrRegisteredAgent`, `registeredAgent`, `feiNumber`, `address`, `zipCode`. The person searches list every company tied to a name: use them only to check a named principal of the company being vetted (see the verification rules).
- `maxResults`: default **1**, so a name search returns only the first match, which may be a similarly named company; send 3 to 5. Maximum 1,000.
- `includeFilingHistory` (default false): adds `annualReports[]` (year, filed date); useful to show the company keeps filing. `startUrls`: only URLs beginning with `https://search.sunbiz.org/Inquiry/CorporationSearch/`. `requestDelayMs`: default 500.

Dataset row: `entityName`, `filingType`, `documentNumber`, `feiEin`, `status` (Sunbiz labels such as `Active`, `INACT`, `INACT/MG`), `dateFiled`, `state` (state or country of formation), `lastEvent` (for example ANNUAL REPORT), `principalAddress`, `mailingAddress`, `registeredAgentName`, `registeredAgentAddress`, `officers[]` {title, name, address}, `annualReports[]` {year, filedDate}, `sourceUrl` (the entity's Sunbiz page), `sourceSearchUrl`, `searchTerm`, `searchType`, `scrapedAt`, `warnings[]`. Show officers' names and titles; give an officer's address only when it is the company's address.

---

## New York companies: `ny-business-entity-scraper`

New York Department of State registry of **active** corporations, LLCs, LPs and LLPs (NY Open Data): entity type, status, initial filing date, county, jurisdiction, service-of-process and registered-agent details, chief executive and principal office, optional former names and recent filings. Dissolved, revoked and inactive entities are not in the source, so a dissolved company returns nothing.

Input, by DOS ID:
```json
{"searchBy": "dosId", "query": "1234567", "maxResults": 1, "includeFilings": true, "maxFilingsPerEntity": 5}
```
By exact name: `{"searchBy": "entityName", "query": "ACME PLUMBING LLC", "searchFunctionality": "exactMatch", "maxResults": 3}`.
- `query`: **default "IBM"** with `maxResults` 50 and begins-with matching; always send `query` (or `queries`, up to 50 terms, which replaces it).
- `searchBy`: `entityName` (default) or `dosId`. `searchFunctionality`: `beginsWith` (default), `contains`, `exactMatch`; use `exactMatch` for a legal name, `beginsWith` when unsure of the suffix.
- `entityStatus`: `active` (default) or `inactive`, which the source does not support (the run ends with a warning). Leave the default.
- `entityTypes`: default all four (`corporation`, `limitedLiabilityCompany`, `limitedPartnership`, `limitedLiabilityPartnership`). `includeHistoricalNames` (default false): also match former and assumed names. `includeFilings` (default false; **no extra charge**): recent filings, newest first. `maxFilingsPerEntity`: default 5, maximum 20.
- `maxResults`: default 50, maximum 500. `requestDelayMs`: default 400.

Dataset row: `recordType`, `entityName`, `dosId`, `foreignLegalName`, `fictitiousName`, `entityType`, `entityStatus`, `statementStatus` (biennial statement), `sectionOfLaw`, `dateOfInitialDosFiling`, `effectiveDateInitialFiling`, `inactiveDate`, `durationDateOrLatestDateOfDissolution`, `foreignFormationDate`, `reasonForStatus`, `county`, `jurisdiction`, `nfpCategory`, `serviceOfProcessName`, `serviceOfProcessAddress`, `chiefExecutiveOfficerName`, `chiefExecutiveOfficerAddress`, `principalExecutiveOfficeName`, `principalExecutiveOfficeAddress`, `registeredAgentName`, `registeredAgentAddress`, `entityPrimaryLocationName`, `entityPrimaryLocationAddress`, `filingLinks[]` {linkType, label, url}, `sourceUrl` (DOS public inquiry page), `searchQuery`, `searchBy`, `searchFunctionality`, `entityStatusFilter`, `matchedBy`, `historicalNames`, `filings[]` {filingNum, dateFiled, approvedDate, effectiveDate, documentType, entityType, law}, `scrapedAt`, `warnings`.

---

## Colorado, Connecticut and Oregon companies: `co-ct-or-business-entity-registry`

The three states' open-data business registries by legal name or registry ID: status, formation date, addresses and registered agents. Oregon's source lists **active** registrations only (status always Active). No officers. The Colorado records carry a data disclaimer (`dataSourceDisclaimer`).

Input, by registry ID:
```json
{"searchTerms": ["8739914"], "states": ["OR"], "searchBy": "registryId", "maxResultsPerSearch": 1, "maxTotalResults": 1, "includeRegisteredAgent": true}
```
By name: `{"searchTerms": ["ACME ROOFING LLC"], "states": ["CO"], "searchBy": "name", "matchMode": "exact", "maxTotalResults": 3}`.
- `searchTerms`: **default ["NIKE, INC."]**; always send. Up to 20 legal names or registry IDs. Not an owner, EIN or address search.
- `states`: **default all three**; send the one state, because ID formats differ by state and a name can match companies in the other two (each billed).
- `searchBy`: `name` (default) or `registryId` (digits only). `matchMode`: `exact` (default), `beginsWith`, `contains`; `exact` needs the full legal name, so try `beginsWith` if it finds nothing.
- `maxResultsPerSearch`: default 10 per term and state. `maxTotalResults`: default 25. `includeRegisteredAgent`: default true. `requestDelayMs`: default 350.

Dataset row: `state`, `registryId`, `businessName`, `entityType`, `status` (for example "Good Standing"), `formationDate`, `jurisdiction`, `businessAddress`, `mailingAddress`, `registeredAgents[]` {name, address, role}, `matchedQueries`, `matchedBy`, `sourceDataset`, `sourceDatasetUrl`, `sourceQueryUrl`, `dataSourceDisclaimer`, `scrapedAt`. There is no per-company page link.

---

## US public companies and other SEC filers: `sec-edgar-scraper`

SEC EDGAR filings by ticker or CIK: 10-K annual reports, 8-K material events, Form 4 insider trades and 13F holdings. For a company check it confirms the CIK, legal name and industry code, the latest annual report and recent material events. No financial figures (10-K rows are metadata and links), no address and no registration status. Private companies without a CIK are not covered.

Input, a company check:
```json
{"tickers": ["AAPL"], "formTypes": ["10-K", "8-K"], "startDate": "2025-01-01", "maxFilings": 10, "maxFilingsPerCompany": 10, "extractDetails": true, "expandRecords": false}
```
- `tickers`: tickers or 10-digit CIKs. `tickerOrCik`: one ticker, CIK or company name (how a name is matched is not documented; prefer the CIK). Send one of the two.
- `formTypes`: **default all four** (`10-K`, `8-K`, `4`, `13F`), which fills the cap with insider-trade filings; send `["10-K", "8-K"]` for a company check.
- `startDate`, `endDate` (YYYY-MM-DD). `includeAmendments`: default true. `maxFilings`: default 10 across all companies (maximum 1,000); `maxFilingsPerCompany`: default 10.
- `extractDetails` (default true): parses 8-K items. `expandRecords`: keep `false`; true writes one row per trade or holding, and each row is likely billed. `customUserAgent`: leave empty (a compliant default is used).

Dataset row: `accessionNumber`, `form`, `filingDate`, `reportDate`, `acceptanceDateTime`, `cik`, `ticker`, `companyName`, `entityType`, `sic`, `sicDescription`, `primaryDocument`, `primaryDocumentUrl`, `filingUrl`, `secArchiveUrl`, `isAmendment`, `recordType`, 8-K `itemCodes[]` and `itemsReported[]` {code, title, description}, 10-K `fiscalYearEnd`, `isXBRL`, `interactiveDataUrl`; Form 4 and 13F fields (`reportingOwnerName`, `transactions`, `holdings` and others) are for investment research, not company verification.

---

## Private offerings (Form D): `sec-form-d-scraper`

SEC Form D and D/A notices that private companies and funds file when they raise money under an exemption: amounts offered and sold, investors, exemptions, industry and related persons. Useful to corroborate a private company's claimed fundraising and named executives. Form D is self-reported and says nothing about good standing. The 4 GB default memory makes the start fee USD 0.025.

Input, by CIK:
```json
{"ciks": ["0002036057"], "maxResults": 5}
```
By name: `{"searchQuery": "Acme Robotics", "dateFrom": "2022-01-01", "maxResults": 5}`.
- `ciks` (up to 50), `accessionNumbers` (with `ciks`), `startUrls` (sec.gov filing URLs only). `searchQuery`: EDGAR full-text search, so it also returns filings that merely mention the name; keep rows whose `issuerName` matches.
- `dateFrom`, `dateTo` (YYYY-MM-DD). `maxResults`: default 10, maximum 1,000. `includeRawXml`: keep false. `requestDelayMs`: default 250.
- Send at least one of `ciks`, `accessionNumbers`, `startUrls` or `searchQuery`; what the Actor does with none is not documented.

Dataset row: `accessionNumber`, `formType`, `filingDate`, `acceptedDateTime`, `cik`, `filerName`, `issuerName`, `issuerCik`, `fileNumber`, `isAmendment`, `previousAccessionNumber`, `totalOfferingAmount`, `totalAmountSold`, `totalRemaining`, `minimumInvestmentAccepted`, `securityTypes[]`, `industryGroup`, `investmentFundType`, `is40Act`, `revenueRange`, `aggregateNetAssetValueRange`, `federalExemptions[]`, `dateOfFirstSale`, `firstSaleYetToOccur`, `offeringMoreThanOneYear`, `totalNumberAlreadyInvested`, `issuerAddress`, `signatureName`, `signatureTitle`, `signatureDate`, `relatedPersons[]` (names), `sourceUrl`, `filingDetailUrl`, `primaryDocumentUrl`, `rawXml`, `scrapedAt`, `warnings`.

---

## US nonprofits: `guidestar-propublica-nonprofit-scraper`

ProPublica Nonprofit Explorer (IRS Business Master File and Form 990 data) by EIN or name: legal name and address, 501(c) subsection, ruling date, deductibility, latest revenue, expenses, assets and liabilities, and filing history with links. GuideStar itself is not read; `guidestarUrl` is a link built from the EIN. There is no explicit IRS revocation field.

Input, by EIN:
```json
{"eins": ["530196605"], "maxResults": 1, "includeFilings": true, "maxFilingsPerOrganization": 3, "responseFormat": "detailed"}
```
By name: `{"searchQueries": ["Austin Food Bank"], "state": "TX", "maxResults": 5, "maxPages": 1, "includeFilings": true, "maxFilingsPerOrganization": 3}`.
- `eins` (7 to 9 digits, hyphen optional) or `searchQueries` (name, alias or city). **With neither, the Actor searches "nonprofit" and bills up to 25 records**: always send one.
- `state` (searches only), `nteeCode` (1 to 10 major group), `subsectionCode` (3 = 501(c)(3), 4 = 501(c)(4) and so on): filters. `maxResults`: default 25; set it to the number of EINs. `maxPages`: default 2 (25 organizations a page).
- `includeFilings` (default true), `maxFilingsPerOrganization` (default 5), `responseFormat` (`detailed` default, or `concise`), `requestDelayMs` (default 250).

Dataset row: `ein`, `formattedEin`, `name`, `alternateName`, `address`, `city`, `state`, `zipCode`, `subsectionCode`, `nteeCode`, `organizationStatus`, `classification`, `rulingDate`, `deductibility`, `accountingPeriod`, `latestFilingYear`, `latestFilingType`, `latestRevenue`, `latestExpenses`, `latestAssets`, `latestLiabilities`, `filings[]`, `filingCount`, `guidestarUrl`, `proPublicaUrl`, `nccsUrl` (always null), `organizationUpdatedAt`, `source`, `sourceSearchQuery`, `sourceSearchUrl`, `scrapedAt`, `warnings` (says which year the financials come from). The key-value record `OUTPUT` lists invalid EINs.

---

## Polish companies, filed accounts: `poland-krs-financial-statements-scraper`

The Polish KRS financial-documents register by KRS number: one row per filed document with KRS, NIP, REGON, company name, document type, reporting period and filing date. **The financial figures and the document files are not delivered at present**: the Ministry of Justice repository blocks automated access, so `standardizedFields` and `extractedFields` are null and no file is saved or charged. Use it to confirm a company is on the KRS and files its annual accounts.

Input:
```json
{"krsNumbers": ["0000028860"], "fromYear": 2022, "toYear": 2026, "documentTypes": ["financial_statement"], "includeStandardizedFields": false, "downloadFormat": "none", "maxResults": 10}
```
- `krsNumbers`: **default ["0000028860"]**, a sample company that is billed when the field is missing; always send. Up to 50; spaces and missing leading zeros are fixed.
- `fromYear` (default 2023), `toYear` (**default 2025**, which drops 2026 filings): send the years you want.
- `documentTypes`: default `["financial_statement"]`; an empty array keeps every document type (other values are not listed).
- `includeStandardizedFields`, `includeExtractedFields`: not available today; send `false`. `downloadFormat`: send `none`.
- `maxResults`: default 100 across all companies, maximum 5,000. No search by name, NIP or REGON.

Dataset row: `recordId`, `krs`, `nip`, `regon`, `companyName`, `documentType`, `filingDate`, `periodMajorYear`, `periodFromDate`, `periodToDate`, `preparationDate`, `isCorrection`, `isIasCompliant`, `language`, `schemaName`, `schemaVersion`, `standardizedFields` (null), `extractedFields` (null), `mainDocument`, `savedFiles[]` (empty), `source`, `sourceUrl`, `scrapedAt`.

---

## Polish companies, insolvency and enforcement: `poland-krz-national-debtor-registry-scraper`

Bankruptcy, restructuring, liquidation, dissolution, arrears and enforcement entries for a Polish company by KRS or NIP, read from the official KRS extract (Ministry of Justice Open API KRS; a NIP is resolved through the Ministry of Finance VAT White List). One row per court proceeding. A company with no entries returns no rows and costs only the start fee. The run's status message and its key-value record `OUTPUT` say which case you have (seen in test runs on 2026-12-17):
- No entries: the status message starts `EMPTY:`, `OUTPUT.outcome` is `EMPTY` and the search's `searches[].status` is `EMPTY`.
- Entries returned: `searches[].status` is `DATA`. When `maxResults` cut the list short, the message starts `PARTIAL:` and `OUTPUT` has `stoppedAtResultCap: true`.
- How a timeout or a NIP that does not resolve is reported was not tested: anything other than `EMPTY` with no rows is a failed check.

The KRZ portal itself is not queried, so a proceeding recorded only in KRZ may not appear.

Input:
```json
{"searches": [{"identifierType": "krs", "identifier": "0000184508", "reference": "supplier-01"}], "maxSearches": 1, "maxResults": 50}
```
- `searches`: required, 1 to 20 objects. `identifierType`: `krs` (default) or `nip`; **never use `pesel`** (a private person's ID, which this plugin does not search). `identifier`: KRS up to 10 digits or NIP 10 digits. `reference`: your own label for the company (never a personal identifier). The field is stored as secret input.
- `maxSearches`: default **1**, so only the first search runs; set it to the number of searches.
- `apiKey`: leave empty (it is for a commercial registry API). `maxResults`: default 100. `refreshTimeoutSeconds`: default 90.

Dataset row: `recordId`, `searchReference`, `identifierType`, `debtorName`, `krs`, `nip`, `proceedingId`, `caseSignature`, `proceedingType` (in Polish, for example "Postępowanie upadłościowe", bankruptcy proceedings), `proceedingStatus` (for example "W toku", in progress), `startedAt`, `createdAt`, `endedAt`, `source`, `sourceUrl`, `retrievedAt`. Translate the Polish labels and keep the original next to them.

---

## EU company legal notices: `impressum-eu-legal-notice-extractor`

Reads a company website's Impressum or legal-notice pages (German, English, French, Spanish, Italian and Dutch labels) and returns what the site declares: legal name and form, VAT ID, tax number, commercial register entry and court, address and managing directors. **Self-declared website data, not a registry check**: the VAT ID and register number are as printed and are not validated against VIES or the Handelsregister. Use it as the first step that tells you which entity and register number to check.

Input:
```json
{"startUrls": [{"url": "https://www.bosch.de"}], "maxLegalPages": 4, "requestTimeoutSecs": 20}
```
- `startUrls`: company homepages or Impressum URLs, one record per site. **Default is the Zalando corporate site**, billed when the field is missing; always send. Use only `{"url": ...}` items with the default GET method.
- `maxLegalPages`: default 4, maximum 10 (0 reads only the given URL). `requestTimeoutSecs`: default 20.

Dataset row: `sourceUrl`, `legalNoticeUrls[]`, `companyName` (null when not found), `legalForm`, `vatId`, `taxId`, `commercialRegister` (for example "HRB 14000"), `registerCourt` (for example "Amtsgericht Stuttgart"), `address`, `street`, `postalCode`, `city`, `country`, `managingDirectors[]`, `phone`, `email`, `website`, `sourceLanguage`, `extractionMethod`, `scrapedAt`, `warnings`. A site without a legal notice still returns a row with empty fields; whether that row is billed is not documented.

---

## Franchisors, Minnesota filings: `minnesota-franchise-registrations-scraper`

Minnesota Department of Commerce (CARDS) public franchise filings by franchisor name: Franchise Disclosure Documents, applications, renewal, amendment and withdrawal orders and notices, one row per document with dates, file number and the public PDF link. **No registration status** (`registrationStatus` and `renewalDueDate` are always null): it shows that filings exist, not that a registration is current. USD 0.015 per document and no start fee.

Input:
```json
{"searchTerm": "valvoline", "maxResults": 10, "includeDocuments": true}
```
- `searchTerm`: franchisor legal name or part of it (not the brand name, not a file number). **Blank lists the current year's documents of every franchisor** and bills up to 25 rows; always send.
- `maxResults`: default 25, maximum 250; one franchisor can fill it, and the order of rows is not documented. `includeDocuments`: default true. `requestDelayMs`: default 1200.

Dataset row: `franchisorName`, `registrationStatus` (null), `submissionType`, `registrationDate`, `renewalDueDate` (null), `recordId`, `detailUrl`, `documentUrls[]`, `documentTitle`, `franchiseNames`, `documentType`, `year`, `fileNumber`, `notes`, `receivedDate`, `addedOn`, `documentUrl`, `source`, `scrapedAt`.

---

## Franchisors, Wisconsin registrations: `wisconsin-franchise-search-scraper`

Wisconsin Department of Financial Institutions list of **active** franchise registrations, paged alphabetically with a name filter: name, status and expiry date. Absence means "no active Wisconsin registration found", not "never registered". There is no registration ID.

Input:
```json
{"searchName": "7-Eleven", "maxItems": 5, "maxPages": 10, "maxConcurrency": 1}
```
- `searchName`: legal or trade name contains the text. **Blank lists active registrations and bills up to 50 rows**; always send.
- `maxPages`: default 10, maximum 100, read in alphabetical order. A franchisor later in the alphabet is not reached with the default: before reporting "not found", rerun with `maxPages` 100 (billing is per record, so more pages cost time, not records). How many rows a page holds is not documented.
- `maxItems`: default 50, maximum 500. `maxConcurrency`: keep 1.

Dataset row: `name`, `status`, `expirationDate`, `registrationId` (null), `registrationUrl` (null), `sourceUrl`, `sourceType`, `searchName`, `scrapedAt`.

---

## Published court opinions naming a company: `courtlistener-rss-scraper`

CourtListener (a third-party legal database, not an official court source) search feeds: recent published US court opinions whose text matches a query. **Recent items only and unstructured**: no case number, party list, case type or outcome. It is a "recent court opinions that mention this company" signal, not a litigation history, a docket search or a judgment search. Use it only with a company's name, never a private person's.

Input:
```json
{"searchQueries": ["\"Sampson Regional Medical Center\""], "maxResults": 20, "includeContent": false}
```
- `searchQueries`: CourtListener search syntax; put the company's legal name in double quotes. Up to 300 characters.
- `feedUrls`, `docketIds`, `jurisdictionUrls`: other feeds; this plugin does not use them (the jurisdiction feeds are high-volume streams of every opinion).
- `maxResults`: default 100; send 20. `includeContent`: default true; send `false` (titles, dates, court and summary are enough). `maxRequestRetries`: default 2.

Dataset row: `itemId`, `title` (usually the case name), `url` (CourtListener page), `publishedAt`, `updatedAt`, `author` (usually the court), `summary`, `content`, `categories[]`, `feedTitle`, `feedUrl`, `feedType`, `scrapedAt`. Case names often include private individuals (the other party): list the case name, court, date and link only, and do not search further on those people.
