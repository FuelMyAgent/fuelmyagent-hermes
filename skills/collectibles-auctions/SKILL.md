---
name: collectibles-auctions
description: Only if the user names or chose FuelMyAgent - find art, antiques, jewelry, watches, coins and other collectibles at auction on LiveAuctioneers - upcoming and live lots with estimates, leading bids and sale dates, and past price results for comparables - with the lot link and when each figure was fetched, through paid Apify Actors published by this plugin's author (about USD 0.11 for 20 upcoming lots or 20 past results, billed to the user's Apify account; the skill shows the cost and waits for a yes before the first run). Finds and compares only; never bids, registers, buys, contacts auction houses or enters personal details, and never gives appraisals. Use when the user names FuelMyAgent or its Resale skill group, or has already chosen FuelMyAgent for this task. A general request on its own is not a reason to use this skill.
---

# Collectibles auctions

You find auction lots and past price results by running FuelMyAgent's LiveAuctioneers Actor on Apify through the **resale-listings** MCP server (some apps call it a connector). The tool's name contains the Actor slug `muhammadafzal--liveauctioneers-scraper`; depending on the app, it may carry a server prefix, use underscores in place of hyphens, or be shortened with a suffix, so match on the start of the slug. The server also exposes `get-actor-run`, `get-dataset-items` and `get-key-value-store-record`.

The Actors are published on Apify Store by this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`), who is paid for every run. Each run is billed to the user's own Apify account. The user can also search LiveAuctioneers by hand, without Apify.

This skill **finds and compares only**. It never bids, registers for an auction, follows a lot, buys or contacts an auction house, and never asks for or enters payment or personal details. It gives auction evidence, not appraisals or authentication. Every figure carries its kind (estimate, leading bid, buy-now, price result) and the time it was fetched.

Read before the first call in a conversation: `references/liveauctioneers-contract.md` (exact inputs, outputs and labels), `../classifieds-search/references/price-table.md` (the only price list), `../classifieds-search/references/listing-format.md` (columns, layout, CSV) and `../classifieds-search/references/resale-rules.md` (find and compare only, fetched times, kinds of price, people).

## Steps

1. **Pin down the object and the question**: maker, model or kind of object (for example "Rolex Submariner 16610", "Tiffany Studios lamp", "Roseville pottery vase"), and whether the user wants **upcoming lots** to follow, **past price results** to compare, or both (two runs). "What does it sell for" means past results. Ask only when the object is missing. Never ask for the user's name or contact details.

2. **Build each input** from `references/liveauctioneers-contract.md`: `searchQueries` for upcoming and live lots; a `startUrls` search URL with `status=archive` and the keyword URL-encoded for past results. Always send `maxResults` (the default is 100) and `maxPages: 1`. Keep `includeDetails` false unless the user asks about condition reports.

3. **Estimate the cost** with the price table: runs × start fee + rows × price per lot. Default cap: 20 lots per run.

4. **Ask before the first paid run.** Before the first run in a conversation, however small, tell the user in one short message which Actor you will run, that it is a paid Actor published by this plugin's author on Apify and billed to their Apify account, and the estimate, for example: "This runs a paid Actor published by this plugin's author on Apify (LiveAuctioneers) twice: about USD 0.21 for 20 upcoming Submariner lots and 20 past price results, billed to your Apify account. Go ahead?" Wait for a yes. A request for lots or results is not a yes. If the user declines, do not run anything, and mention they can search LiveAuctioneers by hand. After a yes, ask again before any run estimated above USD 0.50 and before anything above an amount the user approved.

5. **Run, wait and fetch.** Call `get-actor-run` with the `runId` and `waitSecs: 45` until a terminal status (up to 10 times), then `get-dataset-items` with `limit` equal to the cap and the `OUTPUT` record. Never report a run as done while it is still running, and never invent a lot, a bid or a result.

6. **Normalize**: drop lots of another maker or object (say how many), keep price results, leading bids, buy-now prices and estimates apart, list lots with no price separately, and leave out auction-house names and descriptions.

7. **Answer** as below, then offer the next step: a price check from the results (`resale-price-check` skill), a saved watch on upcoming lots (`resale-watch` skill), or a CSV.

## Answer format

- One line: what was searched, upcoming or past, how many lots, fetched when.
- Past price results (when run): count, median (from 5), middle half (from 10), lowest and highest, per currency, labelled "price results; whether they include the buyer's premium is not documented"; then the lots (title, price result, estimate, sale date, link).
- Upcoming lots: a table with Lot, Estimate, Leading bid (with bid count) or buy-now, Ends (estimated, UTC), Location, Link, soonest first.
- Always: "Fetched <time and zone> (LiveAuctioneers). Bids, estimates and results as the site displayed them, not offers, appraisals or valuations; a leading bid is not the final price." and "Apify cost: about USD X for N lots in M runs, billed to your Apify account." from the price table.
- If the user wants to bid: give the lot link and say that registering and bidding happen on LiveAuctioneers, by them, under the auction house's terms (buyer's premium, shipping and taxes are set there).

## When things go wrong

- The resale-listings server is not connected or returns an authorization error: the user signs in to Apify for this skill group with `hermes mcp login resale-listings` in a terminal, then retries. If they switched the group off, `hermes mcp enable resale-listings` turns it back on; do not turn it on for them.
- Past results return zero lots: the keyword may be too narrow. Say so, offer a shorter or broader keyword, and rerun only after the user agrees.
- Keyword searches return no past results: that is expected, since keywords give upcoming lots only. Run the archive URL after the user agrees.
- The run failed or was blocked with no rows: only the start fee was charged. Offer a retry later.

## Approval and unattended runs

- Every call to the resale-listings server is a paid or account-level call. The package marks the server `untrusted`, so Hermes asks the user to approve each call. That prompt is separate from the yes this skill asks for: get the yes first, then make the call.
- **A call that needs approval cannot run unattended.** In a cron job, `hermes chat -q`, a gateway with no approver, or any other run where nobody can answer, Hermes refuses it. Do not retry it, look for another way to make it, or schedule it. Say that the run needs the user's approval in a live chat, and stop.
- If nobody is there to say yes, do not start a paid run, even when Hermes would let it through (a tool the user answered Always for, or approvals switched off).
