# Source routing

Pick the Actor from the place and the kind of record. "Actor" names the tool on the business-records MCP server. Paths in this file are relative to the `vendor-due-diligence` skill folder. Prices are in `references/price-table.md`; inputs in the contracts named in each section.

## Contractor licenses by state

Contracts: `../contractor-license-check/references/contractor-contracts.md` (Virginia: `../professional-license-check/references/professional-contracts.md`).

| State | Board and scope | Actor | Look up by | Notes |
|---|---|---|---|---|
| Arizona | Registrar of Contractors | `az-roc-contractor-license-scraper` | license number, business name, qualifying party | USD 0.134 a record; send `scrapeDetailPage: true` |
| California | Contractors State License Board | `cslb-california-scraper` | license number, business name, personnel name | bonds, workers' comp, discipline; ZIP search broken |
| Colorado | DORA electrical and plumbing contractors only | `colorado-contractor-leads` | license number, company name | general contractors are licensed locally and are not covered |
| Connecticut | DCP contractor credentials, 17 trades | `connecticut-contractor-directory-leads-scraper` | license number or credential code, name | send `contractorTypes: ["ALL"]` |
| Florida | DBPR Construction Industry board | `florida-dbpr-contractor-directory` | license number, name or address text | override four defaults; weekly file |
| Illinois | IDFPR roofing contractors | `illinois-roofing-contractor-directory-leads-scraper` | license number, business name | discipline records; other professions in the professional routing |
| Louisiana | State Licensing Board for Contractors | `louisiana-contractor-license-lookup` | license number, company, qualifying party, phone, location | one mode per run |
| Massachusetts | Construction Supervisor Licenses only | `massachusetts-construction-license-lookup` | CSL number, surname | Home Improvement Contractor registrations not covered |
| Michigan | LARA builders and trade contractors | `michigan-contractor-license-lookup` | license number, business name, person name | one license type per run, must match |
| North Carolina | Licensing Board for General Contractors | `nc-licensing-board-general-contractors-scraper` | license or qualifier number, company, qualifier name, phone | electrical and plumbing boards not covered |
| Nevada | State Contractors Board | `nevada-contractor-license-lookup` | license number, company, principal | monetary limit and bonds |
| Oregon | Construction Contractors Board, active licenses only | `oregon-ccb-contractor-directory-leads-scraper` | license number, name | bond, insurance, workers' comp; absent = not on the active list |
| Tennessee | Commerce and Insurance, general contractors | `tennessee-contractor-license-lookup` | license number, business name, last name | monetary limit, "active and unexpired" check |
| Texas | TDLR programs (electricians, air conditioning, elevators and others) | `tdlr-texas-scraper` | license number with program, business or owner name | USD 0.025 a record; discipline and violations |
| Virginia | DPOR, all contractor classes and other professions | `virginia-dpor-professional-license-scraper` | license number, free-text name | status only on some records (such as REVOKED): use the expiry date too; at most 10 numbers per run |
| Washington | L&I contractor registry and trade licenses | `washington-contractor-directory-leads-scraper` | registration or license number, UBI, name | bonds, insurance, workers' comp, violation flags; send `activeRegistrationOnly: false` |

Not covered: every other state (for example New York, New Jersey, Pennsylvania, Georgia, Ohio, Utah), city and county contractor licenses, Massachusetts Home Improvement Contractor registrations, and trades the listed boards do not license. Say so plainly, name the board the user could check by hand when you know it from the user or the state's own site, and never route a request to another state's Actor.

## Professional and business licenses

Contracts: `../professional-license-check/references/professional-contracts.md` (Texas TDLR: `../contractor-license-check/references/contractor-contracts.md`).

| Profession or business | Coverage | Actor | Look up by |
|---|---|---|---|
| CPA | US states and territories taking part in NASBA CPAverify | `nasba-cpa-directory-scraper` | surname (required) plus first name, license number, state |
| Stockbroker or broker-dealer firm | US, FINRA BrokerCheck | `finra-brokercheck-scraper` | CRD number or name |
| California licensed professions (nurses, doctors, pharmacists, dentists, engineers, architects, accountants, structural pest control, security and investigators, automotive repair, cosmetology and 20 more) | California DCA, 32 boards | `california-dca-professional-license-scraper` | license number, name, business name, within one board |
| Illinois licensed professions | IDFPR | `illinois-license-scraper` | license number, name, profession wording |
| Virginia licensed professions (real estate, appraisers, architects, engineers, surveyors, cosmetologists, barbers and others) | DPOR | `virginia-dpor-professional-license-scraper` | license number, free-text name |
| Texas TDLR programs (electricians, A/C technicians, cosmetologists, tow trucks, auctioneers and others) | TDLR | `tdlr-texas-scraper` | license number, business or owner name, with the program |
| Child care provider | NY, TX, WA, PA, DE, CO | `daycare-license-lookup-scraper` | provider name and place (no license-number search) |
| Cannabis business | California DCC | `california-cannabis-license-scraper` | license number, business or owner name |
| Trucking company or freight broker | US, FMCSA SAFER | `fmcsa-carrier-safety-scraper` | USDOT number, MC/MX/FF docket, name |
| City business license | California and other cities on HdL portals | `hdl-municipal-business-license-lookup` | business name, address or type, with the city's portal URL |

Not covered: lawyers and bar admissions, doctors and nurses outside California and Illinois, insurance agents, real estate agents outside Virginia and Illinois, investment advisers registered only with the SEC or a state, pest control outside California, and child care outside the six states.

## Company records

Contracts: `../company-records-check/references/company-contracts.md`.

| Need | Coverage | Actor | Look up by |
|---|---|---|---|
| Registration, status, agent, officers | Florida | `sunbiz-florida-business-scraper` | name, FEI/EIN, officer or agent name, Sunbiz detail URL |
| Registration, status, agent, filings | New York (active entities only) | `ny-business-entity-scraper` | DOS ID, name |
| Registration, status, agent | Colorado, Connecticut, Oregon (Oregon active only) | `co-ct-or-business-entity-registry` | registry ID, legal name |
| Annual reports and material events | US public companies and other SEC filers | `sec-edgar-scraper` | ticker, CIK |
| Private fundraising notices | Companies and funds that filed Form D | `sec-form-d-scraper` | CIK, name (full text) |
| Nonprofit status and finances | US tax-exempt organizations | `guidestar-propublica-nonprofit-scraper` | EIN, name |
| Filed annual accounts | Poland | `poland-krs-financial-statements-scraper` | KRS number |
| Insolvency, liquidation, enforcement | Poland | `poland-krz-national-debtor-registry-scraper` | KRS or NIP |
| Declared legal entity, VAT ID, register number | Company websites in the EU (mainly German-speaking) | `impressum-eu-legal-notice-extractor` | website URL |
| Franchise filings and FDDs | Minnesota | `minnesota-franchise-registrations-scraper` | franchisor legal name |
| Active franchise registration | Wisconsin | `wisconsin-franchise-search-scraper` | franchisor name |
| Recent published court opinions naming the company | US courts, through CourtListener | `courtlistener-rss-scraper` | company name in quotes |

Not covered: company registries of the other US states and of countries other than Poland (UK Companies House, the German Handelsregister and others: the Impressum Actor gives the register number to check by hand), credit reports, beneficial ownership, liens and judgments, UCC filings, and complete litigation history.

## Sanctions

Contract: `../sanctions-screening/references/sanctions-contract.md`.

| List | Actor |
|---|---|
| UK Sanctions List (successor to OFSI's Consolidated List) | `uk-hm-treasury-sanctions-scraper` |

Not covered: the US OFAC SDN and consolidated lists, EU and UN lists, other national lists, and politically exposed persons. Say so with every screen.

## Reputation

Ratings, reviews and BBB complaints are not public licensing records and are not in this plugin. Do not present a review score as part of a license check.
