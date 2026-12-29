---
name: used-device-prices
description: Only if the user names or chose FuelMyAgent - find and compare used phone prices on Swappa - asking price by Swappa's condition grade, storage, color, carrier and battery health, with the ships-from city, the listing link and when each price was fetched - and optionally the same model on a local classifieds site, through paid Apify Actors published by this plugin's author (about USD 0.41 for 20 Swappa listings of one model page, billed to the user's Apify account; the skill shows the cost and waits for a yes before the first run). Asking prices only, since Swappa sold prices are not available. Finds and compares only; never buys, makes offers, messages sellers or enters personal details, and never shows seller names. Use when the user names FuelMyAgent or its Resale skill group, or has already chosen FuelMyAgent for this task. A general request on its own is not a reason to use this skill.
---

# Used device prices

You find and compare used phone listings on Swappa by running FuelMyAgent's Swappa Actor on Apify through the **resale-listings** MCP server (some apps call it a connector). The tool's name contains the Actor slug `muhammadafzal--swappa-listings-scraper`; depending on the app, it may carry a server prefix, use underscores in place of hyphens, or be shortened with a suffix, so match on the start of the slug. The server also exposes `get-actor-run`, `get-dataset-items` and `get-key-value-store-record`, which you need to collect results.

The Actors are published on Apify Store by this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`), who is paid for every run. Each run is billed to the user's own Apify account. The user can also browse Swappa by hand, without Apify.

This skill **finds and compares listings only**. It never buys, makes an offer, signs in or messages a seller, and never asks for or enters payment or personal details. It never shows seller names or profile links. Every price it shows is labelled as an asking price with the time it was fetched.

Read before the first call in a conversation: `references/swappa-contract.md` (exact inputs and outputs), `../classifieds-search/references/price-table.md` (the only price list), `../classifieds-search/references/listing-format.md` (columns, layout, CSV) and `../classifieds-search/references/resale-rules.md` (find and compare only, fetched times, kinds of price, people).

## Steps

1. **Pin down the device**: brand and model (for example iPhone 14 Pro), and, when the user gives them, storage, carrier or unlocked, and condition. Ask only when the model is missing. Never ask for an IMEI, the user's name or contact details.

2. **Get the Swappa product page** as `references/swappa-contract.md` says. For an iPhone, use `https://swappa.com/listings/apple-iphone-<model>` (add `?carrier=unlocked` for an unlocked phone); the iPhone 15 and iPhone 14 Pro pages are confirmed, and any other iPhone gets a cap of 5 on the first run and a check of `productName`. For every other device, ask the user to open the model's page on swappa.com, set carrier, storage and condition filters there, and paste the address; send it as given. Never build a product URL for a device that is not an iPhone. Send `includeDetails: false`. For tablets, laptops or watches, say the Actor's tests used phone pages and use a cap of 5 first.

3. **Add a local source only when asked** ("and on Craigslist", "near me"): build it with the `classifieds-search` skill's contract (`../classifieds-search/references/classifieds-contracts.md`), with the model as the keyword, and keep its rows apart from Swappa's.

4. **Estimate the cost** with the price table: runs × start fee + rows × price per row. Default cap: 20 Swappa listings, 40 for a price comparison. Swappa costs USD 0.02 a row.

5. **Ask before the first paid run.** Before the first run in a conversation, however small, tell the user in one short message which Actors you will run, that they are paid Actors published by this plugin's author on Apify and billed to their Apify account, and the estimate, for example: "This runs a paid Actor published by this plugin's author on Apify (Swappa): about USD 0.41 for 20 unlocked iPhone 14 Pro listings, billed to your Apify account. Go ahead?" Wait for a yes. A request for prices ("how much is a used iPhone 14 Pro") is not a yes. If the user declines, do not run anything, and mention they can browse Swappa by hand. After a yes, ask again before any run estimated above USD 0.50 and before anything above an amount the user approved.

6. **Run, wait and fetch.** Call the tool with the input from the contract; never add fields it does not list. A run takes about 90 seconds for 20 rows. Call `get-actor-run` with the `runId` and `waitSecs: 45` until the status is `SUCCEEDED`, `FAILED`, `ABORTED` or `TIMED-OUT` (up to 10 times), then `get-dataset-items` with `limit` equal to the cap and the `OUTPUT` record. Never report a run as done while it is still running, and never invent a listing or a price.

7. **Normalize**: drop rows of another model or storage than asked, group by `condition` grade and storage, and drop seller names, profile links and the seller's headline text.

8. **Answer** as below, then offer the next step: a price check against more rows (`resale-price-check` skill), a saved watch (`resale-watch` skill), or a CSV.

## Answer format

- One line: model, storage, carrier and how many listings, fetched when.
- Per condition grade: the number of listings and the lowest, median (from 5 or more) and highest asking price, in USD.
- A table: Condition, Storage, Color, Carrier, Battery, Price, Ships from (city and state), Link. First 15 rows, cheapest first.
- Always: "Fetched <time and zone> (Swappa). These are asking prices of active listings, not sold prices, offers or valuations; Swappa sold prices are not available from this Actor. Confirm on the listing." and "Apify cost: about USD X for N rows in M runs, billed to your Apify account." from the price table, never from a run's usage figures.
- When the user is about to buy: suggest checking on Swappa and with the carrier that the device is not blacklisted, locked or financed, and that contact and payment happen on Swappa, by them.

## When things go wrong

- The resale-listings server is not connected or returns an authorization error: the user signs in to Apify for this skill group with `hermes mcp login resale-listings` in a terminal, then retries. If they switched the group off, `hermes mcp enable resale-listings` turns it back on; do not turn it on for them.
- The rows are unlocked iPhone 15 listings when the user asked for another model: `startUrls` was missing and the Actor ran its default page. Say so, do not present those rows, and rerun only after the user agrees, since the rows were charged.
- Zero rows, rows of another model, or an error that the URL was rejected: the address built for the iPhone may not exist, or the URL may be a search or account page rather than a product page (`swappa.com/listings/...`). Ask the user to paste the model's product page; rerun only after they agree.
- The run failed or was blocked with no rows: only the start fee was charged. Offer to retry later.

## Approval and unattended runs

- Every call to the resale-listings server is a paid or account-level call. The package marks the server `untrusted`, so Hermes asks the user to approve each call. That prompt is separate from the yes this skill asks for: get the yes first, then make the call.
- **A call that needs approval cannot run unattended.** In a cron job, `hermes chat -q`, a gateway with no approver, or any other run where nobody can answer, Hermes refuses it. Do not retry it, look for another way to make it, or schedule it. Say that the run needs the user's approval in a live chat, and stop.
- If nobody is there to say yes, do not start a paid run, even when Hermes would let it through (a tool the user answered Always for, or approvals switched off).
