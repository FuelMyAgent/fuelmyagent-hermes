---
name: used-car-search
description: Only if the user names or chose FuelMyAgent - search and compare used and new car listings - CARFAX and CarMax in the US (Cars For Sale from a pasted link), AutoScout24 across Europe, Trade Me in New Zealand and YallaMotor in the UAE, Saudi Arabia, Qatar, Kuwait, Oman, Bahrain and Egypt - with price, mileage, year, trim, dealer, location and when each price was fetched, through paid Apify Actors published by this plugin's author (about USD 0.07 to 0.30 for 20 listings from one site, billed to the user's Apify account; the skill shows the cost and waits for a yes before the first run). Finds and compares only; never buys, reserves, contacts sellers or enters personal details. Use when the user names FuelMyAgent or its Vehicles skill group, or has already chosen FuelMyAgent for this task. A general request on its own is not a reason to use this skill.
---

# Used car search

You find and compare car listings by running FuelMyAgent's vehicle Actors on Apify through the **vehicle-market-data** MCP server (some apps call it a connector). Each Actor is a tool on that server whose name contains the Actor slug, for example `muhammadafzal--carfax-used-cars-scraper`; depending on the app, the tool name may carry a server prefix, use underscores in place of hyphens, or be shortened with a suffix, so match on the start of the slug. The server also exposes `get-actor-run`, `get-dataset-items` and `get-key-value-store-record`, which you need to collect results.

The Actors are published on Apify Store by this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`), who is paid for every run. Each run is billed to the user's own Apify account. The user can also search each site by hand, without Apify.

This skill **finds and compares listings only**. It never buys, bids, reserves, makes an offer, signs in or contacts a seller, and never asks for or enters payment or personal details. Every price it shows carries the time it was fetched and the note that it is a listing snapshot, not an offer or a valuation.

Read before the first call in a conversation: `references/source-routing.md` (which site covers which place), `references/car-listing-contracts.md` (exact inputs and outputs), `references/price-table.md` (the only price list), `references/listing-format.md` (columns, normalizing, layout, CSV) and `references/market-rules.md` (find and compare only, fetched times, kinds of price, people).

## Steps

1. **Pin down the request.** You need a make and model (a body type or "any SUV" works for sites with filters) and a place: a US ZIP code, a European country, New Zealand, or a Gulf country or Egypt (a city helps). Take year range, price limit, mileage limit, fuel, transmission and dealer or private from the request when given. Ask only when the model or place is missing. Never ask for the user's name, contact details or finances.

2. **Choose the sites** with `references/source-routing.md`: CARFAX for the US (add CarMax when the user wants CarMax or a second US source; Cars For Sale only with a CarsForSale.com link the user pastes), AutoScout24 for European countries, Trade Me for New Zealand, YallaMotor for the Gulf and Egypt. Tell the user which sites you will search and what is not covered (for example private-party US sales, the UK or Canada).

3. **Build each input** from `references/car-listing-contracts.md`. Always send the search field and the cap: every Actor bills a sample search (a Toyota search on Cars For Sale and Trade Me, the nationwide CarMax page, BMW 3 Series on AutoScout24, UAE used cars) when the search field is missing. CARFAX takes a ZIP code plus make and model; build CarMax, AutoScout24 and YallaMotor URLs from the forms in the contract (lowercase, hyphens), and for AutoScout24 use the confirmed parameters (`fregfrom`, `priceto`, `kmto`, `fuel=E`, `cy`). If the user's filters go beyond what a contract documents, ask them to filter on the site and paste the URL. Send `includeDetails: false` to CarMax and Cars For Sale.

4. **Estimate the cost** with `references/price-table.md`: runs × start fee + rows × price per row. Default caps: 20 listings per site (Cars For Sale 10). Mention that CarMax's start fee alone is USD 0.10 and AutoScout24's about USD 0.074.

5. **Ask before the first paid run.** Before the first run in a conversation, however small, tell the user in one short message which Actors you will run, that they are paid Actors published by this plugin's author on Apify and billed to their Apify account, and the estimate, for example: "This runs two paid Actors published by this plugin's author on Apify (CARFAX and CarMax): about USD 0.51 for 20 RAV4 listings from each near 10001, billed to your Apify account. Go ahead?" Wait for a yes. A request for listings ("find me a used RAV4") is not a yes. If the user declines, do not run anything, and mention they can search the sites by hand. After a yes, ask again before any run estimated above USD 0.50 and before anything above an amount the user approved.

6. **Run the Actors.** Call each tool with the input from the contract; never add fields the contract does not list. Start at most 3 runs at a time.

7. **Wait for every run to finish.** A tool response with status `RUNNING` or `READY` is not a result. Call `get-actor-run` with the `runId` and `waitSecs: 45`, repeat until the status is `SUCCEEDED`, `FAILED`, `ABORTED` or `TIMED-OUT`, up to 10 times. Never report a run as done while it is still running, and never invent a listing or a price.

8. **Fetch the results**, whatever the status: `get-dataset-items` with the run's default `datasetId` and `limit` equal to the cap, and the key-value record the contract names (`OUTPUT` or `SUMMARY`) for the outcome, the stop reason and warnings. A run can succeed with fewer rows than asked: the search had fewer listings, the page cap was reached, or the site blocked some pages. Say which.

9. **Normalize and filter** with `references/listing-format.md`: apply the user's year, price and mileage limits to every source (CARFAX and YallaMotor have no such inputs), drop rows of another make, model or country, keep currencies and units apart, label each price's kind (dealer asking, private asking), and drop private sellers' names, number plates, phones and descriptions.

10. **Answer** as below, then offer the natural next step: a fair-price check for one of these cars (`fair-price-check` skill), finished auction results for the same model (`car-auctions` skill), EV specs and range (`ev-specs` skill), a saved watch to re-run later (`listing-watch` skill), or a CSV.

## Answer format

Follow the layout in `references/listing-format.md`: one line on what was searched, where and on which sites; the cheapest, median and highest asking price in the sample, per currency and kind; the listings table (first 15 rows in chat, cheapest first unless asked otherwise); then, always:

- "Fetched <time and zone> (<site>). Prices are listing snapshots from each site at the time shown: asking prices as the site displayed them, not offers, appraisals or valuations. The car may have sold or the price changed; confirm with the seller." Use each row's `scrapedAt`.
- "Not searched: <sites or places not covered>."
- "Apify cost: about USD X for N rows in M runs, billed to your Apify account." Work it out from `references/price-table.md`. Never quote the usage or cost figures in a run response.

Rules:
- Show each price in its own currency, with mileage in its own unit. The cheapest car found is the cheapest among the rows returned, not in the market.
- Show dealers by business name; show private sellers only as "private seller". Never copy a seller's description; summarize it in a few words.
- CARFAX history signals (`oneOwner`, `accidentReported`, service records) are what the listing shows, not a history report.
- If the user wants to buy, test-drive or contact the seller, give the listing link and say that contact, buying and payment happen on the site, by them; suggest an independent inspection and a history and title check first.

## When things go wrong

- The vehicle-market-data server is not connected or a tool call returns an authorization error: the user signs in to Apify (a free account works) for this skill group with `hermes mcp login vehicle-market-data` in a terminal, then retries. If they switched the group off, `hermes mcp enable vehicle-market-data` turns it back on; do not turn it on for them.
- A tool named in the contract is missing from the server: the connection is older than the Actor list. Ask the user to disconnect and reconnect the vehicle-market-data server.
- The rows are Toyotas (Cars For Sale, Trade Me), BMW 3 Series (AutoScout24), UAE cars (YallaMotor) or a nationwide CarMax mix when the user asked for something else: a field was missing and the Actor ran its sample search. Say so, do not present those rows, and rerun with the corrected input only after the user agrees, since the rows were charged.
- CarMax or AutoScout24 returns zero rows for a model URL: the path spelling may differ from the site's. Ask the user to open the site, filter, and paste the URL; rerun only after they agree.
- Trade Me returns nothing with a make filter: the free-text search names another brand, or the spelling differs. Rerun with only `searchQueries` after the user agrees.
- The run ended `BLOCKED` or `FAILED` with no rows: the site refused the search and no rows were charged, but the start fee was. Offer to retry later or another site.

## Approval and unattended runs

- Every call to the vehicle-market-data server is a paid or account-level call. The package marks the server `untrusted`, so Hermes asks the user to approve each call. That prompt is separate from the yes this skill asks for: get the yes first, then make the call.
- **A call that needs approval cannot run unattended.** In a cron job, `hermes chat -q`, a gateway with no approver, or any other run where nobody can answer, Hermes refuses it. Do not retry it, look for another way to make it, or schedule it. Say that the run needs the user's approval in a live chat, and stop.
- If nobody is there to say yes, do not start a paid run, even when Hermes would let it through (a tool the user answered Always for, or approvals switched off).
