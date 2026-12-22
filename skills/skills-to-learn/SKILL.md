---
name: skills-to-learn
description: Turn the skills a target role asks for into a short list of edX courses to learn them - from the skills found in job postings (by the salary-research skill or given by the user) to edX courses per skill with provider, level, length and weekly effort - through a paid Apify Actor published by this plugin's author (about USD 0.06 for 10 courses on one skill, billed to the user's Apify account; the skill shows the cost and waits for a yes before the first run). Use when the user asks "what should I learn to become a data engineer", "courses for the skills these jobs want", "how do I close the skills gap for this role", "edX courses for machine learning", "learning plan for a career change into DevOps", or wants courses matched to the skills employers ask for.
---

# Skills to learn

You match the skills employers ask for to edX courses, with FuelMyAgent's edX Actor on Apify through the **job-market-data** MCP server. The tool name contains the Actor slug (`muhammadafzal--edx-course-scraper`), possibly with a server prefix, underscores in place of hyphens, or a shortened suffix. The server also exposes `get-actor-run` and `get-dataset-items`.

The Actor is published on Apify Store by this plugin's author (FuelMyAgent; the Store shows the publisher as Muhammad Afzal, user `muhammadafzal`), who is paid for every run. Each run is billed to the user's own Apify account. The user can also browse edX by hand, without Apify.

Read before the first call: `references/course-contract.md` (the edX input, topic slugs and output), `../job-search/references/price-table.md` and `../salary-research/references/salary-method.md` (how skills are counted from postings).

## Steps

1. **Get the skills.** Use the skills list from a `salary-research` answer in this conversation, a list the user gives, or skills the user reads off postings they have. If there is none, offer to run the `salary-research` skill for the role first (its own cost and consent apply), or ask the user to list the skills. Ask which skills the user already has, and drop those.

2. **Pick up to three skills** to start with, the most asked for first, and map each to an edX topic slug from `references/course-contract.md` (`python`, `machine-learning`, `data-analysis`, `computer-science`, `excel`, and so on). For a skill with no known slug, use `searchQuery` with `"topic": ""`, and say the Actor may not find a topic page for it.

3. **Estimate and ask before the first paid run.** One run per skill, 10 courses each by default. Tell the user in one short message that this runs edX Courses Scraper, a paid Actor published by this plugin's author on Apify, billed to their Apify account, and the estimate, for example: "This runs edX Courses Scraper, a paid Actor published by this plugin's author on Apify: 10 courses each for Python, SQL and Airflow, about USD 0.17, billed to your Apify account. Go ahead?" Wait for a yes; a question about what to learn is not a yes.

4. **Run** with `topic` (or `searchQuery` and `"topic": ""`), `maxResults` and `includeDetails: true`; always send the topic, because the Actor's default topic ("python") is billed. Start at most 3 runs at a time. **Wait** with `get-actor-run` (`waitSecs: 45`, up to 10 times) until a terminal status, then fetch with `get-dataset-items`. Never invent courses.

5. **Choose and answer.** Per skill, pick three to five courses that fit the user's level (Beginner first for a new skill), mixing providers, and show them as below.

## Answer format

```
## Courses for <role>: <skills>

### <Skill> (asked for in <x>% of the <role> postings in the sample)   <- when the share is known
| Course | Provider | Level | Length | Effort | Type | Link |
```

Then: "edX does not publish prices, ratings or start dates in this data: check each course page for cost and dates. Apify cost: about USD X for N courses in M runs, billed to your Apify account." from the price table, never from a run's usage figures.

Rules:
- Show only what the rows give; never rate a course, invent a price, or say a course guarantees a job.
- Courses are a suggestion for learning the skill, not advice that a role needs a particular certificate.

## When things go wrong

- The job-market-data server is not connected or returns an authorization error: the user signs in to Apify for this skill group with `hermes mcp login job-market-data` in a terminal, then retries. If they switched the group off, `hermes mcp enable job-market-data` turns it back on; do not turn it on for them.
- A skill returns no courses: there is no edX topic page for it. Say so and suggest a broader topic (for example `data-analysis` for a specific BI tool).
- Python courses come back for another skill: the topic was not sent and the Actor used its default. Leave them out and tell the user the run was charged.

## Approval and unattended runs

- Every call to the job-market-data server is a paid or account-level call. The package marks the server `untrusted`, so Hermes asks the user to approve each call. That prompt is separate from the yes this skill asks for: get the yes first, then make the call.
- **A call that needs approval cannot run unattended.** In a cron job, `hermes chat -q`, a gateway with no approver, or any other run where nobody can answer, Hermes refuses it. Do not retry it, look for another way to make it, or schedule it. Say that the run needs the user's approval in a live chat, and stop.
- If nobody is there to say yes, do not start a paid run, even when Hermes would let it through (a tool the user answered Always for, or approvals switched off).
