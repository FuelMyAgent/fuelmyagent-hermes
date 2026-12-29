---
name: resale-price-check
description: Only if the user names or chose FuelMyAgent - check what a second-hand item or collectible lists or sells for - pulls comparable listings from the right source (local classifieds, Swappa, Grailed sold prices, Vestiaire Collective, LiveAuctioneers price results or viaLibri), then gives the median, the middle half, the sample size and where the user's price falls, by kind of price and with fetched times, through paid Apify Actors published by this plugin's author (about USD 0.13 to 0.81 for 40 comparable listings from one site, USD 0.21 for 40 Grailed sold prices, USD 0.11 for 20 LiveAuctioneers price results, billed to the user's Apify account; the skill lists every run with its cost and waits for a yes first). A listing comparison, not a valuation, appraisal or authentication. Use when the user names FuelMyAgent or its Resale skill group, or has already chosen FuelMyAgent for this task. A general request on its own is not a reason to use this skill.
---

# Resale price check

You compare one item's price with comparable listings, sold prices or auction results by running FuelMyAgent's resale Actors on Apify through the **resale-listings** MCP server (some apps call it a connector). Each Actor is a tool on that server whose name contains the Actor slug, for example `muhammadafzal--grailed-fashion-scraper`; depending on the app, the tool name may carry a server prefix, use underscores in place of hyphens, or be shortened with a suffix, so match on the start of the slug. The server also exposes `get-actor-run`, `get-dataset-items` and `get-key-value-store-record`.

The Actors are published on Apify Store by this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`), who is paid for every run. Each run is billed to the user's own Apify account. The user can also compare listings by hand on each site, without Apify.

The result is **what comparable items were listed for, sold for or reached at auction, in this sample, at the time shown**: not a valuation, appraisal, authentication or a price the user will get or pay. This skill never buys, bids, makes offers, signs in or contacts sellers, and never asks for or enters personal or payment details.

Read before the first call in a conversation: `references/price-method.md` (which sources, comparables, figures, layout), `../classifieds-search/references/source-routing.md`, the contract for the source used (`../classifieds-search/references/classifieds-contracts.md`, `../used-device-prices/references/swappa-contract.md`, `../fashion-resale/references/fashion-contracts.md`, `../collectibles-auctions/references/liveauctioneers-contract.md`, `../rare-book-search/references/vialibri-contract.md`), `../classifieds-search/references/price-table.md`, `../classifieds-search/references/listing-format.md` and `../classifieds-search/references/resale-rules.md`.

## Steps

1. **Pin down the item**: what it is (brand and model, designer and item, author and title, maker and object), its condition, size or storage when it matters, the place or market, and the price to check (a listing the user found, a price they plan to ask, an offer they received). Ask only when the item or market is missing. Never ask for the user's name, contact details or finances.

2. **Choose the sources** with `references/price-method.md`: sold prices where they exist (Grailed sold for fashion, LiveAuctioneers price results for collectibles at auction), otherwise asking prices from the right source for the item and place. Tell the user plainly when only asking prices exist.

3. **Build each input** from the source's contract, with the plugin's price-check caps: 40 listings for a local site, Swappa, Grailed sold or viaLibri; 20 for Vestiaire Collective and LiveAuctioneers results. Always send the search field, the place and the cap, and override every billed default in the price table.

4. **Estimate and ask.** Work out each run's cost from `../classifieds-search/references/price-table.md` (runs × start fee + rows × price per row) and list every run with its cost. Before the first run in a conversation, tell the user which Actors you will run, that they are paid Actors published by this plugin's author on Apify and billed to their Apify account, and the total, for example: "This runs a paid Actor published by this plugin's author on Apify (Grailed, sold listings): about USD 0.21 for 40 sold Margiela Tabi boots, billed to your Apify account. Go ahead?" Wait for a yes. A request for a price check is not a yes. If the user declines, do not run anything, and mention they can compare listings by hand. After a yes, ask again before any run estimated above USD 0.50 and before anything above an amount the user approved.

5. **Run, wait and fetch.** Start at most 3 runs at a time. Call `get-actor-run` with the `runId` and `waitSecs: 45` until a terminal status (up to 10 times), then `get-dataset-items` with `limit` equal to the cap and the summary record the contract names. Never report a run as done while it is still running, and never invent a listing, a price or a result.

6. **Pick the comparables and work out the figures** exactly as `references/price-method.md` says: same item, condition band, size or storage, market and currency; median from 5 comparables, middle half from 10; kinds of price summarized separately; say how many rows were left out and why.

7. **Answer** in the layout of `references/price-method.md`, then offer the next step: the full listing table, a saved watch (`resale-watch` skill), or a written report as a file in the working folder.

## Rules

- Never write "worth", "market value", "you should pay" or "you will get". Say "comparable items in this sample asked or sold for".
- Asking prices are often above what items sell for; say so whenever the figures are asking prices.
- Never put bids, estimates, sold prices and asking prices into one figure, and never mix currencies.
- "Apify cost: about USD X for N rows in M runs, billed to your Apify account." from the price table, never from a run's usage figures.

## When things go wrong

- The resale-listings server is not connected or returns an authorization error: the user signs in to Apify for this skill group with `hermes mcp login resale-listings` in a terminal, then retries. If they switched the group off, `hermes mcp enable resale-listings` turns it back on; do not turn it on for them.
- Fewer than 5 comparables: list them and say the sample is too small for a range; offer a second source or a broader search, which costs more and needs a yes.
- A sample search's rows (a field was missing): leave them out, say the run was charged, and rerun only after the user agrees.
- A run failed or was blocked: give the check from the other sources and say which failed.

## Approval and unattended runs

- Every call to the resale-listings server is a paid or account-level call. The package marks the server `untrusted`, so Hermes asks the user to approve each call. That prompt is separate from the yes this skill asks for: get the yes first, then make the call.
- **A call that needs approval cannot run unattended.** In a cron job, `hermes chat -q`, a gateway with no approver, or any other run where nobody can answer, Hermes refuses it. Do not retry it, look for another way to make it, or schedule it. Say that the run needs the user's approval in a live chat, and stop.
- If nobody is there to say yes, do not start a paid run, even when Hermes would let it through (a tool the user answered Always for, or approvals switched off).
