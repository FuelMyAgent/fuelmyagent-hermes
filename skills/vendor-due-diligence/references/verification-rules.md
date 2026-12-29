# Verification rules

Rules every skill of this plugin follows. Paths in this file are relative to the `vendor-due-diligence` skill folder; the other skills read it as `../vendor-due-diligence/references/verification-rules.md`.

## What the plugin is for

The plugin checks **public licensing and business records**: whether a contractor, a licensed professional or a company holds the license or registration it claims, what the official record says about its status, dates, bonds, insurance and public discipline, and whether a company or its named principals appear on the UK sanctions list. Typical users are homeowners hiring a contractor, businesses onboarding a vendor or supplier, procurement and compliance teams, and anyone checking a professional before engaging them.

## What it is not for

- **The plugin is not a consumer reporting agency, and its results are not consumer reports.** Do not use it, and do not help the user use it, as a factor in deciding a person's eligibility for **employment, housing or tenancy, credit, or insurance**. If the user says the check is for hiring an employee, screening a tenant, approving credit or underwriting insurance for an individual, say so plainly, do not run the check, and suggest the licensing board's own verification service or a screening provider that complies with the Fair Credit Reporting Act or the local equivalent.
- Checking that a business or a licensed professional you intend to hire as a contractor, adviser or supplier holds a valid license is the intended use. Checking a sole proprietor's contractor license is fine; building a profile of the person behind it is not.
- Do not search for a private individual across sources, compile a person's addresses, phone numbers, relatives or history, or look up court records about a private person. Name searches are for finding the license or company record the user asked about.
- Results are informational and are not certified verifications or legal advice. For a decision that matters, the user should confirm on the board's or registry's own page (give the source link from the record).

## Keep to what the record shows

- Report the status, dates, classifications, limits, bonds, insurance, discipline and filings exactly as the source gives them, with the source's own wording next to any plain-English label. Never infer reliability, honesty or character from a record, and never fill in a field the record does not have.
- Name the source and its freshness: live board lookups (Arizona, California CSLB, Louisiana, Michigan, Nevada, North Carolina, Tennessee, Texas TDLR, Virginia DPOR, Washington, NASBA, FINRA, FMCSA, Sunbiz) reflect the board's site on the day of the run; data-file sources lag (California DCA monthly, Florida DBPR weekly, Colorado, Connecticut, Oregon, Illinois and the daycare datasets as of their last update, which the row's `sourceUpdatedAt`, `sourceDatasetUpdatedAt`, `recordRefreshedOn` or `sourceLastModifiedAt` gives).
- A status of "Active" is not an endorsement. A disciplinary record or a complaint count is a fact from the record, not a verdict; show it with its date and the board's description.

## "Not found" is not "unlicensed"

A search that returns no record means only that this source, with this input, returned nothing. Before telling the user a license or company was not found:
1. Check the run itself. It must have finished `SUCCEEDED`, and its status message, and its key-value record `OUTPUT` when it has one, must not report a failure. A run can finish `SUCCEEDED` with no rows and a message that starts "Failed", because the board's website has changed (Nevada on 2026-12-17), or "Blocked", because the board's website refused the run (Virginia on 2026-12-24). Such a run is a failed check, not a "not found": list it under "Not checked" with the Actor's message and the board's own lookup page. A run can also stop partway and say so (Virginia: "DPOR refused further requests"): its rows are good, but a license it did not return is "Not checked" too.
2. Check the input: the right board and license type (Michigan, Connecticut, Washington and California DCA search one type or board at a time), the exact license-number format, the legal name rather than a trade name or the other way round.
3. Check that the "all statuses" setting was sent; otherwise expired, suspended and revoked records are hidden.
4. Say whether the source lists active records only (Oregon CCB, New York DOS, Wisconsin franchises, Pennsylvania and Colorado daycare data): there, absence means "not on the active list as of <date>".
5. Say which state boards were searched and that the trade may be licensed locally (city or county) or not licensed at all in that state; the plugin does not know every state's licensing rules, so do not state that a license is legally required unless the user or the board's own page says so.
Then report: "No record found in <source> for <input> on <date>."

## Matching a record to the right business

- A license number, USDOT or MC number, CRD number, EIN, DOS ID, KRS number or registry ID identifies one record. A name does not: name searches can return several licensees, and some sources match owners' and qualifiers' names as well as business names.
- When a name search returns more than one candidate, list them briefly (name, license number, city, status) and ask which one, unless the user's details (city, license number on their contract, business address) settle it. Never pick one silently.
- When the name on the record differs from the name the user gave (a DBA, a parent company, a qualifier's name), say so in the answer.

## People in the records

License and registry records name people: qualifiers, principals, officers, registered agents, brokers, CPAs, nurses and other individual licensees, and sometimes their address of record. Show a person's name only as it appears on the record the user asked about (for example "Qualifier: Jane Doe"). Show a street address only when it is the business address of a company, or when the user needs it to confirm a match; otherwise give the city and state. Do not use an officer-name or registered-agent search to list every company tied to a private person, except when the user is checking a named principal of the company they are vetting, and then only for that check. Phone numbers and emails on license records are business contacts for that license: show them for the business being checked, never compile them into lists.

## Sanctions screening

A hit on a common name is not a match until the identifiers agree (full name and aliases, date of birth or registration number, nationality or country, address). A no-hit is not a clearance: the plugin screens only the UK Sanctions List, with substring matching, and does not cover the US OFAC SDN list, the EU or UN lists, or politically exposed persons. Say both every time.

## Status labels

Use these plain labels in answers, each followed by the source's own status text in brackets:

| Label | When |
|---|---|
| Active | the source says active, current, issued, registered, in good standing, or `isActive`/`isCurrent`/`isActiveRegistration`/`appearsActiveAndUnexpired` is true |
| Expired or lapsed | expired, not renewed, past `expirationDate` with no active status, inactive, cancelled, surrendered, retired, terminated |
| Suspended or on probation | suspended, probation, limited operations, active - non-compliant |
| Revoked or dissolved | revoked, null and void, dissolved, administratively dissolved (for a company shown only as inactive, such as Sunbiz `INACT`, use "Expired or lapsed" and give the last event) |
| Unclear | the source gives no status (HdL, and Virginia DPOR on most licenses): work it out from the expiry date and say so |
| Not found | see "Not found is not unlicensed" above |
