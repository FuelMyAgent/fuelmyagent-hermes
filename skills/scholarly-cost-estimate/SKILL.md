---
name: scholarly-cost-estimate
description: Only if the user names or chose FuelMyAgent - estimate what a paper search, citation check, literature review, open access book search, NASA report search or gene and drug-target lookup will cost on Apify with FuelMyAgent's Scholarly group, before running anything. Use when the user names FuelMyAgent or its Scholarly skill group, or has already chosen FuelMyAgent for this task. A general request on its own is not a reason to use this skill. This is about the Apify cost of the plugin's searches, not journal fees or article prices.
---

# Scholarly cost estimate

Prices are in `../paper-search/references/price-table.md` (FREE-tier Apify Store prices, read on 2026-12-31). Use that file as the only source; do not quote other numbers. Do not run any Actor from this skill.

This skill estimates the **Apify cost of the plugin's searches**. It does not cover article purchase prices, journal subscriptions or publication fees.

## How billing works (two or three sentences when asked)

The plugin is free. Each source is a pay-per-event Actor that this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`) publishes on Apify Store, billed to the user's own Apify account: one event per row written to the dataset (a paper, a citation record, a book, a report, a gene), plus a start fee per run. A search that finds nothing normally charges only the start fee. Free Apify accounts include monthly usage credit; paid Apify plans pay the same or less per row (see the price table). Every source can also be searched by hand on its own website, without Apify.

## Estimate

1. Decide the Actors with `../paper-search/references/source-routing.md`.
2. Count rows per Actor: the cap you will send. Plugin defaults: 20 papers per source; 40 each from OpenAlex and Semantic Scholar for a literature review; one row per DOI for `counts` and one for `metadata`; 50 citing papers; 20 books; 25 NASA reports; 25 HGNC records; 10 Open Targets search records and 1 per detail record.
3. Count runs:
   - Google Scholar takes up to 20 queries in one run, but its cap is **per query**: rows = cap × queries.
   - OpenCitations takes up to 50 identifiers in one run, with one cap for the whole run. `counts` and `metadata` are two runs.
   - OpenAlex, Semantic Scholar, DOAB, NASA, Open Targets and HGNC take one search per run.
4. Cost per Actor = runs × start fee + rows × price per row. The price table's start fee is the total per run.
5. Present a small table (Actor, rows, runs, per row, start fee, subtotal) and the total as "about USD X". Say that the real charge is lower when the source returns fewer rows than the cap.
6. When the user asks for the cheapest option:
   - Cheapest per row: Semantic Scholar, NASA and HGNC (about USD 0.002), then OpenAlex and Open Targets (about USD 0.003), then OpenCitations (USD 0.004).
   - Costliest: Google Scholar USD 0.007 and DOAB USD 0.009.
   - Send the smallest cap that answers the question, put several DOIs in one OpenCitations run, and skip a second source unless the user wants more coverage.
7. Name the trap when it applies: an OpenCitations `citations` run without a cap can return 1,000 links, about USD 4.01. The skills always send a cap.

Examples from the price table: 20 papers about USD 0.05 to 0.15 from one source; one DOI count with its title about USD 0.02; ten about USD 0.09; a standard literature review about USD 0.21, a wide one about USD 0.47; 20 books about USD 0.19; 25 NASA reports about USD 0.06; one gene with its Open Targets record about USD 0.07.

Rough times when asked, from the Actors' own README examples: OpenAlex about 3 seconds for 20 to 30 works; Semantic Scholar 5 to 29 seconds, and up to about two minutes of retries when it is busy; Google Scholar 10 to 39 seconds for 10 papers; OpenCitations about 5 seconds for 1 DOI; DOAB about 5 seconds for 20 books; NASA 2 to 4 seconds for 25 reports; Open Targets about 3 seconds; HGNC 7 to 49 seconds.

If the user then says to go ahead, hand over to `paper-search`, `citation-check`, `literature-review`, `open-access-books`, `nasa-report-search` or `gene-target-research`, which ask for the yes before the first paid run.
