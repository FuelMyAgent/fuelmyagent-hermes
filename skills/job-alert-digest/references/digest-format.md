# Digest format

The saved-search file and the digest layout. Paths in this file are relative to the `job-alert-digest` skill folder. Inputs come from `../job-search/references/job-board-contracts.md` and `../company-hiring-check/references/company-contracts.md`; costs from `../job-search/references/price-table.md`.

## Saved search file

One JSON file per saved search, in the user's working folder: `job-digest-<name>.json` (`<name>` lowercase with hyphens, for example `remote-python-europe`). In a chat app without a working folder, give the user the file to download and ask them to attach it next time.

```json
{
  "name": "remote-python-europe",
  "description": "Remote Python backend jobs open to Europe, mid or senior",
  "createdOn": "2026-12-17",
  "runs": [
    {"actor": "we-work-remotely-jobs-scraper", "input": {"feedUrls": ["https://weworkremotely.com/categories/remote-programming-jobs.rss"], "searchTerms": ["python"], "maxResults": 30, "includeDescriptionHtml": false}, "dateField": "postedWithinDays"},
    {"actor": "nofluffjobs-scraper", "input": {"keywords": ["Python"], "region": "pl", "categories": ["backend"], "seniority": ["Mid", "Senior"], "remoteOnly": true, "maxResults": 30}, "dateField": null}
  ],
  "filters": {"titleMustInclude": ["python"], "titleExclude": ["junior", "intern"], "minPay": null},
  "approvedBudgetPerRunUsd": 0.20,
  "lastRunOn": "2026-12-17",
  "seen": {
    "nofluffjobs-scraper:senior-python-developer-acme-warszawa": {"firstSeen": "2026-12-17", "lastSeen": "2026-12-17", "title": "Senior Python Developer", "company": "Acme", "pay": "PLN 25,000-30,000 a month (B2B)", "url": "https://nofluffjobs.com/job/senior-python-developer-acme-warszawa"}
  },
  "history": [{"date": "2026-12-17", "returned": 52, "new": 52, "estimatedCostUsd": 0.14}]
}
```

- `runs`: the exact Actor inputs, so every re-run asks the same question. Always include the search field and the cap.
- `dateField`: the input field that limits a re-run to recent postings, or null when the Actor has none:

| Actor | Date field and value for a re-run |
|---|---|
| `dice-jobs-scraper` | `datePostedDays`: days since `lastRunOn` plus 1, at most 30 |
| `glassdoor-jobs-scraper` | `daysOld`: days since `lastRunOn` plus 1, at most 90 |
| `stepstone-jobs-scraper` | `datePosted`: `24h` for a daily digest, `week` for a weekly one, `month` otherwise |
| `naukri-jobs-scraper` | `freshnessDays`: days since `lastRunOn` plus 1, at most 30 |
| `we-work-remotely-jobs-scraper` | `postedWithinDays`: days since `lastRunOn` plus 1 |
| `ashby-jobs-api` | `publishedAfter`: `lastRunOn` as YYYY-MM-DD (only for a "new roles" digest; leave it out to see the whole board) |
| the others | none: the cap applies to all current postings, and new ones are found by comparing with `seen` |

- `seen`: key `<actor>:<jobId>` (or the job URL when a row has no ID), with first and last seen dates and the short card. Keep it to the fields shown above: no description, no contact fields. Drop entries not seen for 90 days.
- `approvedBudgetPerRunUsd`: the amount the user approved for one re-run. Re-runs above it need a new yes.

## Digest layout

```
## Job digest: <description> (<date>)

<n> new since <lastRunOn> · <m> seen before and still listed · searched <sources>

### New
| Title | Company | Location | Work mode | Pay | Posted | Source | Link |

### Changed (seen before)
<title, company: pay was X, now Y> (only when a re-read row shows a different pay or work mode)

### No longer listed
<only for company boards read in full (Greenhouse, Ashby without publishedAfter): title, company, first seen; omit for capped searches, where a missing job may only have fallen outside the cap>

Apify cost: about USD X for this run, billed to your Apify account. Saved search: job-digest-<name>.json
```

When the digest is saved as a file, name it `job-digest-<name>-<YYYY-MM-DD>.md` in the same folder.
