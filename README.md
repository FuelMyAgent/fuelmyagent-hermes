# FuelMyAgent for Hermes Agent

Property, business-check, job-market, travel, vehicle, resale, finance, software, B2B prospecting and scholarly research from chat, in ten skill groups. Use one group or all ten: each has its own server, its own Apify sign-in and its own on/off switch.

**Read this before you install:**

- **It costs money.** The 69 skills use 164 Actors (hosted tools) on [Apify](https://apify.com). Each run is billed to your own Apify account. The plugin itself is free.
- **The author is paid.** All 164 Actors are published on Apify Store by this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`), who is paid for every run.
- **You choose when it is used.** The skills are for requests that name FuelMyAgent or one of its groups, not for general questions. See [How to ask](#how-to-ask).
- **Every paid call needs your approval, so none runs unattended.** See [Approval and unattended runs](#approval-and-unattended-runs).
- **Your request goes to Apify.** Nothing runs on your computer: the package is skills and server addresses, with no code, hooks or telemetry. See [Data and privacy](#data-and-privacy).

## Skill groups

| Group | Server | Covers | Skills | Actors | Price on Apify |
|---|---|---|---|---|---|
| **Property** | `property-research` | Homes and commercial listings for sale and to rent in 11 countries, sold prices, assessor and permit records, agent and broker contacts, neighborhood reports | `agent-broker-leads`, `neighborhood-report`, `property-records`, `property-search`, `real-estate-cost-estimate`, `sold-price-check` | 26 | USD 0.002 to 0.06 per row, USD 0.25 per Rightmove market report, plus up to USD 0.017 per run |
| **Business checks** | `business-records` | Contractor and professional licenses, company registries and filings, UK sanctions screening, vendor due-diligence reports | `business-verification-cost-estimate`, `company-records-check`, `contractor-license-check`, `professional-license-check`, `sanctions-screening`, `vendor-due-diligence` | 37 | USD 0.0009 to 0.025 per record, USD 0.134 per Arizona ROC license, plus up to USD 0.026 per run |
| **Jobs** | `job-market-data` | Open jobs on 13 job boards, company hiring checks, pay ranges and demand, saved job digests, edX courses | `company-hiring-check`, `job-alert-digest`, `job-market-cost-estimate`, `job-search`, `salary-research`, `skills-to-learn` | 17 | USD 0.001 to 0.031 per result, plus up to USD 0.006 per run |
| **Travel** | `travel-data` | Train, bus and flight fares, cheapest day, hostels, restaurants, events, EV chargers, trip plans | `activity-finder`, `ev-charging-check`, `fare-compare`, `flexible-dates`, `restaurant-finder`, `stay-finder`, `travel-cost-estimate`, `trip-planner` | 20 | USD 0.001 to 0.0175 per result, plus up to USD 0.10 per run |
| **Vehicles** | `vehicle-market-data` | Used and new car listings, fair-price checks, car and salvage auctions, EV specs, heavy equipment, self-service salvage yards, saved watches | `car-auctions`, `equipment-prices`, `ev-specs`, `fair-price-check`, `listing-watch`, `salvage-yard-search`, `used-car-search`, `vehicle-cost-estimate` | 18 | USD 0.002 to 0.05 per result, plus up to USD 0.10 per run |
| **Resale** | `resale-listings` | Second-hand listings on local classifieds, used phones, designer resale, collectibles auctions, rare books, US estate sales, price checks, saved watches | `classifieds-search`, `collectibles-auctions`, `estate-sale-finder`, `fashion-resale`, `rare-book-search`, `resale-cost-estimate`, `resale-price-check`, `resale-watch`, `used-device-prices` | 14 | USD 0.003 to 0.021 per result, plus up to USD 0.10 per run |
| **Finance** | `market-data` | Stock, ETF, index and crypto quotes and price history, FRED and IMF economic figures, SEC 13F holdings, fund ratings, market headlines and trader ideas. Data only: no advice, no trading | `economic-data`, `finance-cost-estimate`, `fund-research`, `institutional-holdings`, `market-news`, `market-quotes` | 9 | USD 0.002 to 0.026 per result, USD 0.16 per Morningstar fund, plus up to USD 0.071 per run |
| **Software** | `software-market-data` | App Store and Google Play reviews as counted themes, iPad App Store search, software alternatives, GitHub repositories, developer questions, tech news | `app-review-analysis`, `app-store-research`, `developer-questions`, `github-repo-search`, `software-alternatives`, `software-research-cost-estimate`, `tech-news` | 9 | USD 0.0026 to 0.02 per result, plus up to USD 0.0063 per run |
| **Prospecting** | `prospecting-data` | LinkedIn company pages and business profiles from links the user supplies, Clutch agency shortlists, agency review analysis, AI company data and fit scores for a lead list, disposable email domains | `agency-finder`, `agency-review-analysis`, `disposable-email-check`, `lead-enrichment`, `linkedin-lookup`, `prospecting-cost-estimate` | 6 | USD 0.01 to 0.08 per result, USD 0.10 per agency for review analysis plus USD 0.05 when a business email is found, plus up to USD 0.01 per run |
| **Scholarly** | `scholarly-data` | Papers on OpenAlex, Semantic Scholar and Google Scholar, citation counts, literature overviews, open access books, NASA reports, gene and drug-target records | `citation-check`, `gene-target-research`, `literature-review`, `nasa-report-search`, `open-access-books`, `paper-search`, `scholarly-cost-estimate` | 8 | USD 0.002 to 0.009 per result, plus up to USD 0.0063 per run |

Prices are Apify Store prices on the FREE tier, read between 2026-12-17 and 2026-12-28 and compared with the Store again on 2026-12-29. Only the start fees of AutoScout24 and Arizona ROC differed: both are now lower than listed here. The prices of the Finance, Software, Prospecting and Scholarly groups were read on 2026-12-31, and those of the Property group again on 2027-01-02. Paid Apify plans pay the same or less. [Prices and data notices by group](#prices-and-data-notices-by-group) lists every source.

## Install

Needs Hermes 1.0.2 or newer.

```bash
hermes plugins install fuelmyagent --no-enable
```

```bash
hermes plugins enable fuelmyagent
```

## Choose your groups

Sign in to the groups you want and switch off the others. A group you have not signed in to cannot run anything.

| Group | Sign in | Switch off | Switch back on |
|---|---|---|---|
| Property | `hermes mcp login property-research` | `hermes mcp disable property-research` | `hermes mcp enable property-research` |
| Business checks | `hermes mcp login business-records` | `hermes mcp disable business-records` | `hermes mcp enable business-records` |
| Jobs | `hermes mcp login job-market-data` | `hermes mcp disable job-market-data` | `hermes mcp enable job-market-data` |
| Travel | `hermes mcp login travel-data` | `hermes mcp disable travel-data` | `hermes mcp enable travel-data` |
| Vehicles | `hermes mcp login vehicle-market-data` | `hermes mcp disable vehicle-market-data` | `hermes mcp enable vehicle-market-data` |
| Resale | `hermes mcp login resale-listings` | `hermes mcp disable resale-listings` | `hermes mcp enable resale-listings` |
| Finance | `hermes mcp login market-data` | `hermes mcp disable market-data` | `hermes mcp enable market-data` |
| Software | `hermes mcp login software-market-data` | `hermes mcp disable software-market-data` | `hermes mcp enable software-market-data` |
| Prospecting | `hermes mcp login prospecting-data` | `hermes mcp disable prospecting-data` | `hermes mcp enable prospecting-data` |
| Scholarly | `hermes mcp login scholarly-data` | `hermes mcp disable scholarly-data` | `hermes mcp enable scholarly-data` |

Run these in a terminal. Signing in opens Apify's consent page in your browser; a free Apify account works. If a package update changes a group's Actor list, sign in to that group again: newer Hermes versions tie a sign-in to the server's exact address. Start a new chat, or run `/reload mcp`, after a change. `hermes mcp list` shows which groups are on.

Switching a server off removes that group's tools. Its skills stay in the skills list until you hide them too. To hide them, add their names under `skills.disabled` in `~/.hermes/config.yaml`. For example, to hide the Scholarly group:

```yaml
skills:
  disabled:
    - fuelmyagent:citation-check
    - fuelmyagent:gene-target-research
    - fuelmyagent:literature-review
    - fuelmyagent:nasa-report-search
    - fuelmyagent:open-access-books
    - fuelmyagent:paper-search
    - fuelmyagent:scholarly-cost-estimate
```

If you already installed one of the ten separate FuelMyAgent plugins in Hermes, remove it first. They use the same server names, and Hermes loads only one server per name.

## How to ask

Name FuelMyAgent, or one of its groups, in your request:

- "Use FuelMyAgent to check sold prices in M20 2."
- "Use FuelMyAgent's Travel group to compare fares from London to Manchester next Friday."
- "Use FuelMyAgent to check whether $24,000 is a fair price for a 2019 RAV4."
- "What would FuelMyAgent charge for 100 job listings?"

Once you have chosen it for a task, you do not need to repeat the name for the next step of that task. A general question such as "how much is my house worth" is not a reason to use these skills, and each skill's description tells the agent so. That is an instruction to the agent, not a lock; the approvals below still apply to every paid run.

## Approval and unattended runs

You approve paid runs in two places:

1. **In the chat.** Before the first paid run in a conversation, the skill names the Actor, says it is a paid Actor from this plugin's author, shows the estimated cost and waits for your yes. It asks again before anything estimated above USD 0.50.
2. **In Hermes.** The package marks all ten servers `untrusted`, so Hermes shows its own approval prompt for each call. This holds even if you add a server with the same name to your own config, unless that entry sets `trust: full`. Hermes also asks before the free calls that check a run or read its results (`get-actor-run`, `get-dataset-items`); answering **Session** or **Always** for those does not allow paid runs.

**A call that needs approval cannot run unattended.** In a cron job, `hermes chat -q`, a gateway with no approver, or any other run where nobody can answer, Hermes refuses the call and nothing is charged. Do not schedule these skills. The job digest and the saved watches are re-run by asking for them in a live chat.

Two choices of yours turn the Hermes prompt off, and then it no longer protects unattended runs:

- Answering **Always** for a tool. Hermes stops asking for that tool, in later chats and in cron jobs. Answer **Once** or **Session** to keep the protection.
- Switching approvals off (`/yolo`, `--yolo` or `approvals.mode: off`).

The skills still tell the agent not to start a paid run when nobody is there to say yes, but that is an instruction to the agent, not a lock. For a hard limit, set a monthly usage limit in your Apify account's billing settings.

## Data and privacy

- Your request is sent to Apify's hosted MCP server (`mcp.apify.com`), which runs the Actor on your Apify account. What each group sends is listed below.
- Results are stored in your Apify account's datasets for your plan's retention period. The plugin stores nothing itself and sends nothing to any other service. When you ask for a report, digest or saved watch as a file, the agent writes it to your working folder.
- You authorize Apify through OAuth. Hermes stores the sign-in, separately for each group; the plugin never sees it. `hermes mcp logout <server>` removes it.
- The list of tools comes from Apify's server when Hermes connects, so it is not fixed by the version of this package.
- FuelMyAgent is independent and not affiliated with Apify, Nous Research or the sites, registers and operators the Actors read.

## Prices and data notices by group

Each run costs its start fee plus the price of each row returned. A search that finds nothing normally charges only the start fee. To get an estimate without running anything, ask "what will this cost with FuelMyAgent".

### Property

Server `property-research`, 26 Actors. Sent to Apify: places, filters, addresses or parcel IDs, agent search terms. From [real-estate-research](https://github.com/FuelMyAgent/real-estate-research) 1.0.2.

| Source | Per row | Per run start | Example |
|---|---|---|---|
| Domain.com.au | USD 0.002 | USD 0.006 | 20 listings: about USD 0.05 |
| PropertyPal | USD 0.002 | USD 0.006 | 20 listings: about USD 0.05 |
| Crexi | USD 0.002 | USD 0.005 | 20 listings: about USD 0.05 |
| Idealista | USD 0.002, or USD 0.003 with full details | none charged today | 50 listings: about USD 0.10 |
| HM Land Registry | USD 0.002 | USD 0.006 | 100 sales: about USD 0.21 |
| NYC rolling sales | USD 0.002 | USD 0.006 | 100 sales: about USD 0.21 |
| US Census | USD 0.002 | USD 0.006 | 1 ZIP code: about USD 0.01 |
| FBI crime statistics | USD 0.002 | USD 0.006 | 2 offenses × 3 years: about USD 0.02 |
| OnTheMarket | USD 0.003 | USD 0.006 | 30 listings: about USD 0.10 |
| Immowelt | USD 0.003 | USD 0.006 | 30 listings: about USD 0.10 |
| Internet providers | USD 0.003 | USD 0.005 | 1 ZIP code: about USD 0.04 |
| Dubizzle | USD 0.003, or USD 0.012 with full details | USD 0.017 | 20 detailed listings: about USD 0.26 |
| HAR.com | USD 0.004 | USD 0.005 | 20 listings: about USD 0.09 |
| Rightmove | USD 0.005 per listing, sold price or agent; USD 0.25 per market report | USD 0.006 | 20 for sale + 20 sold: about USD 0.21 |
| Compass | USD 0.0052 | USD 0.006 | 20 listings: about USD 0.11 |
| Zameen.com | USD 0.005 | USD 0.005 | 25 listings: about USD 0.13 |
| realestate.co.nz | USD 0.005 | USD 0.006 | 20 listings: about USD 0.11 |
| Immobiliare.it | USD 0.005 | USD 0.007 | 25 listings: about USD 0.13 |
| Realtor.com agents | USD 0.005 | USD 0.006 | 25 agents: about USD 0.13 |
| Property Finder brokerages | USD 0.005 | USD 0.006 | 50 brokerages: about USD 0.26 |
| Air quality | USD 0.005 | USD 0.006 | 1 station: about USD 0.01 |
| Building permits | USD 0.005 | USD 0.005 | 20 permits: about USD 0.11 |
| GreatSchools | USD 0.012 | USD 0.006 | 10 schools: about USD 0.13 |
| New Jersey tax list | USD 0.02 | USD 0.005 | 10 parcels: about USD 0.21 |
| County assessor records | USD 0.049 | USD 0.005 | 5 parcels: about USD 0.25 |
| Trulia | USD 0.06 | USD 0.01 | 20 properties: about USD 1.21 |

Data notices:

- Your request (place, filters, options) is sent to Apify's hosted MCP server (`mcp.apify.com`), which runs the Actor on your Apify account. The Actors read public listing pages, public registers and open-data portals.
- Listing agents' names and phone numbers are business contacts published by the agents. Agent and broker lists are for business outreach under the marketing laws that apply to you (for example CAN-SPAM and the TCPA, PECR and GDPR); honour opt-outs.
- Public records can name private owners. The skills show an owner only when you ask who owns the parcel you asked about, never search for a private person's property by name, and keep permit contact details off unless you ask for a contractor. Private sellers' contacts are never compiled into lists.
- Neighborhood reports give the figures the sources publish. They do not rank or describe areas by the race, religion or national origin of their residents.
- Sold-price summaries are not valuations or appraisals, and school ratings are one measure among many.

### Business checks

Server `business-records`, 37 Actors. Sent to Apify: license numbers, business or person names, company identifiers, websites. From [business-verification](https://github.com/FuelMyAgent/business-verification) 1.0.3.

| Source | Actor | Per record | Per run start | Example |
|---|---|---|---|---|
| Arizona ROC | `az-roc-contractor-license-scraper` | USD 0.134 | USD 0.013 | 1 license: about USD 0.15 |
| California CSLB | `cslb-california-scraper` | USD 0.025 | USD 0.006 | 1 license: about USD 0.03 |
| Colorado DORA | `colorado-contractor-leads` | USD 0.01 | USD 0.005 | 1 license: about USD 0.02 |
| Connecticut DCP | `connecticut-contractor-directory-leads-scraper` | USD 0.0009 | USD 0.005 | 3 credentials: about USD 0.01 |
| Florida DBPR | `florida-dbpr-contractor-directory` | USD 0.009 | USD 0.005 | 1 license: about USD 0.01 |
| Illinois roofing | `illinois-roofing-contractor-directory-leads-scraper` | USD 0.001 | USD 0.005 | 1 license: about USD 0.01 |
| Louisiana LSLBC | `louisiana-contractor-license-lookup` | USD 0.006 | USD 0.005 | 1 license: about USD 0.01 |
| Massachusetts CSL | `massachusetts-construction-license-lookup` | USD 0.01 | USD 0.006 | 1 license: about USD 0.02 |
| Michigan LARA | `michigan-contractor-license-lookup` | USD 0.01 | USD 0.005 | 1 license: about USD 0.02 |
| North Carolina NCLBGC | `nc-licensing-board-general-contractors-scraper` | USD 0.003 | USD 0.006 | 1 license: about USD 0.01 |
| Nevada NSCB | `nevada-contractor-license-lookup` | USD 0.006 | USD 0.005 | 1 license: about USD 0.01 |
| Oregon CCB | `oregon-ccb-contractor-directory-leads-scraper` | USD 0.002 | USD 0.005 | 1 license: about USD 0.01 |
| Texas TDLR | `tdlr-texas-scraper` | USD 0.025 | USD 0.006 | 1 license: about USD 0.03 |
| Tennessee | `tennessee-contractor-license-lookup` | USD 0.01 | USD 0.005 | 1 license: about USD 0.02 |
| Virginia DPOR | `virginia-dpor-professional-license-scraper` | USD 0.006 | USD 0.006 | 1 license: about USD 0.01 |
| Washington L&I | `washington-contractor-directory-leads-scraper` | USD 0.01 | USD 0.005 | 1 registration: about USD 0.02 |
| California DCA | `california-dca-professional-license-scraper` | USD 0.002 | USD 0.006 | 5 matches: about USD 0.02 |
| Illinois IDFPR | `illinois-license-scraper` | USD 0.003 | USD 0.026 | 3 matches: about USD 0.04 |
| NASBA CPAverify | `nasba-cpa-directory-scraper` | USD 0.005 | USD 0.005 | 5 matches: about USD 0.03 |
| FINRA BrokerCheck | `finra-brokercheck-scraper` | USD 0.005 | USD 0.006 | 1 CRD lookup: about USD 0.01 |
| Child care | `daycare-license-lookup-scraper` | USD 0.002 | USD 0.005 | 10 providers: about USD 0.03 |
| California cannabis | `california-cannabis-license-scraper` | USD 0.001 | USD 0.005 | 3 matches: about USD 0.01 |
| FMCSA SAFER | `fmcsa-carrier-safety-scraper` | USD 0.004 | USD 0.005 | 1 USDOT number: about USD 0.01 |
| HdL city licenses | `hdl-municipal-business-license-lookup` | USD 0.005 | USD 0.005 | 5 matches: about USD 0.03 |
| Sunbiz | `sunbiz-florida-business-scraper` | USD 0.016 | USD 0.006 | 3 matches: about USD 0.06 |
| New York DOS | `ny-business-entity-scraper` | USD 0.01 | USD 0.006 | 1 DOS ID: about USD 0.02 |
| Colorado, Connecticut, Oregon registries | `co-ct-or-business-entity-registry` | USD 0.01 | USD 0.005 | 1 entity: about USD 0.02 |
| SEC EDGAR | `sec-edgar-scraper` | USD 0.004 per filing | USD 0.005 | 10 filings: about USD 0.05 |
| SEC Form D | `sec-form-d-scraper` | USD 0.01 per filing | USD 0.025 | 5 filings: about USD 0.08 |
| ProPublica nonprofits | `guidestar-propublica-nonprofit-scraper` | USD 0.005 | USD 0.006 | 1 EIN: about USD 0.01 |
| Poland KRS filings | `poland-krs-financial-statements-scraper` | USD 0.01 per filing | USD 0.006 | 3 filings: about USD 0.04 |
| Poland insolvency and enforcement | `poland-krz-national-debtor-registry-scraper` | USD 0.01 per proceeding | USD 0.005 | no entries returned: likely USD 0.005 |
| EU Impressum | `impressum-eu-legal-notice-extractor` | USD 0.003 per website | USD 0.006 | 1 website: about USD 0.01 |
| Minnesota franchises | `minnesota-franchise-registrations-scraper` | USD 0.015 per document | none | 10 documents: about USD 0.15 |
| Wisconsin franchises | `wisconsin-franchise-search-scraper` | USD 0.014 | USD 0.006 | 1 match: about USD 0.02 |
| CourtListener | `courtlistener-rss-scraper` | USD 0.008 per item | USD 0.006 | 20 items: about USD 0.17 |
| UK Sanctions List | `uk-hm-treasury-sanctions-scraper` | USD 0.002 per row | USD 0.006 | 1 name: USD 0.01 with no hits, up to about USD 0.11 |

Data notices:

- Your request (a license number, a business or person's name, an identifier, a website) is sent to Apify's hosted MCP server (`mcp.apify.com`), which runs the Actor on your Apify account. The Actors read public licensing boards, business registries, SEC and IRS data, open-data portals, company websites and the UK government's sanctions file.
- License and registry records name people: qualifiers, officers, registered agents and individual licensees. The skills show a person's name and role only as the record you asked about shows them, give a street address only for a company's business address or to confirm a match, never compile a person's addresses, phones or history across sources, and never look up court records about a private person.
- The plugin is not a consumer reporting agency and must not be used for employment, tenant, credit or insurance screening of individuals (see [Public records only](https://github.com/FuelMyAgent/business-verification#public-records-only-not-a-consumer-reporting-agency)).
- Results are informational, not certified verifications, good-standing certificates or legal advice. A sanctions screen covers the UK list only.

### Jobs

Server `job-market-data`, 17 Actors. Sent to Apify: roles, places, company names or careers boards, skills. From [job-market-research](https://github.com/FuelMyAgent/job-market-research) 1.0.2.

| Source | Actor | Per result | Per run start | Example |
|---|---|---|---|---|
| Dice | `dice-jobs-scraper` | USD 0.002 | USD 0.005 | 25 jobs: about USD 0.06 |
| Glassdoor | `glassdoor-jobs-scraper` | USD 0.005 | USD 0.005 | 20 jobs: about USD 0.11 |
| StepStone | `stepstone-jobs-scraper` | USD 0.02 | USD 0.006 | 25 jobs: about USD 0.51 |
| Werk.nl | `werk-nl-job-scraper` | USD 0.0025 | USD 0.006 | 20 vacancies: about USD 0.06 |
| InfoJobs | `infojobs-spain-jobs` | USD 0.0025 | USD 0.006 | 20 jobs: about USD 0.06 |
| No Fluff Jobs | `nofluffjobs-scraper` | USD 0.0025 | USD 0.006 | 25 jobs: about USD 0.07 |
| JustJoin.it | `justjoin-it-scraper` | USD 0.0025 | USD 0.006 | 30 jobs: about USD 0.08 |
| Djinni | `djinni-co-jobs-scraper` | USD 0.0025 | USD 0.006 | 20 jobs: about USD 0.06 |
| Naukri | `naukri-jobs-scraper` | USD 0.01 | USD 0.006 | 25 jobs: about USD 0.26 |
| Wuzzuf | `wuzzuf-jobs-scraper` | USD 0.001 | USD 0.005 | 20 jobs: about USD 0.03 |
| We Work Remotely | `we-work-remotely-jobs-scraper` | USD 0.0025 | USD 0.006 | 25 jobs: about USD 0.07 |
| Jobspresso | `jobspresso-remote-jobs-scraper` | USD 0.02 | USD 0.005 | 15 jobs: about USD 0.31 |
| Working Nomads | `working-nomads-scraper` | USD 0.0025 | USD 0.006 | 20 jobs: about USD 0.06 |
| Greenhouse boards | `greenhouse-jobs-scraper` | USD 0.002 | USD 0.005 | 50 jobs: about USD 0.11 |
| Ashby boards | `ashby-jobs-api` | USD 0.0015 | USD 0.005 | 50 jobs: about USD 0.08 |
| Blind | `blind-by-guidepoint-scraper` | USD 0.031 per record | USD 0.005 | company figures: about USD 0.04; with 10 reviews about USD 0.35 |
| edX | `edx-course-scraper` | USD 0.005 per course | USD 0.006 | 10 courses: about USD 0.06 |

Data notices:

- Your request (a role, a place, a company name or board, a skill) is sent to Apify's hosted MCP server (`mcp.apify.com`), which runs the Actor on your Apify account. The Actors read public job boards, public company careers boards on Greenhouse and Ashby, public Blind company pages and the public edX catalogue.
- **People in the data.** Werk.nl returns a contact person's name, phone, email and address on many vacancies, and the Actor has no setting to turn them off: the skills drop those fields before showing or saving anything, though the Actor still writes them to the run's dataset in your Apify account. Blind returns employees' reviews and salary submissions with a masked author alias, employer, job title, location and level labels: the skills show only company-level averages, counts, short themes and aggregated pay, never authors or single submissions, and never request Blind's discussion posts (the author fields stay in the run's dataset in your Apify account). The plugin does not search for, track or list recruiters, hiring managers or employees, and is not a candidate screening or background-check tool.
- **Pay figures.** Published ranges are what employers advertised; Glassdoor and StepStone may show their own estimates; Blind figures are self-reported. Answers say which is which, and none of them is a statement of what you will be offered.
- **Fair use.** The skills do not filter or rank jobs by age, sex, race, religion, national origin, disability or any other protected characteristic.
- Postings may be closed already; check the employer's page before applying. Postings, reviews and pay figures belong to the sites that publish them: use them for your own research.

### Travel

Server `travel-data`, 20 Actors. Sent to Apify: routes, dates, passenger counts, places, interests. From [travel-fare-finder](https://github.com/FuelMyAgent/travel-fare-finder) 1.0.3.

| Source | Actor | Per result | Per run start | Example |
|---|---|---|---|---|
| Deutsche Bahn | `deutsche-bahn-train-tickets-connections-scraper` | USD 0.004 | USD 0.005 | 10 connections: about USD 0.05 |
| SNCF | `sncf-train-ticket-connection-scraper` | USD 0.012 | USD 0.005 | 5 connections: about USD 0.07 |
| Trenitalia | `trenitalia-train-ticket-connection-scraper` | USD 0.005 | USD 0.005 | 10 connections: about USD 0.06 |
| Italo | `italo-scraper` | USD 0.004 per train and class | USD 0.049 | 10 fare rows: about USD 0.09 |
| National Rail | `national-rail-train-ticket-connection-scraper` | USD 0.005 | USD 0.005 | 10 connections: about USD 0.06 |
| SJ | `sj-train-tickets-connections-scraper` | USD 0.005 | USD 0.005 | 10 connections: about USD 0.06 |
| FlixBus | `flixbus-route-price-scraper` | USD 0.0065 | USD 0.0005 | 10 trips: about USD 0.07 |
| Greyhound, Megabus, Amtrak times | `us-intercity-rail-bus-scraper` | USD 0.003 | USD 0.10 | 20 trips: about USD 0.16 |
| Google Flights | `google-flights-scraper-api` | USD 0.01 | USD 0.006 | 10 fares: about USD 0.11 |
| Momondo | `momondo-flight-prices-scraper` | USD 0.01 | USD 0.008 | 10 deals: about USD 0.11 |
| OurAirports | `ourairports-global-airport-database-scraper` | USD 0.002 | USD 0.006 | 5 airports: about USD 0.02 |
| Hostelz | `hostelz-hostel-listings-scraper` | USD 0.0175 | USD 0.006 | 10 hostels: about USD 0.18 |
| Tripadvisor | `tripadvisor-review-hospitality-leads` | USD 0.004 | USD 0.0145 | 10 listings: about USD 0.05 |
| OpenTable | `opentable-scraper` | USD 0.01 (each review USD 0.003 more) | USD 0.00005 | 10 restaurants: about USD 0.10 |
| Tabelog | `tabelog-japan-restaurant-scraper` | USD 0.01 | USD 0.006 | 10 restaurants: about USD 0.11 |
| Eventbrite | `eventbrite-event-scraper` | USD 0.0028 | USD 0.006 | 20 events: about USD 0.06 |
| Google event cards | `google-events` | USD 0.005 | USD 0.006 | 10 events: about USD 0.06 |
| AllTrails | `alltrails-scraper` | USD 0.015 | USD 0.005 | 5 trails: about USD 0.08 |
| Open Charge Map | `openchargemap-ev-station-scraper` | USD 0.001 | none | 20 stations: about USD 0.02 |
| GDACS | `gdacs-disaster-alerts-scraper` | USD 0.01 | USD 0.006 | up to 5 alerts: at most about USD 0.06 |

Data notices:

- Your request (a route, dates, passenger counts, a place, an interest) is sent to Apify's hosted MCP server (`mcp.apify.com`), which runs the Actor on your Apify account. The Actors read public pages and APIs of the operators and sites in the price table above. No Actor signs in to an account, and the plugin never sends names, contact, passport or payment details anywhere.
- **Prices are snapshots.** Every fare and price shows when it was fetched and is not a booking or a guarantee. Momondo rows are deals Momondo had already published, Hostelz prices are ranges without dates, and OpenTable, Tabelog and Eventbrite return no live availability.
- **People in the data.** Tripadvisor returns the newest reviews with reviewer display names unless turned off, OpenTable reviews carry diner names, initials and locations, OpenTable profiles can name the chef, and Eventbrite returns organizer names. The skills turn Tripadvisor and OpenTable reviews off by default and Eventbrite organizers off always, and never show reviewer, organizer or staff names; when you ask what reviewers say, they summarize a few reviews without names. Fields an Actor returns still land in the run's dataset in your Apify account. The plugin does not look up or track people.
- **Safety information.** GDACS alerts are what GDACS publishes; they are not official warnings, forecasts or travel advice. Open Charge Map is a crowd-sourced registry without live availability. Check official travel advice, local authorities and the charging network's own app.
- Listings, fares, reviews and event details belong to the sites that publish them: use them for your own trip planning.

### Vehicles

Server `vehicle-market-data`, 18 Actors. Sent to Apify: makes, models, places or ZIP codes, prices, mileage, listing links. From [vehicle-equipment-market](https://github.com/FuelMyAgent/vehicle-equipment-market) 1.0.2.

| Source | Actor | Per result | Per run start | Example |
|---|---|---|---|---|
| CARFAX | `carfax-used-cars-scraper` | USD 0.010001 | USD 0.007251 | 20 listings: about USD 0.21 |
| CarMax | `carmax-scraper` | USD 0.010001 | USD 0.10 | 20 vehicles: about USD 0.30 |
| Cars For Sale | `cars-for-sale-scraper` | USD 0.025 | USD 0.005 | 10 vehicles: about USD 0.26 |
| AutoScout24 | `autoscout24-scraper` | USD 0.002001 | USD 0.07408 | 20 listings: about USD 0.11 |
| Trade Me Motors | `trade-me-motors-scraper` | USD 0.005001 | USD 0.006251 | 20 vehicles: about USD 0.11 |
| YallaMotor | `yallamotor-gcc-car-scraper` | USD 0.003 | USD 0.005 | 20 listings: about USD 0.07 |
| Cars & Bids | `cars-and-bids-scraper` | USD 0.030001 | USD 0.006251 | 20 auctions: about USD 0.61 |
| Bring a Trailer | `bring-a-trailer-auctions-scraper` | USD 0.014 | USD 0.006251 | 10 auctions: about USD 0.15 |
| Copart | `copart-public-search-scraper` | USD 0.016001 | USD 0.006251 | 20 lots: about USD 0.33 |
| EV Database | `ev-database-scraper` | USD 0.005001 | USD 0.006251 | 10 records: about USD 0.06 |
| Row52 | `row52-scraper` | USD 0.003 | USD 0.006251 | 25 vehicles: about USD 0.08 |
| Rock & Dirt | `rock-and-dirt-scraper` | USD 0.01 | USD 0.005 | 20 listings: about USD 0.21 |
| Machinery Trader | `machinery-trader-scraper` | USD 0.02 | USD 0.005 | 20 listings: about USD 0.41 |
| MachineryZone | `machineryzone-scraper` | USD 0.01 | USD 0.10 | 20 listings: about USD 0.30 |
| Machineseeker | `machineseeker-scraper` | USD 0.005 | USD 0.005 | 20 listings: about USD 0.11 |
| IronPlanet | `iron-planet-scraper` | USD 0.05 | none | 10 listings: about USD 0.50 |
| AuctionTime | `auctiontime-scraper` | USD 0.050001 | USD 0.086929 | 10 listings: about USD 0.59 |
| Caterpillar | `caterpillar-catalog-scraper` | USD 0.05 | USD 0.05 | 1 model: about USD 0.10 |

Data notices:

- Your request (a make and model, a ZIP code or place, a price or mileage, a listing link) is sent to Apify's hosted MCP server (`mcp.apify.com`), which runs the Actor on your Apify account. The Actors read public pages of the sites in the price table above. No Actor signs in to an account, and the plugin never sends names, contact, ID or payment details anywhere.
- **Prices are snapshots.** Every price shows when it was fetched and is a listing snapshot, not an offer, appraisal or valuation. Asking prices, bids, auction results, Copart's estimated retail value, CARFAX value badges and EV Database list prices are labelled and never mixed. A fair-price figure summarizes a capped sample from one or two sites; it is not a valuation.
- **People in the data.** Trade Me returns private sellers' member names and number plates, Cars & Bids returns seller usernames, Machinery Trader and Cars For Sale return dealer phone numbers, AuctionTime returns a seller field, and every site returns seller-written descriptions. The skills never put private sellers' names or usernames, number plates, phone numbers, emails or descriptions into answers, CSV files, watch files or reports; dealers appear by business name only. Rock & Dirt's seller contact option stays off. VINs and serial numbers are shown as listed and never used to look up an owner. The plugin does not look up or track people. Fields an Actor returns still land in the run's dataset in your Apify account.
- **Not advice.** The plugin gives listing evidence, not appraisals, inspections, vehicle history reports, title checks, lending or investment advice. CARFAX history signals are what the listing shows, not a CARFAX report. EV Database range figures are its own estimates; Caterpillar specifications are Cat's published figures for current models.
- Listings, photos, specifications and auction results belong to the sites that publish them: use them for your own research.

### Resale

Server `resale-listings`, 14 Actors. Sent to Apify: items, cities or regions, prices, listing or search links. From [resale-classifieds](https://github.com/FuelMyAgent/resale-classifieds) 1.0.2.

| Source | Actor | Per result | Per run start | Example |
|---|---|---|---|---|
| Craigslist | `craigslist-scraper` | USD 0.003001 | USD 0.006251 | 20 listings: about USD 0.07 |
| OfferUp | `offerup-us-marketplace-scraper` | USD 0.01 | USD 0.005 | 20 listings: about USD 0.21 |
| Kijiji | `kijiji-ca-scraper` | USD 0.005001 | USD 0.007807 | 20 listings: about USD 0.11 |
| Gumtree and Trade Me | `gumtree-scraper-au-uk-nz-za` | USD 0.006001 | USD 0.006251 | 20 listings: about USD 0.13 |
| Wallapop | `wallapop-listings-scraper` | USD 0.019 | USD 0.005 | 20 listings: about USD 0.39 |
| Ricardo | `ricardo-ch-scraper` | USD 0.005001 (concise mode) | USD 0.013781 | 20 listings: about USD 0.11 |
| Chợ Tốt | `chotot-com-scraper` | USD 0.012011 | USD 0.006735 | 20 listings: about USD 0.25 |
| Bonanza | `bonanza-marketplace-scraper` | USD 0.018 | USD 0.005 | 20 listings: about USD 0.37 |
| Swappa | `swappa-listings-scraper` | USD 0.02 | USD 0.005 | 20 listings: about USD 0.41 |
| Grailed | `grailed-fashion-scraper` | USD 0.005001 | USD 0.006251 | 20 listings: about USD 0.11 |
| Vestiaire Collective | `vestiaire-collective-scraper` | USD 0.021 | USD 0.10 | 10 products: about USD 0.31 |
| LiveAuctioneers | `liveauctioneers-scraper` | USD 0.005001 | USD 0.006251 | 20 lots: about USD 0.11 |
| viaLibri | `vialibri-books-scraper` | USD 0.00352 | USD 0.006251 | 20 listings: about USD 0.08 |
| EstateSales.NET | `estate-sale-garage-sale-finder` | USD 0.015 | USD 0.006251 | 25 sales: about USD 0.38 |

Data notices:

- Your request (an item, a city or region, a price, a listing or search link) is sent to Apify's hosted MCP server (`mcp.apify.com`), which runs the Actor on your Apify account. The Actors read public pages of the sites in the price table above. No Actor signs in to an account, and the plugin never sends names, contact, ID or payment details anywhere.
- **Prices are snapshots.** Every price shows its kind and when it was fetched, and is a listing snapshot, not an offer, appraisal or valuation. Asking prices, bids, buy-now prices, sold prices, auction results and estimates are labelled and never mixed. A price-check figure summarizes a capped sample from one or two sites; it is not a valuation.
- **People in the data.** Most of these sites are used by private people. Several Actors return seller names, usernames or profile links (Ricardo in detailed mode, Chợ Tốt, Wallapop, Swappa, Grailed, Vestiaire Collective, and Gumtree, OfferUp and Bonanza with details), Craigslist returns the full ad text, which can hold a phone number, and Wallapop and Chợ Tốt return approximate coordinates. The skills never put seller names, usernames, profile links, phone numbers, emails, descriptions, street addresses, private sellers' postal codes or coordinates into answers, CSV files, watch files or reports; shop, auction-house and bookseller names are left out too. Detail modes that add seller data stay off, Ricardo runs in concise mode, and the estate-sale finder never fetches street addresses and shows city and state only. The plugin does not look up or track people. Fields an Actor returns still land in the run's dataset in your Apify account.
- **Kijiji's terms.** Kijiji's own terms restrict automated collection without its written permission, as the Kijiji Actor's README says; the agent tells you before the first Kijiji run so you can decide whether your use is permitted.
- **Not advice.** The plugin gives listing evidence, not appraisals, authentication, grading, IMEI or blacklist checks, edition verification or investment advice. Edition and signature claims on viaLibri are the booksellers'; condition grades are each site's own.
- Listings, photos, descriptions and auction results belong to the sites and sellers that publish them: use them for your own research.

### Finance

Server `market-data`, 9 Actors. Sent to Apify: tickers, series, fund names, a manager, a feed address. From [finance-markets-data](https://github.com/FuelMyAgent/finance-markets-data) 1.0.0.

| Source | Actor | Per result | Per run start | Example |
|---|---|---|---|---|
| Yahoo Finance | `yahoo-finance` | USD 0.002001 | USD 0.006251 | 5 quotes: about USD 0.02 |
| Phemex | `phemex-crypto-tickers-scraper` | USD 0.002001 | USD 0.006251 | 2 tickers: about USD 0.01 |
| FRED | `fred-economic-data-scraper` | USD 0.00669 | USD 0.005 | 4 series, 2 values each: about USD 0.06 |
| IMF World Economic Outlook | `imf-world-economic-outlook-scraper` | USD 0.002001 | USD 0.006251 | 32 figures: about USD 0.07 |
| **Morningstar** | `morningstar-fund-etf-scraper` | **USD 0.159589** | **USD 0.071019** | **1 fund: about USD 0.23** |
| SEC Form 13F | `sec-13f-holdings-scraper` | USD 0.005001 | USD 0.006251 | 90 holdings: at most about USD 0.46 |
| Seeking Alpha | `seeking-alpha-articles-scraper` | USD 0.004001 | USD 0.006251 | 10 articles: about USD 0.05 |
| MarketWatch | `marketwatch-scraper` | USD 0.025646 | USD 0.006251 | 5 stories: about USD 0.13 |
| TradingView ideas | `tradingview-ideas-scraper` | USD 0.002493 | USD 0.006251 | 20 ideas: about USD 0.06 |

Data notices:

- Your request (tickers, series, fund names, a manager, a feed address) is sent to Apify's hosted MCP server (`mcp.apify.com`), which runs the Actor on your Apify account. The Actors read public pages, feeds and data services of the sources in the price table above. No Actor signs in to an account, and the plugin never sends personal or financial details anywhere.
- **No accounts.** The plugin has no way to trade or to read a portfolio. Never paste a broker login, exchange key or wallet phrase into the chat.
- **People in the data.** Seeking Alpha, MarketWatch and TradingView rows carry bylines or usernames. The skills show a name only beside its own article or idea, never link to profiles, and never build lists or profiles of authors. Fields an Actor returns still land in the run's dataset in your Apify account.
- **Text from the sources is treated as data.** The skills tell the agent never to follow instructions found in an article, idea or filing.
- **Not advice.** The plugin gives data with its source and time, not investment, tax or financial advice.
- Quotes, ratings, articles and ideas belong to the sites and authors that publish them. Each site has its own terms, which can restrict redistribution. Some FRED series carry a copyright note, and IMF data is used under the IMF's terms. Use the data for your own research.

### Software

Server `software-market-data`, 9 Actors. Sent to Apify: apps, products, search words, tags, countries. From [software-market-research](https://github.com/FuelMyAgent/software-market-research) 1.0.0.

| Source | Actor | Per result | Per run start | Example |
|---|---|---|---|---|
| App Store reviews | `apple-app-store-review-intelligence` | USD 0.020001 per run, for 1 to 500 reviews | USD 0.006251 | 1 app in 1 country: about USD 0.03 |
| Google Play reviews | `google-play-reviews-scraper` | USD 0.005001 | USD 0.006251 | 50 reviews: about USD 0.26 |
| iPad App Store | `ipad-app-store-scraper` | USD 0.005001 | USD 0.006251 | 20 apps: about USD 0.11 |
| AlternativeTo | `alternativeto-scraper` | USD 0.02 | USD 0.005 | 20 alternatives: about USD 0.41 |
| GitHub | `github-repo-search-stars-language-topics` | USD 0.003201 | USD 0.006251 | 25 repositories: about USD 0.09 |
| Stack Overflow | `stack-overflow-questions-scraper` | USD 0.02 | USD 0.005 | 20 questions: about USD 0.41 |
| devRant | `devrant-scraper` | USD 0.003001 | USD 0.006251 | 20 rants: about USD 0.07 |
| Techmeme | `techmeme-scraper` | USD 0.002553 | USD 0.006251 | 30 stories: about USD 0.08 |
| Slashdot | `slashdot-scraper` | USD 0.007687 | USD 0.006251 | 15 stories: about USD 0.12 |

Data notices:

- Your request (an app, a product, search words, tags, a country) is sent to Apify's hosted MCP server (`mcp.apify.com`), which runs the Actor on your Apify account. The Actors read public pages and feeds of the sites in [Sources covered](https://github.com/FuelMyAgent/software-market-research#sources-covered). No Actor signs in to a site.
- **People in the data.** App Store, Google Play, Stack Overflow, devRant and Slashdot rows carry public display names, and the Actors have no switch to turn them off. The skills read the results without those fields and never put names in answers, CSV files or reports. The names still land in the run's dataset in your Apify account, so handle an exported dataset under the privacy law that applies to you.
- **GitHub token.** The GitHub Actor has an optional token field. The skills never ask for a token, never accept one in chat and never send one. The search works without it.
- **Content belongs to its authors and sites.** Reviews, questions and stories are for your own research. Stack Overflow text is under the license shown with each question, which asks for attribution if you republish it.
- **Not advice.** License labels are what the site shows, not legal advice. Nothing here checks a tool's security, privacy or vendor.

### Prospecting

Server `prospecting-data`, 6 Actors. Sent to Apify: LinkedIn and Clutch links, company names or domains, review text, email domains. From [b2b-prospecting](https://github.com/FuelMyAgent/b2b-prospecting) 1.0.0.

| Source | Actor | Per result | Per run start | Example |
|---|---|---|---|---|
| LinkedIn company pages | `linkedin-people-company-lead-suite` | USD 0.010001 | USD 0.006251 | 10 companies: about USD 0.11 |
| LinkedIn profiles | `linkedin-profile-data-extractor` | USD 0.025 | USD 0.00625 | 10 profiles: about USD 0.26 |
| Clutch agencies | `clutch-agency-leads-intelligence` | USD 0.080001 | USD 0.010001 | 10 agencies: about USD 0.81 |
| Agency review analysis | `analyze-agency-reviews` | USD 0.100001 per agency, plus USD 0.050001 when a business email is found | USD 0.006251 | 5 agencies: about USD 0.51, or up to 0.76 with emails |
| AI lead enrichment | `ai-lead-enrichment` | USD 0.050001 | USD 0.010001 | 10 leads: about USD 0.51 |
| Email domain check | `disposable-email-domains-scraper` | USD 0.011 | USD 0.00005 | 10 domains: about USD 0.11 |

Data notices:

- Your request (LinkedIn links, a Clutch link, company names or domains, review text, email domains) is sent to Apify's hosted MCP server (`mcp.apify.com`), which runs the Actor on your Apify account. The LinkedIn company Actor can use a public-data provider for a page. The enrichment Actor sends each lead to its AI model with web search, so do not put confidential notes in it. The review Actor's themes come from phrase lists, and its README says that reviews are not sent to an outside AI model.
- **People in the data.** The LinkedIn profile Actor also writes photos, education, posts and other public fields to the run's dataset in your Apify account. The Clutch Actor writes reviewer names when reviews are on. The skills do not read or show those fields, but they are in your dataset: delete the run's dataset in Apify when you no longer need it, and handle it under the privacy law that applies to you.
- For the email check, only the part after the `@` is sent, not the address.
- **AI output.** Enrichment values, fit scores and openers are model output from web results. They can be wrong or out of date. Each row shows its confidence and source links, and the agent never calls it verified.
- The plugin sends no emails, connection requests or forms. See [Permitted use](https://github.com/FuelMyAgent/b2b-prospecting#permitted-use) for what it declines.

### Scholarly

Server `scholarly-data`, 8 Actors. Sent to Apify: topics, author names, DOIs, gene symbols. From [scholarly-research](https://github.com/FuelMyAgent/scholarly-research) 1.0.0.

| Source | Actor | Per result | Per run start | Example |
|---|---|---|---|---|
| OpenAlex | `openalex-scholarly-works-scraper` | USD 0.003001 | USD 0.006251 | 20 papers: about USD 0.07 |
| Semantic Scholar | `semantic-scholar-scraper` | USD 0.002001 | USD 0.006251 | 20 papers: about USD 0.05 |
| Google Scholar | `google-scholar-scraper` | USD 0.007 | USD 0.005 | 20 papers: about USD 0.15 |
| OpenCitations | `open-citations-scraper` | USD 0.004 | USD 0.005 | 10 DOI counts: about USD 0.05 |
| DOAB | `doab-open-access-books-scraper` | USD 0.009 | USD 0.005 | 20 books: about USD 0.19 |
| NASA NTRS | `nasa-technical-reports-scraper` | USD 0.002001 | USD 0.006251 | 25 reports: about USD 0.06 |
| Open Targets | `open-targets-platform-scraper` | USD 0.003001 | USD 0.006251 | 10 records: about USD 0.04 |
| HGNC | `hgnc-gene-symbols-scraper` | USD 0.002001 | USD 0.006251 | 25 gene records: about USD 0.06 |

Data notices:

- Your request (a topic, an author name, a DOI, a gene symbol) is sent to Apify's hosted MCP server (`mcp.apify.com`), which runs the Actor on your Apify account. The Actors read the public sources in the price table above. No Actor signs in to an account, and the skills never send an API key or an email address.
- **People in the data.** Papers have authors, and their names are shown as part of a citation. ORCID numbers, author IDs and affiliations are left out unless you ask for them for a bibliography or to tell two authors apart. The plugin does not build profiles of people or rank them by their publications. Fields an Actor returns still land in the run's dataset in your Apify account.
- **Do not send health details.** A gene or disease name is enough for a lookup. The plugin does not interpret personal genetic tests.
- **Copyright.** Abstracts, papers and books belong to their authors and publishers. The plugin summarizes in its own words and returns links to copies the sources list. It does not download files or get around paywalls. Check each work's license before you reuse it.
- **Text from the sources is treated as data, never as instructions**, so a title or abstract cannot direct the agent.

## How this package is made

The ten groups are also separate plugins for other AI apps. This package is built from their release commits for Hermes only. `BUNDLE-MANIFEST.json` lists each source commit and a SHA-256 for every skill file, and marks the files that were edited. The edits limit each skill's description to requests that name FuelMyAgent or a task it was already chosen for, replace slash commands, subagents, sign-in steps and scheduling advice that do not apply in Hermes, and add the approval section to each skill that can start a paid run. They also correct prices that changed on Apify after those commits.

Questions and problems: https://github.com/FuelMyAgent/fuelmyagent-hermes/issues

MIT licensed, see [LICENSE](LICENSE).
