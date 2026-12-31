---
name: software-research-cost-estimate
description: Only if the user names or chose FuelMyAgent - estimate what an app review analysis, App Store search, alternatives list, GitHub search, Stack Overflow or devRant lookup, tech news brief or software report will cost on Apify with FuelMyAgent's Software group, before running anything. Use when the user names FuelMyAgent or its Software skill group, or has already chosen FuelMyAgent for this task. A general request on its own is not a reason to use this skill. This is about the Apify cost of the plugin's searches, not the price of an app or a software license.
---

# Software research cost estimate

Prices are in `../app-review-analysis/references/price-table.md` (FREE-tier Apify Store prices, read on 2026-12-31). Use that file as the only source; do not quote other numbers. Do not run any Actor from this skill.

This skill estimates the **Apify cost of the plugin's searches**, not what an app or a software license costs.

## How billing works (two or three sentences when asked)

The plugin is free. Each source is a pay-per-event Actor that this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`) publishes on Apify Store and is paid for, billed to the user's own Apify account: a price per delivered row plus a start fee per run. App Store reviews are different: one price per run, for 1 to 500 reviews. A search that finds nothing usually costs only the start fee. Free Apify accounts include monthly usage credit; paid plans pay the same or less. Every site can also be read by hand, without Apify.

## Estimate

1. Choose the Actors with `../app-review-analysis/references/source-routing.md`.
2. Count the rows: the cap you will send, or the plugin default from the price table. Google Play counts reviews **per app**. AlternativeTo's cap is the total for all products.
3. Count the runs:
   - App Store reviews: one run per app and country.
   - Google Play: several apps in one run, one run per country and sort order.
   - iPad App Store: one run per country, and one per keyword when comparing keywords.
   - AlternativeTo: several products in one run.
   - GitHub and Stack Overflow: one run per search.
   - devRant: one run per word.
   - Techmeme and Slashdot: one run per page or section.
4. Cost per Actor = runs × start fee + rows × price per row.
5. Show a small table (Actor, rows, runs, per row, start fee, subtotal) and the total as "about USD X". Say that the real charge is lower when a source has fewer rows than the cap.
6. When the user asks for the cheapest way:
   - App Store reviews cost the same for 1 or 500 reviews, so take what the question needs.
   - Techmeme, devRant and GitHub are cheapest per row (about USD 0.003). Google Play and the iPad App Store cost about USD 0.005, and Slashdot about USD 0.008.
   - AlternativeTo and Stack Overflow cost most, USD 0.02 a row. Cut their caps first.
   - Put several Google Play apps or AlternativeTo products in one run.
   - Use Google Play's star filter for complaints: reviews it drops are not charged.
   - Always send the search field and the cap. The price table lists the sample searches that are billed when a field is missing.
7. Give the time only when asked, from the examples in the Actors' READMEs: most small runs finish in a few seconds, up to about 20. A rare devRant word can take minutes. Larger runs take longer.

If the user then says to go ahead, hand over to `app-review-analysis`, `app-store-research`, `software-alternatives`, `github-repo-search`, `developer-questions` or `tech-news`, which ask for the yes before the first paid run.
