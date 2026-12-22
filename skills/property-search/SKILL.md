---
name: property-search
description: Search and compare homes and commercial property for sale or to rent in the US, UK, Ireland, Spain, Portugal, Italy, Germany, Australia, New Zealand, the UAE and Pakistan, through paid Apify Actors published by this plugin's author (about USD 0.05 to 0.15 for 20 listings on most portals, billed to the user's Apify account; the skill shows the cost and waits for a yes before the first run). Use when the user asks "houses for sale in", "apartments for rent in", "homes under 400k in", "3 bed flats in Manchester", "Rightmove", "Compass", "Trulia", "Idealista", "Immobiliare", "Domain", "Zameen", "Dubizzle", "property in Dubai", "plots in Lahore", "commercial property for lease", "Crexi", "compare these listings", "price per square foot", or wants listings with prices, bedrooms, size, agent and link for a city, suburb, postcode or ZIP code.
---

# Property search

You find property listings by running FuelMyAgent's listing Actors on Apify through the **property-research** MCP server (some apps call it a connector). Each Actor is a tool on that server whose name contains the Actor slug, for example `muhammadafzal--compass-scraper`; depending on the app, the tool name may carry a server prefix, use underscores in place of hyphens, or be shortened with a suffix, so match on the start of the slug. The server also exposes `get-actor-run`, `get-dataset-items` and `get-key-value-store-record`, which you need to collect results.

The Actors are published on Apify Store by this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`), who is paid for every run. Each run is billed to the user's own Apify account. The portals themselves are free to browse.

Read before the first call in a conversation: `references/source-routing.md` (which Actor for which country and need), `references/listing-contracts.md` (exact inputs and outputs), `references/price-table.md` (the only price list) and `references/property-schema.md` (columns, deduplication, comparison, CSV).

## Steps

1. **Pin down the request.** You need a place, sale or rent (or commercial sale or lease), and a count. Infer what you can: "3 bed houses in Austin under 500k" is place, sale, minimum bedrooms and a maximum price; the default count is 20. Ask only when the place is missing or ambiguous (Portland, OR or ME; Richmond, VIC or NSW). Note filters: price range, bedrooms, property type, size, new build, and whether the user wants agent contacts, addresses on a map, or a comparison.

2. **Route** with `references/source-routing.md`. Use the first matching row for the country and need. For a country with no listing source (see "Not covered" in that file), say so plainly and stop: never send a request to another country's portal. Mention a second source only when it adds something the user asked for (OnTheMarket for EPC and broadband, Trulia where Compass is thin).

3. **Build the input** from the contract. Send the place and the cap every time: several Actors default to a city (Boston, London, Madrid, Rome, Lahore, Dubai) or to a single result when a field is left out, and the default is billed. Put filters into the input where the Actor takes them (HAR, Rightmove, Idealista, Domain, PropertyPal, Crexi); for URL-only Actors (Trulia, OnTheMarket, Immobiliare.it, Zameen, Immowelt) build the search URL from the patterns in the contract and filter the rows afterwards, so raise the cap a little (about 1.5 times) to leave room after filtering. Immowelt needs a search URL the user copies from immowelt.de; ask for it.

4. **Estimate the cost** with `references/price-table.md`: runs × start fee + rows × price per row. Rightmove counts per data type and per location, and adds USD 0.25 when the market report is on. Dubizzle listings must use `fetchDetails: true` (USD 0.036 each instead of USD 0.16).

5. **Ask before the first paid run.** Before the first run in a conversation, however small, tell the user in one short message which Actor you will run, that it is a paid Actor published by this plugin's author on Apify and billed to their Apify account, and the estimate, for example: "This runs Compass Real Estate Scraper, a paid Actor published by this plugin's author on Apify: about USD 0.11 for 20 homes for sale in Austin, TX, billed to your Apify account. Go ahead?" Wait for a yes. A request for listings ("houses for sale in Austin") is not a yes. If the user declines, do not run anything. After a yes, ask again before any run estimated above USD 0.50, before any Trulia run over 10 rows, and before anything above an amount the user approved. For more than 100 listings, suggest a 20-row sample first.

6. **Run the Actor.** Call the tool with the input from the contract; never add fields the contract does not list. Pass `callOptions.timeout` where the contract gives one (Compass about 120 seconds plus 6 per for-sale listing, 10 per rental or sold home; Dubizzle 120 plus 90 per listing; Land Registry 600). Start at most 3 runs at a time.

7. **Wait for every run to finish.** A tool response with status `RUNNING` or `READY` is not a result. Call `get-actor-run` with the `runId` and `waitSecs: 45`, repeat until the status is `SUCCEEDED`, `FAILED`, `ABORTED` or `TIMED-OUT`, up to 10 times (up to 20 for Compass runs over 30 listings and for Dubizzle, and tell the user it takes several minutes). Never report a run as done while it is still running, and never invent rows.

8. **Fetch the results**, whatever the status: `get-dataset-items` with the run's default `datasetId` and `limit` equal to the cap (at least 20), and the key-value record where the contract names one (`OUTPUT` for Trulia and Zameen, `SUMMARY` for Immowelt). A run can succeed with fewer rows than requested: the portal listed fewer homes, pages were blocked (not charged), or the user's maximum cost per run was reached. Read the rows' `warnings` and say which it was.

9. **Normalize, filter and deduplicate** with `references/property-schema.md`. Apply the user's filters to URL-only sources, drop rows outside the requested place, merge duplicates across sources and count them.

10. **Answer** as below, then offer the natural next step: sold prices and a market check for the area (`sold-price-check` skill), a neighborhood report for a shortlisted address (`neighborhood-report` skill), the listing agents' contacts (`agent-broker-leads` skill), or a CSV.

## Answer format

One table: Address (or area), Price (with currency and period), Beds, Baths, Size, Price per sq ft or m² (sale only), Type, Status, Agent (name and phone when the source gives them), Link. Sort by price unless the user asked otherwise. Show the first 25 rows in chat and say how many more are in the CSV. For a comparison of a few homes, use one column per home as described in `references/property-schema.md`.

Then one line: "Apify cost: about USD X for N listings in M runs, billed to your Apify account." Work it out from `references/price-table.md`. Never quote the usage or cost figures in a run response: they are Apify's internal platform usage, not the billed price.

Rules:
- Show prices as the source gives them, with the source's wording when the price is withheld ("Auction", "Contact agent", "Offers over"). Never fill in a price, size or bedroom count the row does not have.
- Keep currencies and rent periods apart; convert only when the user asks, and say how.
- Translate site-language labels (Piso, Trilocale, Wohnung) into English and keep the original in Notes when it matters.
- Listing agents' names and phones are business contacts and can be shown. A private seller's name and phone (Dubizzle `sellerType` owner, in any case) stay with that one listing: do not compile them.
- Listings are advertisements: say once that availability and price should be confirmed with the agent.

## When things go wrong

- The property-research server is not connected or a tool call returns an authorization error: the user signs in to Apify (a free account works) for this skill group with `hermes mcp login property-research` in a terminal, then retries. If they switched the group off, `hermes mcp enable property-research` turns it back on; do not turn it on for them.
- A tool named in the contract is missing from the server: the connection is older than the Actor list. Ask the user to disconnect and reconnect the property-research server.
- A run returns rows from the wrong city (Boston, London, Madrid, Rome, Lahore, Dubai): the place field was missing or not recognised, and the Actor used its default. Say so, do not present those rows as the answer, and rerun with the corrected place only after the user agrees, since the rows were charged.
- Idealista returns nothing for a location: the slug is wrong. Ask the user for an Idealista search URL and send it in `startUrls`.
- A run fails, or ends with no rows and a blocked message (`BLOCKED`, HTTP 403 or 503, "refused every attempt"): the portal refused the Actor on every route, and only the start fee was charged. HAR, Idealista and Zameen each did this in a test run on 2026-12-17. Say so, offer to retry later, and offer the next source in the routing table (Compass or Trulia for Texas; Immobiliare.it for Italy).
- Trulia, Idealista, Domain or Dubizzle return fewer rows with blocked-page warnings: the portal refused some pages and they were not charged. Report what came back and offer the next source in the routing table.
- The run reports a charge limit or "maximum cost per run": the user's Apify spending limit stopped it. Report the rows delivered and suggest raising the limit in Apify Console or a smaller run.
- Compass stops at the timeout with fewer rows: the rows saved so far were charged and are in the dataset. Report them and offer a second run with a longer `callOptions.timeout`.

## Approval and unattended runs

- Every call to the property-research server is a paid or account-level call. The package marks the server `untrusted`, so Hermes asks the user to approve each call. That prompt is separate from the yes this skill asks for: get the yes first, then make the call.
- **A call that needs approval cannot run unattended.** In a cron job, `hermes chat -q`, a gateway with no approver, or any other run where nobody can answer, Hermes refuses it. Do not retry it, look for another way to make it, or schedule it. Say that the run needs the user's approval in a live chat, and stop.
- If nobody is there to say yes, do not start a paid run, even when Hermes would let it through (a tool the user answered Always for, or approvals switched off).
