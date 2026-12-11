# Tech company careers data: AI and tech job postings dataset

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Explore job postings from public employer careers boards\. Export to CSV, Excel or Google Sheets\.

[Get the full dataset for free](https://www.jsonify.com/datasets/tech-ai-jobs-daily-a221b54cd808?action=get) — CSV or JSON · Email required

- Refresh: daily
- Active pipeline version: 5
- Last published: 2026-12-10T09:02:13.395779Z

## The brief

> I need this data: Explore job postings from public employer careers boards\. Export to CSV, Excel or Google Sheets\.

Summary from the public dataset description.

## Tech &amp; AI Job History / postings

152,830 total rows · 50 sampled · Output revision 23
Published: 2026-12-10T09:02:13.395779Z · Producing pipeline version: 5

[CSV sample](outputs/1ee398128fc6/postings-4d6282602ee9/sample.csv) · [JSON sample](outputs/1ee398128fc6/postings-4d6282602ee9/sample.json) · [Schema](outputs/1ee398128fc6/postings-4d6282602ee9/schema.json)

| capture\_date | company | department | employment\_type | employment\_type\_source | first\_seen\_date | job\_id | job\_title |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2026\-11\-27T09:01:11\.903526\+00:00 | Databricks | \["Professional Services Operations"\] | None | None | 2026\-11\-27 | 8960958002 | Deployment Strategist |
| 2026\-11\-30T09:07:07\.438615\+00:00 | OpenAI | \["People"\] | \["Full\-time"\] | FullTime | 2026\-11\-30 | 10a7b54a\-4309\-4e01\-a20b\-e35a03b5462f | Recruiting Coordinator, Tokyo |
| 2026\-11\-24T09:00:37\.017012\+00:00 | Databricks | \["Engineering \- Pipeline"\] | None | None | 2026\-11\-19 | 7642799002 | Staff Software Engineer \- Backend   |
| 2026\-12\-01T15:18:28\.114862\+00:00 | Anthropic | \["Technical Program Management"\] | None | None | 2026\-11\-19 | 5380327008 | Technical Program Manager, RL Research |
| 2026\-12\-06T09:04:45\.542899\+00:00 | Reddit | \["Data Science"\] | None | None | 2026\-11\-19 | 8072076 | Staff Data Scientist \- Ads Measurement, Signals, Privacy |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| capture\_date | text |
| company | text |
| department | jsonb |
| employment\_type | jsonb |
| employment\_type\_source | text |
| first\_seen\_date | text |
| job\_id | text |
| job\_title | text |
| job\_url | text |
| last\_updated\_date | text |
| locations | jsonb |
| locations\_source | jsonb |
| posted\_date | text |
| remote\_flag | boolean |
| team | text |
| workplace\_type | text |

## Tech &amp; AI Job History / captures

575 total rows · 50 sampled · Output revision 23
Published: 2026-12-10T09:02:13.395779Z · Producing pipeline version: 5

[CSV sample](outputs/1ee398128fc6/captures-2d9457560f11/sample.csv) · [JSON sample](outputs/1ee398128fc6/captures-2d9457560f11/sample.json) · [Schema](outputs/1ee398128fc6/captures-2d9457560f11/schema.json)

| board\_url | capture\_date | company | complete | note | platform | posting\_count |
| --- | --- | --- | --- | --- | --- | --- |
| [https://job\-boards\.greenhouse\.io/figma](<https://job-boards.greenhouse.io/figma>) | 2026\-11\-19T16:31:15\.157852\+00:00 | Figma | True | None | Greenhouse | 143 |
| [https://job\-boards\.greenhouse\.io/discord](<https://job-boards.greenhouse.io/discord>) | 2026\-11\-23T09:10:07\.650156\+00:00 | Discord | True | None | Greenhouse | 29 |
| [https://jobs\.ashbyhq\.com/cohere](<https://jobs.ashbyhq.com/cohere>) | 2026\-12\-07T09:01:22\.512846\+00:00 | Cohere | True | None | Ashby | 112 |
| [https://job\-boards\.greenhouse\.io/vercel](<https://job-boards.greenhouse.io/vercel>) | 2026\-11\-19T16:31:15\.157852\+00:00 | Vercel | True | None | Greenhouse | 86 |
| [https://job\-boards\.greenhouse\.io/brex](<https://job-boards.greenhouse.io/brex>) | 2026\-12\-09T09:00:36\.916668\+00:00 | Brex | True | None | Greenhouse | 264 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| board\_url | text |
| capture\_date | text |
| company | text |
| complete | boolean |
| note | text |
| platform | text |
| posting\_count | integer |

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
