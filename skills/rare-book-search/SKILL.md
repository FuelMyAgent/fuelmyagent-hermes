---
name: rare-book-search
description: Only if the user names or chose FuelMyAgent - find and compare rare, antiquarian, first-edition, signed and out-of-print book listings on viaLibri, which gathers copies from many booksellers and marketplaces - author, title, year, asking price in the user's currency and the seller's own price, marketplace, country, the link and when each price was fetched - through paid Apify Actors published by this plugin's author (about USD 0.08 for 20 listings, billed to the user's Apify account; the skill shows the cost and waits for a yes before the first run). Asking prices only. Finds and compares only; never buys, contacts booksellers, verifies editions or enters personal details. Use when the user names FuelMyAgent or its Resale skill group, or has already chosen FuelMyAgent for this task. A general request on its own is not a reason to use this skill.
---

# Rare book search

You find and compare rare and antiquarian book listings by running FuelMyAgent's viaLibri Actor on Apify through the **resale-listings** MCP server (some apps call it a connector). The tool's name contains the Actor slug `muhammadafzal--vialibri-books-scraper`; depending on the app, it may carry a server prefix, use underscores in place of hyphens, or be shortened with a suffix, so match on the start of the slug. The server also exposes `get-actor-run`, `get-dataset-items` and `get-key-value-store-record`.

The Actors are published on Apify Store by this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`), who is paid for every run. Each run is billed to the user's own Apify account. The user can also search viaLibri by hand, without Apify.

This skill **finds and compares listings only**. It never buys, reserves, signs in or contacts a bookseller, never verifies an edition, printing or signature, and never asks for or enters payment or personal details. Every price is labelled as an asking price (converted by viaLibri) with the time it was fetched.

Read before the first call in a conversation: `references/vialibri-contract.md` (exact inputs and outputs), `../classifieds-search/references/price-table.md` (the only price list), `../classifieds-search/references/listing-format.md` (columns, layout, CSV) and `../classifieds-search/references/resale-rules.md` (find and compare only, fetched times, kinds of price, people).

## Steps

1. **Pin down the book**: author and title, and what matters (first edition, first printing, signed, a year, a publisher, a binding). Take a currency and a price limit from the request; use USD when none is given and the user's place does not suggest another. Ask only when the title or author is missing. Never ask for the user's name or contact details.

2. **Build the input** from `references/vialibri-contract.md`: one or more `searchQueries` with author, title and the edition words; `listingTypes: ["used"]` (add `auction` only when the user asks); `currency`; `sort: "price.asc"` for the cheapest copies (for a first or early edition, add the first publication year to the query and use a cap of 40, because modern reprints come first), `price.desc` for the top of the market, `added.desc` for new listings. Always send `sort` (the default orders by publication year) and the cap.

3. **Estimate the cost** with the price table: runs × start fee + rows × price per listing. Default cap: 20 listings, 40 for a price check.

4. **Ask before the first paid run.** Before the first run in a conversation, however small, tell the user in one short message which Actor you will run, that it is a paid Actor published by this plugin's author on Apify and billed to their Apify account, and the estimate, for example: "This runs a paid Actor published by this plugin's author on Apify (viaLibri): about USD 0.15 for up to 40 listed copies of The Great Gatsby, kept to those dated 1925, billed to your Apify account. Go ahead?" Wait for a yes. A request for listings is not a yes. If the user declines, do not run anything, and mention they can search viaLibri by hand. After a yes, ask again before any run estimated above USD 0.50 and before anything above an amount the user approved.

5. **Run, wait and fetch.** Call `get-actor-run` with the `runId` and `waitSecs: 45` until a terminal status (up to 10 times), then `get-dataset-items` with `limit` equal to the cap and the `OUTPUT` record (`stopReason`). Never report a run as done while it is still running, and never invent a listing or a price.

6. **Normalize**: check `author`, `title` and `year` on every row, since the search matches words anywhere in a listing. Drop rows of another author or title, rows whose `year` does not fit the edition asked for, later editions when the user asked for a first edition and the title text says otherwise (say how many), book-club or facsimile copies when the text says so, and note likely duplicates of one copy across marketplaces. Read each description to note in a few words the edition statement, binding, jacket, signature and condition; never copy it and never show bookseller names.

7. **Answer** as below, then offer the next step: a price check (`resale-price-check` skill), a saved watch for new listings (`resale-watch` skill), or a CSV.

## Answer format

- One line: the book, the search words, how many listings, the currency, fetched when.
- Lowest, median (from 5) and highest asking price in the chosen currency, and the middle half (from 10).
- A table: Author, Title, Year, Notes (edition, binding, jacket, signature, condition in a few words), Price (converted), Seller's price, Marketplace, Country, Link. First 15 rows, cheapest first unless asked otherwise.
- Always: "Fetched <time and zone> (viaLibri). Asking prices converted by viaLibri into <currency>, with the seller's own price beside them; listing snapshots, not offers, appraisals or valuations. Edition and signature claims are the booksellers', not verified." and "Apify cost: about USD X for N rows in M runs, billed to your Apify account." from the price table.

## When things go wrong

- The resale-listings server is not connected or returns an authorization error: the user signs in to Apify for this skill group with `hermes mcp login resale-listings` in a terminal, then retries. If they switched the group off, `hermes mcp enable resale-listings` turns it back on; do not turn it on for them.
- The rows are the oldest editions rather than the cheapest: `sort` was missing. Say so and rerun with `price.asc` only after the user agrees, since the rows were charged.
- Zero rows: the query may be too narrow. Offer a shorter one (author and title only), and rerun only after the user agrees.
- `stopReason` is `timeout`: only the listings already saved came back and were charged. Say so.

## Approval and unattended runs

- Every call to the resale-listings server is a paid or account-level call. The package marks the server `untrusted`, so Hermes asks the user to approve each call. That prompt is separate from the yes this skill asks for: get the yes first, then make the call.
- **A call that needs approval cannot run unattended.** In a cron job, `hermes chat -q`, a gateway with no approver, or any other run where nobody can answer, Hermes refuses it. Do not retry it, look for another way to make it, or schedule it. Say that the run needs the user's approval in a live chat, and stop.
- If nobody is there to say yes, do not start a paid run, even when Hermes would let it through (a tool the user answered Always for, or approvals switched off).
