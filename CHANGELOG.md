# Changelog

## 1.2.1 (2027-01-02)

Dubizzle costs less on Apify since 2027-01-02. The servers, the Actors, the list of skills and the approval rules are unchanged, so existing sign-ins keep working.

- Property: a Dubizzle listing with full details is USD 0.012 (before: USD 0.036) and a plain search row is USD 0.003 (before: USD 0.16). The start fee is still USD 0.017 per run, so 20 detailed listings cost about USD 0.26. The price table, the cost estimate and the skills use the new prices.
- Plain rows were dearer than detailed ones, so the skill always asked for details. Now it may leave them out when the user only wants a price list or the cheapest way.

## 1.2.0 (2026-12-31)

Four new groups, so the package now has 69 skills and 164 Actors in ten groups.

- New group Finance: 6 skills and 9 Actors from finance-markets-data 1.0.0 (`4f1e3d5`), server `market-data`. Quotes and price history, FRED and IMF figures, SEC 13F holdings, fund ratings, market news. It gives data only, with no advice and no trading. Known problem: the Morningstar Actor returns only a fund's ratings at the moment; the skill says so and does not run it for fees, category, yield, assets or price.
- New group Software: 7 skills and 9 Actors from software-market-research 1.0.0 (`36fdebd`), server `software-market-data`. App reviews, iPad App Store search, software alternatives, GitHub repositories, developer questions and tech news. User names are never shown.
- New group Prospecting: 6 skills and 6 Actors from b2b-prospecting 1.0.0 (`f759e00`), server `prospecting-data`. LinkedIn pages from links the user supplies, Clutch agencies, agency review analysis, AI lead enrichment and an email domain check. For business use only: it never searches for people, screens candidates, guesses emails or sends messages.
- New group Scholarly: 7 skills and 8 Actors from scholarly-research 1.0.0 (`6e2e9d9`), server `scholarly-data`. Papers, citation counts, literature overviews, open access books, NASA reports, gene and drug-target records.
- The new groups follow the rules of the others: `untrusted` servers, skills triggered by FuelMyAgent and not by general requests, a yes before the first paid run, and no unattended runs.
- After the update the new groups are on but not signed in, so they cannot run anything. Sign in with `hermes mcp login <server>` or switch them off with `hermes mcp disable <server>`.
- The first six groups are unchanged, so existing sign-ins keep working.

## 1.1.0 (2026-12-29)

Two new groups, so the package now has 43 skills and 132 Actors in six groups.

- New group Vehicles: 8 skills and 18 Actors from vehicle-equipment-market 1.0.2 (`876a577`), server `vehicle-market-data`. Car listings, fair-price checks, car and salvage auctions, EV specs, heavy equipment, salvage yards and saved watches.
- New group Resale: 9 skills and 14 Actors from resale-classifieds 1.0.2 (`ec70b42`), server `resale-listings`. Local classifieds, used phones, designer resale, collectibles auctions, rare books, US estate sales, price checks and saved watches.
- Both follow the rules of the first four groups: the server is `untrusted`, the skills are triggered by FuelMyAgent and not by general requests, and each skill that can start a paid run says that it cannot run unattended. The two watch skills no longer suggest a scheduler.
- After the update both new groups are on but not signed in, so they cannot run anything. Sign in with `hermes mcp login vehicle-market-data` or `hermes mcp login resale-listings`, or switch them off with `hermes mcp disable`.
- Business checks, from business-verification 1.0.3 (`30487e0`): Virginia DPOR license status, at most 10 Virginia licenses per run, runs that a board stops early are reported as not checked, and corrected Oregon, Tennessee and Nevada notes.
- Travel, from travel-fare-finder 1.0.3 (`ecda5c0`): the SNCF start fee is USD 0.005 per run, down from USD 0.09.
- Property and Jobs come from the 1.0.2 releases, whose skills are unchanged.
- The servers and Actors of the first four groups are unchanged, so existing sign-ins keep working.

## 1.0.1 (2026-12-23)

- All 26 skills are now triggered by FuelMyAgent, not by general requests. Each description starts with that condition, and its example questions ("how much is my house worth", "cheapest way to get from London to Manchester" and the like) are gone. A skill is used when the user names FuelMyAgent or one of its groups, or has already chosen it for the task.
- The cost-estimate skills name FuelMyAgent and the group instead of the separate plugins.
- The job digest tells the user to name FuelMyAgent when asking for the next one.
- The README has a "How to ask" section.
- No change to the servers, the Actors, the prices or the approval rules. Existing sign-ins keep working.

## 1.0.0 (2026-12-22)

First release: four FuelMyAgent plugins combined into one Hermes package with 26 skills and 100 Actors, in groups that are signed in to and switched on or off separately.

- Property: 6 skills and 26 Actors from real-estate-research 1.0.1 (`d1d2628`), server `property-research`.
- Business checks: 6 skills and 37 Actors from business-verification 1.0.1 (`faa243b`), server `business-records`.
- Jobs: 6 skills and 17 Actors from job-market-research 1.0.1 (`d8b811f`), server `job-market-data`.
- Travel: 8 skills and 20 Actors from travel-fare-finder 1.0.1 (`e6f9dc0`), server `travel-data`.
- Each skill that can start a paid run now says that a call needing approval cannot run unattended, and what to do when nobody can answer.
- The job digest no longer suggests a scheduler.
- Sign-in steps use `hermes mcp login`; slash commands and subagents that Hermes does not load are no longer mentioned.
