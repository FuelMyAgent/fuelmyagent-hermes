# Price table

This is the only price list for the plugin. Every skill works out costs from this file. Paths in this file are relative to the `vendor-due-diligence` skill folder. The prices are Apify Store pay-per-event prices on the FREE tier, read from each Actor's live listing on 2026-12-17 and compared again on 2026-12-24, with no change. Paid Apify plans pay the same or less: up to about 20 percent less on the top tiers for most Actors, about a third less for Florida DBPR and Minnesota franchises, up to 40 to 60 percent less for NASBA, Colorado and Connecticut, and only about 12 percent less for FMCSA. All Actors belong to Apify user `muhammadafzal`.

A record is charged when it is written to the dataset. Every run also charges a start event for each started GB of the Actor's default memory: one event for every Actor below except `az-roc-contractor-license-scraper` (2 GB, two events) and `sec-form-d-scraper` (4 GB, four events); `minnesota-franchise-registrations-scraper` has no start event. The start fee column below is the total per run, with those extra events already included. A lookup that finds nothing normally charges only the start fee. Not documented either way: whether the Impressum Actor bills the empty record it writes for a site without a legal notice, and whether Arizona rows removed by its status and classification filters are billed.

Always estimate as **runs × start fee + records × price per record**. A run response can include usage or cost fields (for example `usageTotalUsd`). Those are Apify's internal platform usage, not what the run is billed at, so never report them as the cost.

## Contractor licenses

| Actor (tool slug) | Source | Charged per | Price per record | Start fee per run | Result cap field (default) | Example |
|---|---|---|---|---|---|---|
| `az-roc-contractor-license-scraper` | Arizona Registrar of Contractors | license | **USD 0.134377** | USD 0.012502 | `maxResults` (100) | 1 license: about USD 0.15 |
| `cslb-california-scraper` | California Contractors State License Board | license | USD 0.025001 | USD 0.006251 | `maxResults` (100) | 1 license: about USD 0.03 |
| `colorado-contractor-leads` | Colorado DORA (electrical and plumbing contractors) | license | USD 0.01 | USD 0.005 | `maxResults` (25) | 1 license: about USD 0.02 |
| `connecticut-contractor-directory-leads-scraper` | Connecticut DCP eLicense | credential | USD 0.0009 | USD 0.005 | `maxResults` (25) | 3 credentials: about USD 0.01 |
| `florida-dbpr-contractor-directory` | Florida DBPR construction licenses | license | USD 0.009 | USD 0.005 | `maxResults` (100) | 1 license: about USD 0.01 |
| `illinois-roofing-contractor-directory-leads-scraper` | Illinois IDFPR roofing contractors | business license | USD 0.001 | USD 0.005 | `maxResults` (50) | 1 license: about USD 0.01 |
| `louisiana-contractor-license-lookup` | Louisiana State Licensing Board for Contractors | license | USD 0.006 | USD 0.005 | `maxResults` (1) | 1 license: about USD 0.01 |
| `massachusetts-construction-license-lookup` | Massachusetts Construction Supervisor Licenses | license | USD 0.01 | USD 0.00625 | `maxResults` (20) | 1 license: about USD 0.02 |
| `michigan-contractor-license-lookup` | Michigan LARA | license | USD 0.01 | USD 0.005 | `maxResults` (10, also the maximum) | 1 license: about USD 0.02 |
| `nc-licensing-board-general-contractors-scraper` | North Carolina Licensing Board for General Contractors | license or qualifier | USD 0.003001 | USD 0.006251 | `maxResults` (25) | 1 license: about USD 0.01 |
| `nevada-contractor-license-lookup` | Nevada State Contractors Board | license | USD 0.006 | USD 0.005 | `maxResults` (1) | 1 license: about USD 0.01 |
| `oregon-ccb-contractor-directory-leads-scraper` | Oregon Construction Contractors Board (active licenses) | license, type and holder row | USD 0.002 | USD 0.005 | `maxResults` (100) | 1 license: about USD 0.01 |
| `tdlr-texas-scraper` | Texas Department of Licensing and Regulation | license | USD 0.025001 | USD 0.006251 | `maxResults` (50) | 1 license: about USD 0.03 |
| `tennessee-contractor-license-lookup` | Tennessee Department of Commerce and Insurance | license | USD 0.01 | USD 0.005 | `maxResults` (10) | 1 license: about USD 0.02 |
| `virginia-dpor-professional-license-scraper` | Virginia DPOR (contractors and every other DPOR profession) | license | USD 0.006014 | USD 0.006251 | `maxResults` (25) | 1 license: about USD 0.01 |
| `washington-contractor-directory-leads-scraper` | Washington L&I contractor registry | registration or license | USD 0.01 | USD 0.005 | `maxResults` (10) | 1 registration: about USD 0.02 |

## Professional and business licenses

| Actor (tool slug) | Source | Charged per | Price per record | Start fee per run | Result cap field (default) | Example |
|---|---|---|---|---|---|---|
| `california-dca-professional-license-scraper` | California Department of Consumer Affairs (32 boards and bureaus) | license | USD 0.002001 | USD 0.006251 | `maxResults` (100) | 5 matches: about USD 0.02 |
| `illinois-license-scraper` | Illinois IDFPR professional licenses | license | USD 0.003001 | **USD 0.026058** | `maxResults` (10) | 3 matches: about USD 0.04 |
| `nasba-cpa-directory-scraper` | NASBA CPAverify (CPAs) | CPA license | USD 0.005 | USD 0.005 | `maxResults` (10) | 5 matches: about USD 0.03 |
| `finra-brokercheck-scraper` | FINRA BrokerCheck (brokers and broker-dealer firms) | broker or firm | USD 0.005001 | USD 0.006251 | `maxResultsPerSearch`, per term (10) | 1 CRD lookup: about USD 0.01 |
| `daycare-license-lookup-scraper` | Child care licensing data of NY, TX, WA, PA, DE, CO | provider | USD 0.002 | USD 0.005 | `maxItems` (50) | 10 providers: about USD 0.03 |
| `california-cannabis-license-scraper` | California Department of Cannabis Control | license | USD 0.001 | USD 0.005 | `maxResults` (100) | 3 matches: about USD 0.01 |
| `fmcsa-carrier-safety-scraper` | FMCSA SAFER (motor carriers and brokers) | carrier | USD 0.004 | USD 0.005 | `maxResults` (100) | 1 USDOT number: about USD 0.01 |
| `hdl-municipal-business-license-lookup` | City business-license portals run by HdL (`<city>.hdlgov.com`) | license account | USD 0.005 | USD 0.005 | `maxResults` (5) | 5 matches: about USD 0.03 |

## Company records

| Actor (tool slug) | Source | Charged per | Price per record | Start fee per run | Result cap field (default) | Example |
|---|---|---|---|---|---|---|
| `sunbiz-florida-business-scraper` | Florida Division of Corporations (Sunbiz) | entity | **USD 0.01645** | USD 0.006251 | `maxResults` (1) | 3 matches: about USD 0.06 |
| `ny-business-entity-scraper` | New York Department of State (active entities) | entity | USD 0.010001 | USD 0.006251 | `maxResults` (50) | 1 DOS ID: about USD 0.02 |
| `co-ct-or-business-entity-registry` | Colorado, Connecticut and Oregon business registries | entity | USD 0.01 | USD 0.005 | `maxTotalResults` (25) | 1 entity: about USD 0.02 |
| `sec-edgar-scraper` | SEC EDGAR (10-K, 8-K, Form 4, 13F) | filing | USD 0.004 | USD 0.005 | `maxFilings` (10) | 10 filings: about USD 0.05 |
| `sec-form-d-scraper` | SEC EDGAR Form D private-offering notices | Form D filing | USD 0.010001 | **USD 0.025004** | `maxResults` (10) | 5 filings: about USD 0.08 |
| `guidestar-propublica-nonprofit-scraper` | ProPublica Nonprofit Explorer (IRS data, Form 990) | organization | USD 0.005001 | USD 0.006251 | `maxResults` (25) | 1 EIN: about USD 0.01 |
| `poland-krs-financial-statements-scraper` | Poland KRS financial-documents register | filing | USD 0.010001 (plus USD 0.005001 per saved file, which cannot occur today) | USD 0.006251 | `maxResults` (100) | 3 filings: about USD 0.04 |
| `poland-krz-national-debtor-registry-scraper` | Poland KRS extract: insolvency and enforcement entries | proceeding | USD 0.01 | USD 0.005 | `maxResults` (100) | no entries returned: USD 0.005 (start fee only, seen in a test run); 2 proceedings: USD 0.025 |
| `impressum-eu-legal-notice-extractor` | A company website's Impressum or legal notice | website | USD 0.003001 | USD 0.006251 | one record per URL in `startUrls` | 1 website: about USD 0.01 |
| `minnesota-franchise-registrations-scraper` | Minnesota Department of Commerce franchise filings | document | **USD 0.015** | none | `maxResults` (25) | 10 documents: about USD 0.15 |
| `wisconsin-franchise-search-scraper` | Wisconsin DFI active franchise registrations | registration | USD 0.013552 | USD 0.006251 | `maxItems` (50) | 1 match: about USD 0.02 |
| `courtlistener-rss-scraper` | CourtListener search feeds (published US court opinions) | feed item | USD 0.00799 | USD 0.006251 | `maxResults` (100) | 20 items: about USD 0.17 |

## Sanctions

| Actor (tool slug) | Source | Charged per | Price per record | Start fee per run | Result cap field (default) | Example |
|---|---|---|---|---|---|---|
| `uk-hm-treasury-sanctions-scraper` | UK Sanctions List (successor to OFSI's Consolidated List) | name, alias or address row | USD 0.002001 | USD 0.006251 | `maxResults` (100) | 1 name, up to 50 rows: about USD 0.11 at most; a clean name about USD 0.01 |

## Typical checks

- One contractor license on most state boards: about USD 0.01 to 0.03. Arizona: about USD 0.15 a license.
- Several Virginia licenses: one run for every 10 numbers, because DPOR refuses longer runs. 25 licenses in 3 runs: about USD 0.17.
- One professional license (CPA, broker, California or Illinois board, daycare, cannabis license, USDOT number): about USD 0.01 to 0.04.
- One company record (state registry, SEC, nonprofit, KRS): about USD 0.01 to 0.06.
- One sanctions name screen: about USD 0.01 to 0.11, depending on how many rows match.
- A standard vendor check (one license, one registry record, a sanctions screen of the company and up to two named principals with up to 50 rows each, and up to 20 recent court opinions naming the company): about USD 0.05 to 0.60; an Arizona license adds about USD 0.13. Most of the range is the sanctions rows and court items actually returned: a name with no sanctions hits costs about USD 0.006.

## Defaults that cost money or hide records

Several Actors fall back to a sample value or an "active only" filter when a field is left out. A sample value is billed; an active-only filter turns a lapsed or revoked license into a false "not found". Always send the identifier and the cap, and the "all statuses" setting named in the contract:

- **Sample values that are billed when the search field is missing**: Louisiana `searchQuery` "45183", Massachusetts `queries` ["CS-067262"], Michigan `licenseNumber` "2101209706", Nevada `searchQuery` "0014202", Tennessee `query` "Doe", NASBA `lastName` "Smith", New York `query` "IBM" (with `maxResults` 50), Colorado-Connecticut-Oregon registry `searchTerms` ["NIKE, INC."] in all three states, Sunbiz "Disney", KRS `krsNumbers` ["0000028860"], ProPublica a search for "nonprofit" (25 records), Impressum the Zalando website.
- **Active-only defaults to override**: Washington `activeRegistrationOnly` (send `false`), Illinois roofing `includeInactiveStatuses` (send `true`), California DCA `includeInactive` (send `true`), Colorado `licenseStatus` (send `"ALL"`), Connecticut `licenseStatus` (send `"ALL"`), California cannabis `licenseStatus` (send `"All statuses"`), Florida `statuses` (send `[]`).
- **Narrow defaults to override**: Florida `cities` ["Miami"], `licenseTypes` ["CGC"] and `onlyBusinessLeads` true (send `[]`, `[]`, `false`); Connecticut `contractorTypes` ["HOME_IMPROVEMENT"] (send `["ALL"]`); Washington `contractorTypes` ["Construction Contractor"]; Michigan `licenseType` "Residential Builder Individual"; California DCA `agency` "professionalFiduciaries"; SEC EDGAR `formTypes` all four forms; KRS `toYear` 2025.
- **Sources that list active records only**, so absence means "not on the active list" rather than "never licensed": Oregon CCB, New York DOS, the Oregon part of the three-state registry, Wisconsin franchises, and for Pennsylvania and Colorado the daycare datasets.
- **Expensive per record**: Arizona ROC (USD 0.13), CSLB and TDLR (USD 0.025), Sunbiz (USD 0.016), Minnesota franchises (USD 0.015), Wisconsin franchises (USD 0.014). Send the smallest cap that answers the question.
