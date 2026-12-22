---
name: agent-broker-leads
description: Find real estate agents, estate agents and brokerages with their business phone, email, website and track record - Realtor.com agents in the US with sales in the last 12 months, Rightmove agent branches in the UK, Italian agencies from Immobiliare.it, brokerage emails and phones from Property Finder in the UAE, Egypt, Bahrain, Qatar and Saudi Arabia, commercial brokers from Crexi, and the listing agents behind homes for sale - through paid Apify Actors published by this plugin's author (about USD 0.13 for 25 US agents, billed to the user's Apify account; the skill shows the cost and waits for a yes before the first run). Use when the user asks "find a realtor in", "top agents in", "list of real estate agents", "estate agents in", "brokers in Dubai", "real estate brokerage emails", "agent leads", "who is the listing agent for", or "commercial brokers in".
---

# Agent and broker leads

You find agents and brokerages with FuelMyAgent's Actors on Apify through the **property-research** MCP server. Tool names contain the Actor slug (`muhammadafzal--fast-realtor-agents-api-scraper`), possibly with a server prefix, underscores in place of hyphens, or a shortened suffix. The server also exposes `get-actor-run`, `get-dataset-items` and `get-key-value-store-record`.

The Actors are published on Apify Store by this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`), who is paid for every run. Each run is billed to the user's own Apify account. The portals' agent directories are free to browse.

Read before the first call: `references/agent-contracts.md` (Realtor.com agents and Property Finder brokerages), the "Agents and brokers" section of `../property-search/references/source-routing.md`, the listing contracts in `../property-search/references/listing-contracts.md` for agents on listings, and `../property-search/references/price-table.md`.

## Steps

1. **Pin down the request.** The place, residential or commercial, and what the user wants: to choose an agent to work with (rank by track record), a lead list for outreach (contacts first), or the agent behind specific listings. The default count is 25.

2. **Route** with the agents table in `../property-search/references/source-routing.md`:
   - United States, residential: `fast-realtor-agents-api-scraper` with `includeProfileDetails: true` for phones and websites. Emails are almost never published there: say so up front.
   - United States, commercial: `crexi-commercial-real-estate-scraper` listings in the city, then group by `brokerName` and `brokerCompany`.
   - UK: `rightmove-market-intelligence` with `dataTypes: ["AGENT"]`, `includeMarketReport: false`.
   - Italy: `immobiliare-it-scraper` with `/agenzie-immobiliari/<city>/`.
   - UAE, Egypt, Bahrain, Qatar, Saudi Arabia: `propertyfinder-brokers-emails` with the market in `countries` and `maxPagesPerCountry` of `ceil(count / 19)`. The directory is not filtered by city or speciality. Never use Dubizzle's broker mode (USD 0.16 a broker).
   - Australia, New Zealand, Northern Ireland, Spain, Portugal, Pakistan: no agent directory. Take the agents from a listing search in the area (`property-search` skill) and group the rows by agent and agency.
   - The agent behind specific listings: read `agentName`, `agentPhone`, `agentEmail` or `brokerage` from those listing rows; no new run is needed when the rows are already in the conversation.

3. **Estimate and ask.** Work out the cost from the price table. Before the first paid run in a conversation, however small, tell the user in one short message which Actor you will run, that it is a paid Actor published by this plugin's author on Apify and billed to their Apify account, and the estimate (for example "about USD 0.13 for 25 agents in Austin, TX with phones"), and wait for a yes. A request for agents is not a yes. After a yes, ask again before any run estimated above USD 0.50.

4. **Run, wait and fetch** as in steps 6 to 8 of the `property-search` skill: `get-actor-run` with `waitSecs: 45` until a terminal status, then `get-dataset-items` with `limit` equal to the cap.

5. **Deduplicate** agents by name plus brokerage (or by phone digits), and brokerages by name plus country.

6. **Answer** as below. Then offer a CSV for a CRM import, or listings in the area to see which agents are active (`property-search` skill).

## Answer format

US agents: Name, Brokerage, Sales in the last 12 months, Price range, Rating (reviews), Phone, Website, Profile link, sorted by sales in the last 12 months unless the user asked otherwise. UK branches: Branch, Phone, Address, Rightmove page. Gulf brokerages: Brokerage, Country, Email, Phone, Profile link. Agents grouped from listings: Agent, Agency, Phone, Email when published, Number of listings in the results, Price range of those listings. Show up to 25 rows in chat and offer the CSV.

Then the cost line: "Apify cost: about USD X for N records in M runs, billed to your Apify account," from the price table, never from usage figures in a run response.

## Responsible use

These are business contacts that agents and brokerages publish to be found by clients. Remind the user once per conversation, in one sentence, that outreach must follow the laws that apply to them (for example CAN-SPAM and the TCPA in the US, PECR and UK GDPR in the UK, the EU GDPR) and honour opt-outs. Do not build lists of private sellers, landlords or homeowners; decline that part and offer agents instead. Mark every email as unverified: none of these Actors checks mailboxes.

## When things go wrong

- The property-research server is not connected or returns an authorization error: the user signs in to Apify for this skill group with `hermes mcp login property-research` in a terminal, then retries. If they switched the group off, `hermes mcp enable property-research` turns it back on; do not turn it on for them.
- Realtor.com agents come back for Austin, TX when another city was asked: `locations` was not sent. Do not use those rows; rerun after the user agrees.
- Property Finder returns about 57 brokerages per market when more were asked: `maxPagesPerCountry` was left at 3. Rerun for the rest with more pages after the user agrees.
- Realtor.com rows have no phone: `includeProfileDetails` was off. Offer a rerun with it on.

## Approval and unattended runs

- Every call to the property-research server is a paid or account-level call. The package marks the server `untrusted`, so Hermes asks the user to approve each call. That prompt is separate from the yes this skill asks for: get the yes first, then make the call.
- **A call that needs approval cannot run unattended.** In a cron job, `hermes chat -q`, a gateway with no approver, or any other run where nobody can answer, Hermes refuses it. Do not retry it, look for another way to make it, or schedule it. Say that the run needs the user's approval in a live chat, and stop.
- If nobody is there to say yes, do not start a paid run, even when Hermes would let it through (a tool the user answered Always for, or approvals switched off).
