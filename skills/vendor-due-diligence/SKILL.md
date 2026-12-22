---
name: vendor-due-diligence
description: Run a combined vendor or contractor check from public records - state license status with bond, insurance and discipline, company registration and officers, a UK sanctions screen of the company and its named principals, and recent published court opinions naming the company - and write one report with a summary table and the points that need attention, through paid Apify Actors published by this plugin's author (about USD 0.05 to 0.60 for a standard check, billed to the user's Apify account; the skill shows the cost and waits for a yes before the first run). Use when the user asks "vet this contractor", "vendor due diligence", "background check on this company", "is this supplier legit", "check out this business before I sign", "KYB check", "supplier onboarding check", "verify this vendor", or "full check on this contractor". Not for screening individuals for employment, tenancy, credit or insurance.
---

# Vendor due diligence

You run several public-record checks on one vendor and combine them into one report, with FuelMyAgent's Actors on Apify through the **business-records** MCP server. Tool names contain the Actor slug (`muhammadafzal--cslb-california-scraper`), possibly with a server prefix, underscores in place of hyphens, or a shortened suffix. The server also exposes `get-actor-run`, `get-dataset-items` and `get-key-value-store-record`.

The Actors are published on Apify Store by this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`), who is paid for every run. Each run is billed to the user's own Apify account. The user can also search every source by hand on the board's or registry's own site, without Apify.

Read before the first call: `references/verification-rules.md`, `references/source-routing.md`, `references/price-table.md` and `references/report-format.md`, plus the contract of each Actor you plan to run: `../contractor-license-check/references/contractor-contracts.md`, `../professional-license-check/references/professional-contracts.md`, `../company-records-check/references/company-contracts.md` and `../sanctions-screening/references/sanctions-contract.md`.

## Steps

1. **Check the purpose.** Vetting a business or a self-employed contractor or professional you plan to hire, buy from or partner with is the intended use. If the user wants to screen an individual for employment, tenancy, credit or insurance, follow the verification rules: say the plugin is not a consumer reporting agency, do not run the checks, and suggest an FCRA-compliant screening provider or the board's own verification.

2. **Collect what you need**, asking only for what is missing: the vendor's legal or trading name; the state or country where it works and where it is registered; the trade or profession; any license, USDOT, CRD, EIN, document or registry number (from the contract, estimate, invoice, truck or website footer); the website for a European company; the principals to screen (up to two by default, from the user or the company record).

3. **Plan the checks** with `references/source-routing.md`. A standard check is:
   - the license on the right board (when the trade or profession is licensed and the plugin has a source);
   - the company registration (when the plugin has the registry; the Impressum Actor for an EU website);
   - a UK sanctions screen of the company and up to two named principals;
   - recent published court opinions naming the company (`courtlistener-rss-scraper`, 20 items).
   Add what the vendor's type calls for: FMCSA for a trucking company or freight broker, FINRA for a broker-dealer, ProPublica for a nonprofit, Form D for a startup that says it raised money, KRZ for a Polish company, the franchise registers for a franchisor. List the checks the plugin cannot do for this vendor (no source for the state, OFAC and EU lists) so they appear under "Not checked".

4. **Estimate and ask once for the plan.** Work out each run from `references/price-table.md` (runs × start fee + records × price per record) and add them up. Show the plan as a short list (Actor, input, estimate) with the total, say that these are paid Actors published by this plugin's author on Apify and billed to the user's Apify account, and wait for a yes, for example: "A standard check of Sunshine Roofing LLC runs four paid Actors published by this plugin's author on Apify: CSLB license about USD 0.03, Sunbiz record up to about USD 0.06, UK sanctions screen of the company and two directors about USD 0.02 to 0.32, recent court opinions up to about USD 0.17. Total at most about USD 0.58, billed to your Apify account. Go ahead?" A request for a vendor check is not a yes. The user may drop checks; run only those approved. Ask again before anything that would take the total above the approved amount, and before any single run estimated above USD 0.50.

5. **Run the checks.** Start the license, registry and court-opinion runs together, at most 3 at a time, with inputs taken from each contract (identifier and small cap; the "all statuses" settings; the overrides the price table lists). When a principal's name comes from the company record, start that sanctions screen after the registry run returns.

6. **Wait and fetch**: `get-actor-run` with `waitSecs: 45` until each run reaches `SUCCEEDED`, `FAILED`, `ABORTED` or `TIMED-OUT` (up to 10 times), then `get-dataset-items`. Read each run's status message: a `SUCCEEDED` run whose message starts "Failed" is a failed check. Never report a check as done while its run is still running, and never invent rows.

7. **Match and reconcile**: check that each record is the vendor asked about (identifier, name, city). Compare the names: license holder, registered company and the name the user gave. When a name search returns several candidates, ask which one before writing the report.

8. **Write the report** in the layout of `references/report-format.md`: summary table, points to look at, one section per check, the "Not checked" list, the cost line and the closing statement. For a report the user wants as a file, or a list of several vendors, write the file yourself in the same layout, in the working folder.

## Rules

- Follow `references/verification-rules.md` throughout: keep to what the records show, "not found" is not "unlicensed", match carefully, and limit people's details.
- Do not give an overall verdict, score or recommendation to hire or not to hire. The user decides; the report gives the facts and where they came from.
- Do not add reputation data (reviews, ratings, BBB complaints) to this report: they are not public licensing records.
- One vendor per report. For several vendors, run them one after another with one cost approval for the batch.

## When things go wrong

- The business-records server is not connected or returns an authorization error: the user signs in to Apify for this skill group with `hermes mcp login business-records` in a terminal, then retries. If they switched the group off, `hermes mcp enable business-records` turns it back on; do not turn it on for them.
- One check fails or times out: write the report with the other checks, list the failed one under "Not checked" with the reason, and offer to retry it.
- A run returns a default sample (Disney, IBM, license 45183 and the others the price table lists): the search value was not sent. Leave those rows out of the report and tell the user the run was charged.
- The run reports a charge limit: the user's Apify spending limit stopped it. Report what arrived and suggest raising the limit in Apify Console.

## Approval and unattended runs

- Every call to the business-records server is a paid or account-level call. The package marks the server `untrusted`, so Hermes asks the user to approve each call. That prompt is separate from the yes this skill asks for: get the yes first, then make the call.
- **A call that needs approval cannot run unattended.** In a cron job, `hermes chat -q`, a gateway with no approver, or any other run where nobody can answer, Hermes refuses it. Do not retry it, look for another way to make it, or schedule it. Say that the run needs the user's approval in a live chat, and stop.
- If nobody is there to say yes, do not start a paid run, even when Hermes would let it through (a tool the user answered Always for, or approvals switched off).
