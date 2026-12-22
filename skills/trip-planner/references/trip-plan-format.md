# Trip plan format

How a trip plan is laid out, in chat and as a Markdown file. Paths in this file are relative to the `trip-planner` skill folder; the other skills read it as `../trip-planner/references/trip-plan-format.md`. Fare tables follow `../fare-compare/references/fare-format.md`; the fetched-time, not-a-booking and people rules are in `../fare-compare/references/travel-rules.md`.

## File

`trip-<destination>-<YYYY-MM-DD>.md` in the working folder, where the date is the first travel date; the fares go beside it as `fares-<origin>-<destination>-<YYYY-MM-DD>.csv` (columns as in `../fare-compare/references/fare-format.md`). Never write names, contact, passport or payment details into either file.

## Sections, in order

1. **Title and summary**: "Trip plan: <origin> to <destination>, <dates>, <passenger counts>". Two to four lines: the cheapest and fastest way there and back, a stay suggestion with its rating, and any active GDACS alert. Then: "Prepared <date and time with zone>. Prices are snapshots, not bookings or guarantees. Nothing has been booked or paid for."
2. **Getting there and back**: the "Cheapest by mode" table for the outbound date and for the return date, with Fetched lines; operators searched and modes not covered; the cheapest-day calendar when dates were flexible. Link to the CSV for all options.
3. **Where to stay**: the hostels table and the hotel ratings table from the `stay-finder` skill, with their fetched lines and the "price ranges without dates" note.
4. **Where to eat**: the restaurant tables from the `restaurant-finder` skill.
5. **Things to do**: events on the travel dates by day, trails and attractions, from the `activity-finder` skill.
6. **Road trip charging** (only for a trip by electric car): the per-stop tables from the `ev-charging-check` skill and the gaps.
7. **Travel alerts**: GDACS alerts for each destination country (or "No active orange or red GDACS alerts for <country> at <time>") with the caveat in `references/travel-alerts-contract.md`.
8. **Day by day** (only when the user asked for an itinerary): a short outline per day that places events by their date and time and hikes on free days. It uses only rows above; it invents no opening hours, distances or travel times between places, and marks anything it assumes.
9. **Before you book**: a checklist: confirm fares and times on each operator's site; check room availability and prices for your dates; check event tickets and opening hours; check travel advice and entry rules for the destination with official sources (this plugin does not look them up); and confirm chargers in a live app.
10. **Sources and cost**: one line per Actor run (Actor, input in short, rows, fetched time), what was not searched and why, and "Apify cost: about USD X for N rows in M runs, billed to your Apify account," worked out from `../fare-compare/references/price-table.md`.

Leave out a section the user did not ask for, and say which parts were skipped (for example to stay inside a budget).

## In chat

The same sections, shorter: the summary, the "Cheapest by mode" tables, the top 5 stays, 5 restaurants, the events on the dates, the alerts line, the cost line, and the file path when a file was written.
