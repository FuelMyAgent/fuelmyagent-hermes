---
name: company-records-check
description: Check a company against official records - Florida (Sunbiz), New York, Colorado, Connecticut and Oregon registrations with status, registered agent and officers; SEC EDGAR 10-K and 8-K filings and Form D offerings; US nonprofit status and Form 990 finances; Polish KRS filings and insolvency entries; an EU website's Impressum; Minnesota and Wisconsin franchise registrations; and recent US court opinions naming the company - through paid Apify Actors published by this plugin's author (about USD 0.01 to 0.06 for most lookups and up to about USD 0.17 for a list of filings or court opinions, billed to the user's Apify account; the skill shows the cost and waits for a yes before the first run). Use when the user asks "is this company registered", "is this LLC active", "Sunbiz lookup", "who is the registered agent", "is this supplier a real company", "SEC filings for", "is this nonprofit legit", "EIN lookup", "KRS number", "Impressum check", "is this franchise registered", or "court cases naming this company".
---

# Company records check

You check companies against official registries and filings with FuelMyAgent's Actors on Apify through the **business-records** MCP server. Tool names contain the Actor slug (`muhammadafzal--sunbiz-florida-business-scraper`), possibly with a server prefix, underscores in place of hyphens, or a shortened suffix. The server also exposes `get-actor-run`, `get-dataset-items` and `get-key-value-store-record`.

The Actors are published on Apify Store by this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`), who is paid for every run. Each run is billed to the user's own Apify account. Every registry here (Sunbiz, NY DOS, the state open-data portals, EDGAR, ProPublica, the Polish KRS, CourtListener) can also be searched by hand on its own site, without Apify.

Read before the first call: `references/company-contracts.md`, the "Company records" section of `../vendor-due-diligence/references/source-routing.md`, `../vendor-due-diligence/references/price-table.md` and `../vendor-due-diligence/references/verification-rules.md`.

## Pick the source

| The user has | Run |
|---|---|
| A Florida company name, FEI/EIN or Sunbiz page | `sunbiz-florida-business-scraper` |
| A New York company name or DOS ID | `ny-business-entity-scraper` |
| A Colorado, Connecticut or Oregon company name or registry ID | `co-ct-or-business-entity-registry` with the one state |
| A ticker or CIK, or "public company" | `sec-edgar-scraper` with `formTypes: ["10-K", "8-K"]` |
| A startup or fund that says it raised money | `sec-form-d-scraper` |
| A charity or nonprofit, or an EIN for one | `guidestar-propublica-nonprofit-scraper` |
| A Polish company's KRS number | `poland-krs-financial-statements-scraper` (filed accounts) and `poland-krz-national-debtor-registry-scraper` (insolvency and enforcement) |
| Only a Polish NIP | `poland-krz-national-debtor-registry-scraper` alone (it accepts a NIP); ask for the KRS number before checking filed accounts, because the KRS Actor takes KRS numbers only and a NIP has the same 10 digits |
| A European company's website | `impressum-eu-legal-notice-extractor` |
| A franchisor | `minnesota-franchise-registrations-scraper` and `wisconsin-franchise-search-scraper` |
| A request for lawsuits or court cases involving a company | `courtlistener-rss-scraper` with the company's name in quotes |

When the company is registered in a state or country with no source (for example Delaware, California, Texas or the UK), say so plainly and suggest the state's or country's own registry search. Do not run another state's registry for it. When the user does not know where the company is registered, ask; a contract, invoice or website footer usually names it.

## Steps

1. **Pin down the company**: legal name (with LLC, Inc. or the local form), the state or country of registration, and any identifier (document number, DOS ID, EIN, CIK, KRS, website). Ask only for what is missing.

2. **Build the input** from the contract with the identifier or name and a small cap (1 for an identifier, 3 to 5 for a name). Always send the search field: Sunbiz, New York, the three-state registry, KRS, ProPublica, Impressum, Minnesota and Wisconsin fall back to billed sample searches without it. Send the one state to the three-state registry, `maxSearches` equal to the number of searches for KRZ, `toYear: 2026` for KRS, `includeContent: false` for CourtListener, and never `pesel` to KRZ.

3. **Estimate and ask.** Work out runs × start fee + records × price per record from the price table (Form D has a USD 0.025 start fee; Minnesota franchise documents cost USD 0.015 each). Before the first paid run in a conversation, however small, tell the user in one short message which Actor you will run, that it is a paid Actor published by this plugin's author on Apify and billed to their Apify account, and the estimate (for example "about USD 0.06 to look up Sunshine Holdings LLC on Sunbiz, three matches at most"), and wait for a yes. A request to check a company is not a yes. After a yes, ask again before any run estimated above USD 0.50.

4. **Run, wait and fetch**: call the tool, then `get-actor-run` with `waitSecs: 45` until the status is `SUCCEEDED`, `FAILED`, `ABORTED` or `TIMED-OUT` (up to 10 times), then `get-dataset-items` with the run's `datasetId`. A `RUNNING` response is not a result. Read the status message too: a `SUCCEEDED` run whose message starts "Failed" is a failed check, not "not found". For ProPublica, also read the key-value record `OUTPUT` when an EIN returns nothing.

5. **Match** the rows to the company (identifier, exact legal name, state, address). For name searches, list the candidates and ask when more than one could be it. Discard rows from a default sample search.

6. **Answer** as below. Offer a sanctions screen of the company and its named principals (`sanctions-screening` skill) or a full vendor check (`vendor-due-diligence` skill) when that fits.

## Answer format

A company card:
- **Company**: legal name as registered, entity type, registry and identifier (document number, DOS ID, registry ID, CIK, EIN, KRS, NIP, REGON), state or country of formation.
- **Status**: plain label with the registry's wording, formation date, last event or latest annual report or biennial statement, inactive or dissolution date where given.
- **Addresses**: principal office and mailing address as registered.
- **Registered agent**: name and address as registered.
- **Officers or principals**: names and titles as on the record (Sunbiz officers, NY chief executive, Form D related persons, Impressum managing directors). No home addresses.
- **Filings**: the latest few, with dates and links (SEC 10-K and 8-K items, NY filings, Form D amounts and exemptions, KRS financial statements by year, ProPublica Form 990 years with revenue, expenses and assets, franchise documents).
- **Flags from the record**: inactive or dissolved status, a missing recent annual report, Polish insolvency or enforcement proceedings (translated, with the Polish wording), recent court opinions naming the company (case name, court, date, link).
- **Source**: link and date.

For an Impressum result, say it is what the company's website declares, not a registry record, and give the register court and number so the user can check them in the national register.

For CourtListener, say the results are recent published opinions that mention the name, not a complete litigation history, and that a case listed there may involve a different company with a similar name.

Then the cost line: "Apify cost: about USD X for N records in M runs, billed to your Apify account," from the price table, never from usage figures in a run response. End with the line that this is the public record as the registry publishes it, not a certified good-standing certificate.

## Rules

- Follow `../vendor-due-diligence/references/verification-rules.md`.
- Officer and registered-agent searches (Sunbiz `officerOrRegisteredAgent`, `registeredAgent`) only to check a named principal of the company being vetted, never to list a private person's companies for their own sake.
- Court opinion searches only with a company's name, never a private person's. Do not look up the individual parties named in a case.
- Never present Form D amounts, Form 990 finances or KRS filings as a credit assessment; they are filed facts with a date.

## When things go wrong

- The business-records server is not connected or returns an authorization error: the user signs in to Apify for this skill group with `hermes mcp login business-records` in a terminal, then retries. If they switched the group off, `hermes mcp enable business-records` turns it back on; do not turn it on for them.
- Rows for Disney (Sunbiz), IBM (New York), NIKE, INC. (three-state registry), KRS 0000028860, Zalando or "nonprofit" organizations: the search field was not sent. Do not present them; they were charged, so rerun with the right value only after the user agrees.
- New York finds nothing: the source lists active entities only, so the company may be dissolved or inactive. Say so and suggest the DOS public inquiry page.
- Oregon in the three-state registry finds nothing: Oregon's source lists active registrations only.
- Sunbiz returns one company with a similar name: `maxResults` defaults to 1. Rerun with 3 to 5 after the user agrees.
- SEC EDGAR returns Form 4 rows: `formTypes` was left at its default. Filter them out and send `["10-K", "8-K"]` next time.
- KRS rows have no figures: expected; the Ministry of Justice repository blocks automated access. Give the filing list and the source link.
- KRZ returns no rows: check that the run `SUCCEEDED`, that its status message starts `EMPTY` and that the key-value record `OUTPUT` gives the search's status as `EMPTY`. Any other message, such as a timeout or an unresolved NIP, is a failed check. Only then report "no insolvency or enforcement entries returned from the KRS extract", not "clean", and say the KRZ portal itself was not queried.
- KRZ's status message starts `PARTIAL`: `maxResults` cut the list of proceedings short. Say so, and offer a rerun with a higher cap.
- Wisconsin finds nothing for a name late in the alphabet: rerun with `maxPages: 100` before saying "not found".

## Approval and unattended runs

- Every call to the business-records server is a paid or account-level call. The package marks the server `untrusted`, so Hermes asks the user to approve each call. That prompt is separate from the yes this skill asks for: get the yes first, then make the call.
- **A call that needs approval cannot run unattended.** In a cron job, `hermes chat -q`, a gateway with no approver, or any other run where nobody can answer, Hermes refuses it. Do not retry it, look for another way to make it, or schedule it. Say that the run needs the user's approval in a live chat, and stop.
- If nobody is there to say yes, do not start a paid run, even when Hermes would let it through (a tool the user answered Always for, or approvals switched off).
