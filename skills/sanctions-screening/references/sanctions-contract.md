# Sanctions Actor contract

The UK sanctions Actor, read on 2026-12-17 from its live schema and given one small test run through this contract the same day. A three-row screen took about 80 seconds, because every run downloads the whole list, so keep waiting with `get-actor-run`. Paths in this file are relative to the `sanctions-screening` skill folder. Prices are in `../vendor-due-diligence/references/price-table.md`. The tool name is `muhammadafzal--uk-hm-treasury-sanctions-scraper`, possibly with a server prefix, underscores or a shortened suffix.

---

## UK Sanctions List: `uk-hm-treasury-sanctions-scraper`

Downloads the live UK government sanctions file, the UK Sanctions List (successor to the OFSI consolidated list), in one request per run and returns **one row per name, alias and address** of each designation, with optional text search and filters. The full list is about 19,900 rows (October 2026), more than one run can return. The slug still says "HM Treasury"; the data is the current UK Sanctions List.

Input, screening one name:
```json
{"searchTerm": "Ivanov", "maxResults": 50}
```
By designation ID: `{"uniqueIds": ["RUS0260"], "maxResults": 20}`. Entities only: `{"searchTerm": "Petrochem", "designationTypes": ["Entity"], "maxResults": 50}`.
- `searchTerm`: case-insensitive **substring** match across names, identifiers, addresses and related fields. No fuzzy matching, transliteration or match score. **Empty scans the whole list** and bills up to `maxResults` rows: always send a term or an ID.
- `uniqueIds`: exact UK Sanctions List IDs (for example `RUS0260`). Other identifiers (UN reference, passport, IMO ship number) only through `searchTerm`.
- `designationTypes`: exact values such as `Individual`, `Entity`, `Ship`. `regimes`: exact regime names, for example "The Russia (Sanctions) (EU Exit) Regulations 2019". `sanctionsImposed`: matches the **whole** pipe-joined value (`Asset freeze|Travel Ban`), so prefer `searchTerm` for partial matches. `entityTypes`: exact source values. None of these has a fixed list in the schema.
- `maxResults`: default 100, maximum 5,000. **If the number of rows equals the cap, the screen was cut short**: say so and rerun with a higher cap or a narrower term.
- `requestDelayMs`: default 250.

Dataset row:
- Designation: `uniqueId`, `ofsiGroupId`, `unReferenceNumber`, `regimeName`, `designationType`, `designationSource`, `sanctionsImposed`, `dateDesignated`, `lastUpdated`, `reportDate`, `statementOfReasons`, `otherInformation`.
- Names: `name` (the name fields combined; the order of the parts is not documented), `nameParts` {name1 to name6}, `nameType` (primary name or alias), `aliasStrength`, `title`, `nonLatinName`.
- Identifiers and details: `entityType`, `address`, `postalCode`, `country`, `phoneNumber`, `website`, `emailAddress`, `dateOfBirth`, `nationalities`, `nationalIdentifier`, `passportNumber`, `position`, `gender`, `townOfBirth`, `countryOfBirth`, `shipDetails` {imoNumber, currentOwnerOperator, currentFlag, typeOfShip, tonnage, length, yearBuilt, hin}.
- `sourceUrl`.

Only `reportDate`, `lastUpdated`, `uniqueId`, `ofsiGroupId`, `unReferenceNumber` and `name` have descriptions in the schema; the other meanings come from the field names.

## Building the search term

- Because matching is substring-only and the order of name parts is not documented, search the most distinctive token: for a company, a distinctive word of its name without the legal suffix ("Petrochem", not "Petrochem Trading LLC"); for a person, the surname. Then match the full name, aliases and identifiers in the rows yourself.
- A short or common token (a two-letter word, "Trading", "Global", "Smith") returns hundreds of rows: pick a longer token, or add `designationTypes`.
- Transliterated names vary (Mohammed, Muhammad, Mohamed). Run one search per common spelling only when the user agrees to the extra runs.
- A broad term such as a country name also matches regime names and addresses.

## Reading the rows

Group the rows by `uniqueId`: one designation has several rows (primary name, aliases, addresses). Compare each designation with the company or person being screened on full name and aliases, date of birth or registration details, nationality or country, and address. Classify each as:
- **Likely match**: name and at least one identifier agree.
- **Possible match, needs review**: the name agrees but no identifier can be compared.
- **Not a match**: an identifier clearly differs (for example an individual designation when screening a company, or a different date of birth or country).
Never declare a person or company sanctioned on a name alone.
