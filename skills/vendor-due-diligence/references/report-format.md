# Vendor check report format

The layout of a vendor check, in chat or as a file. Paths in this file are relative to the `vendor-due-diligence` skill folder.

## Layout

```
# Vendor check: <vendor legal name>

Checked on <date> for <user's purpose, e.g. "kitchen remodel contract" or "supplier onboarding">.
Sources: <list of registries and boards searched>. Apify cost: about USD <x> (<n> runs, <m> records), billed to the user's Apify account.

## Summary

| Check | Result | Source |
|---|---|---|
| License | Active / Expired or lapsed / Suspended or on probation / Revoked or dissolved / Unclear / Not found / Not checked | <board, license number, link> |
| Company registration | ... | <registry, identifier, link> |
| Sanctions (UK list only) | No designation found / Possible match, needs review / Likely match | <terms screened> |
| Court opinions naming the company | None in the recent feed / <n> items | CourtListener |
| Other (bond, insurance, Form D, nonprofit status, franchise registration) | ... | ... |

Points to look at: <only facts from the records that need attention, each with its source: an expiry within 60 days, a status other than Active, a disciplinary action, a missing bond or workers' comp where the board publishes it, a name mismatch between the license and the contract, a possible sanctions match, an insolvency proceeding. "None found in the sources checked" when there are none.>

## License
<license card(s) from the contractor-license-check or professional-license-check skill>

## Company registration
<company card from the company-records-check skill>

## Sanctions screening
<per-name results from the sanctions-screening skill, with the scope line>

## Court opinions
<case name, court, date, link; or "No recent published opinions mentioning <name> in the CourtListener feed on <date>."; with the line that this is not a complete litigation history>

## Not checked
<checks the user declined, sources the plugin does not have for this state or country, and searches that failed, each with the official site the user can check by hand if known>

---
This report shows public licensing and business records as the sources published them on <date>. It is not a consumer report, a certified verification, a credit assessment or legal advice, and it must not be used to decide a person's employment, housing, credit or insurance eligibility. Confirm anything important on the source's own page.
```

## Rules for the summary

- One line per check, each with the plain status label from `references/verification-rules.md` and the source.
- "Points to look at" lists facts, never a verdict such as "safe", "trustworthy", "risky" or a score. Do not rank vendors.
- When the license holder's name, the registered company name and the name the user gave differ, say so in "Points to look at".
- Keep people's details to what the verification rules allow: names and titles as on the record, no home addresses.
