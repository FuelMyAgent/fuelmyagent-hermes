---
name: business-verification-cost-estimate
description: Estimate what a contractor license check, professional license lookup, company records check, sanctions screen or full vendor check will cost on Apify with the Business Verification plugin, before running anything. Use when the user asks "how much will it cost", "price per lookup", "is it free", "how is this billed", "cost to check 50 vendors", "what does a vendor check cost", "cheapest way to verify", or wants to compare the prices of the state contractor boards (Arizona ROC, CSLB, Florida DBPR, Texas TDLR, Washington L&I and others), NASBA, FINRA BrokerCheck, California DCA, Illinois IDFPR, Virginia DPOR, FMCSA, child care, cannabis, HdL city license, Sunbiz, New York DOS, Colorado-Connecticut-Oregon registry, SEC EDGAR, Form D, ProPublica nonprofit, Polish KRS and KRZ, Impressum, franchise, CourtListener or UK sanctions sources, or asks about Apify credits, plans or charges for this plugin.
---

# Business verification cost estimate

Prices are in `../vendor-due-diligence/references/price-table.md` (FREE-tier Apify Store prices, read on 2026-12-17). Use that file as the only source; do not quote other numbers. Do not run any Actor from this skill.

## How billing works (two or three sentences when asked)

The plugin is free. Each source is a pay-per-event Actor that this plugin's author publishes on Apify Store, billed to the user's own Apify account: one event per record written to the dataset (a license, a company, a filing, a sanctions row), plus a small start event per run. A lookup that finds nothing normally charges only the start event (the price table lists the undocumented exceptions). Free Apify accounts include monthly usage credit; paid Apify plans get tiered discounts per record, about 20 percent on the top tiers for most of these Actors. Every source can also be searched by hand on the board's or registry's own site, without Apify.

## Estimate

1. Route the request with `../vendor-due-diligence/references/source-routing.md` and decide the Actors.
2. Count records per Actor: 1 for a lookup by license number or other identifier; the cap you will send (3 to 5) for a name search; up to 50 rows per sanctions name; up to 20 court opinion items; the number of filings asked for (SEC, Form D, KRS, franchise documents).
3. Count runs: usually one per lookup. Several identifiers in one run where the Actor takes a list (CSLB license numbers, FINRA, FMCSA, Sunbiz, New York, the three-state registry, SEC, ProPublica, KRS, KRZ, Impressum), which saves start fees; one run per sanctions name.
4. Cost per Actor = runs × start fee + records × price per record. The table's start fee is the total per run: it already includes Arizona ROC's two start events and Form D's four. Minnesota franchises has no start event.
5. Present a small table (Actor, records, runs, per record, subtotal) and the total as "about USD X", or a range when the record count depends on what the source finds (sanctions rows, name matches, court items). Say that a lookup finding nothing costs only the start fee.
6. When the user asks for the cheapest option:
   - Look up by license number or other identifier with a cap of 1, never by name with the default cap.
   - Batch identifiers into one run where the Actor takes a list.
   - Ask only for the filings needed, for example `formTypes: ["10-K", "8-K"]` on SEC EDGAR, because every filing returned is billed.
   - Arizona ROC at USD 0.134 a license is the most expensive lookup: check one license number at a time.
   Examples: one California contractor license about USD 0.03; one CPA lookup about USD 0.01 to 0.03; one Sunbiz company about USD 0.02 by FEI/EIN or up to USD 0.06 by name; one sanctions name about USD 0.01 with no hits, up to about USD 0.11; a standard vendor check about USD 0.05 to 0.60; 50 contractors on CSLB by license number in one run about USD 1.26.
7. Add the rough time: about 10 to 15 seconds a license for CSLB; Arizona with detail pages is much slower; Florida is slower when DBPR blocks the direct download and the Actor falls back to a browser; Wisconsin takes longer as `maxPages` grows. Other run times are not published.

If the user then says to go ahead, hand over to `contractor-license-check`, `professional-license-check`, `company-records-check`, `sanctions-screening` or `vendor-due-diligence`, which ask for the yes before the first paid run.
