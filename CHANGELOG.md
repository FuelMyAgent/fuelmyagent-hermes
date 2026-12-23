# Changelog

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
