# Tech company careers data: AI and tech job postings dataset

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Explore job postings from public employer careers boards\. Export to CSV, Excel or Google Sheets\.

[Get the full dataset for free](https://www.jsonify.com/datasets/tech-ai-jobs-daily-a221b54cd808?action=get) — CSV or JSON · Email required

- Refresh: daily
- Active pipeline version: 5
- Last published: 2026-12-15T09:04:40.244677Z

## The brief

> I need this data: Explore job postings from public employer careers boards\. Export to CSV, Excel or Google Sheets\.

Summary from the public dataset description.

## Tech &amp; AI Job History / postings

186,153 total rows · 50 sampled · Output revision 28
Published: 2026-12-15T09:04:40.244677Z · Producing pipeline version: 5

[CSV sample](outputs/1ee398128fc6/postings-4d6282602ee9/sample.csv) · [JSON sample](outputs/1ee398128fc6/postings-4d6282602ee9/sample.json) · [Schema](outputs/1ee398128fc6/postings-4d6282602ee9/schema.json)

| job\_title | company | locations | workplace\_type | employment\_type | posted\_date | job\_url | department |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Deployment Strategist | Databricks | \["London, United Kingdom"\] | None | None | 2026\-11\-26T06:57:02\-05:00 | [https://databricks\.com/company/careers/open\-positions/job?gh\_jid=8960958002](<https://databricks.com/company/careers/open-positions/job?gh_jid=8960958002>) | \["Professional Services Operations"\] |
| Recruiting Coordinator, Tokyo | OpenAI | \["Tokyo, Japan"\] | Hybrid | \["Full\-time"\] | 2026\-11\-24T18:33:15\.061\+00:00 | [https://jobs\.ashbyhq\.com/openai/10a7b54a\-4309\-4e01\-a20b\-e35a03b5462f](<https://jobs.ashbyhq.com/openai/10a7b54a-4309-4e01-a20b-e35a03b5462f>) | \["People"\] |
| Staff Software Engineer \- Backend   | Databricks | \["Aarhus, Denmark"\] | None | None | 2024\-09\-17T14:46:03\-04:00 | [https://databricks\.com/company/careers/open\-positions/job?gh\_jid=7642799002](<https://databricks.com/company/careers/open-positions/job?gh_jid=7642799002>) | \["Engineering \- Pipeline"\] |
| Technical Program Manager, RL Research | Anthropic | \["San Francisco, CA", "New York City, NY"\] | On\-Site | None | 2026\-08\-05T17:06:57\-04:00 | [https://job\-boards\.greenhouse\.io/anthropic/jobs/5380327008](<https://job-boards.greenhouse.io/anthropic/jobs/5380327008>) | \["Technical Program Management"\] |
| Staff Data Scientist \- Ads Measurement, Signals, Privacy | Reddit | \["Remote \- United States"\] | Remote | None | 2026\-07\-17T12:15:48\-04:00 | [https://job\-boards\.greenhouse\.io/reddit/jobs/8072076](<https://job-boards.greenhouse.io/reddit/jobs/8072076>) | \["Data Science"\] |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| job\_title | text |
| company | text |
| locations | jsonb |
| workplace\_type | text |
| employment\_type | jsonb |
| posted\_date | text |
| job\_url | text |
| department | jsonb |
| team | text |
| remote\_flag | boolean |
| first\_seen\_date | text |
| last\_updated\_date | text |
| capture\_date | text |
| locations\_source | jsonb |
| employment\_type\_source | text |
| job\_id | text |

## Tech &amp; AI Job History / captures

700 total rows · 50 sampled · Output revision 28
Published: 2026-12-15T09:04:40.244677Z · Producing pipeline version: 5

[CSV sample](outputs/1ee398128fc6/captures-2d9457560f11/sample.csv) · [JSON sample](outputs/1ee398128fc6/captures-2d9457560f11/sample.json) · [Schema](outputs/1ee398128fc6/captures-2d9457560f11/schema.json)

| company | posting\_count | platform | capture\_date | board\_url | complete | note |
| --- | --- | --- | --- | --- | --- | --- |
| Figma | 143 | Greenhouse | 2026\-11\-19T16:31:15\.157852\+00:00 | [https://job\-boards\.greenhouse\.io/figma](<https://job-boards.greenhouse.io/figma>) | True | None |
| Discord | 29 | Greenhouse | 2026\-11\-23T09:10:07\.650156\+00:00 | [https://job\-boards\.greenhouse\.io/discord](<https://job-boards.greenhouse.io/discord>) | True | None |
| Cohere | 112 | Ashby | 2026\-12\-07T09:01:22\.512846\+00:00 | [https://jobs\.ashbyhq\.com/cohere](<https://jobs.ashbyhq.com/cohere>) | True | None |
| Vercel | 86 | Greenhouse | 2026\-11\-19T16:31:15\.157852\+00:00 | [https://job\-boards\.greenhouse\.io/vercel](<https://job-boards.greenhouse.io/vercel>) | True | None |
| Brex | 264 | Greenhouse | 2026\-12\-09T09:00:36\.916668\+00:00 | [https://job\-boards\.greenhouse\.io/brex](<https://job-boards.greenhouse.io/brex>) | True | None |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| company | text |
| posting\_count | integer |
| platform | text |
| capture\_date | text |
| board\_url | text |
| complete | boolean |
| note | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["companies"]
  n1["load#95;companies"]
  n2["collect"]
  n3["separate"]
  n4["posting#95;rows"]
  n5["postings"]
  n6["capture#95;rows"]
  n7["captures"]
  n1 --> n2
  n2 --> n3
  n4 --> n5
  n6 --> n7
  n0 --> n1
  n3 --> n6
  n3 --> n4
  n0 --> n1
```

- **companies**: The 25 public employer boards to capture each day\.
- **load\_companies**: Read the company watchlist and give this capture one Lisbon timestamp\.
- **collect**: Read every listed posting from each public employer board, keeping only job\-related fields\.
- **separate**: Separate job snapshots from company capture counts, including empty boards\.
- **posting\_rows**: Unpack normalized postings for the append\-only daily history\.
- **postings**: Every job observed in each complete capture, with stable job identity and first\-seen date\.
- **capture\_rows**: Record successful counts for all companies so an empty board is distinguishable from a failed capture\.
- **captures**: One successful inventory count per company and capture\.

## Version history

- 2026-11-19T16:24:56.087118Z: v1: Created daily job history for 25 tech and AI companies with structured locations, consistent employment categories and first\-seen tracking\.
- 2026-12-01T09:16:05.992897Z: v2: Confirm Cursor’s empty inventory on its official careers page when its former board is missing\.
- 2026-12-01T15:18:11.935373Z: v3: Collect Cursor roles from its official careers page and mark all zero counts incomplete\.
- 2026-12-02T11:15:35.143678Z: v4: Cursor’s daily count now comes from its live embedded Ashby board\. Empty counts remain flagged as incomplete\.
- 2026-12-05T10:12:24.294825Z: v5: Cursor stays in the daily panel\. Its captures now explain when the former job board has been reassigned or has no public listings\.

## Recorded repairs

- 2026-12-01T09:06:17.035744Z: no change
- 2026-12-01T09:16:22.463654Z: repaired
- 2026-12-01T09:17:17.956199Z: repaired

[Get the full dataset for free](https://www.jsonify.com/datasets/tech-ai-jobs-daily-a221b54cd808?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
