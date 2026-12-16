# Building Permit Data: Eight US Cities

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

A combined table of building permits from Chicago, New York City, Los Angeles, San Francisco, Austin, Seattle, Boston and Denver\. Includes permit type, work description, address and project value where published\.

[Get the full dataset for free](https://www.jsonify.com/datasets/us-building-permits-e1c447fbcc9c?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 6
- Last published: 2026-12-10T06:14:51.634134Z

## The brief

> I need this data: A combined table of building permits from Chicago, New York City, Los Angeles, San Francisco, Austin, Seattle, Boston and Denver\. Includes permit type, work description, address and project value where published\.

Summary from the public dataset description.

## US building permits / permits

47,665 total rows · 50 sampled · Output revision 23
Published: 2026-12-10T06:14:51.634134Z · Producing pipeline version: 6

[CSV sample](outputs/c9ef3e98e123/permits-f9b6938a67e1/sample.csv) · [JSON sample](outputs/c9ef3e98e123/permits-f9b6938a67e1/sample.json) · [Schema](outputs/c9ef3e98e123/permits-f9b6938a67e1/schema.json)

| work\_description | project\_value\_usd | address | city | state | issue\_date | contractor\_business\_name | permit\_type |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ePlan: Commercial Expedited Review \- \[PULBLIC PROJECT\] New Construction of Austin Convention Center \- Area 1\. | 812383209 | 500 E 3RD ST | Austin | TX | 2026\-10\-19 | JE Dunn Construction \*\*\*MAIN\*\*\* | Building Permit |
| ePlan: Commercial Expedited Review \- \[PULBLIC PROJECT\] New Construction of Austin Convention Center \- Area 2\. | 812383209 | 500 E 3RD ST | Austin | TX | 2026\-10\-19 | JE Dunn Construction \*\*\*MAIN\*\*\* | Building Permit |
| ePlan: Commercial Expedited Review \- \[PULBLIC PROJECT\] New Construction of Austin Convention Center \- Area 3\. | 812383209 | 500 E 3RD ST | Austin | TX | 2026\-10\-19 | JE Dunn Construction \*\*\*MAIN\*\*\* | Building Permit |
| ePlan: Commercial Expedited Review \- \[PULBLIC PROJECT\] New Construction of Austin Convention Center \- Area 4\. | 812383209 | 500 E 3RD ST | Austin | TX | 2026\-10\-19 | JE Dunn Construction \*\*\*MAIN\*\*\* | Building Permit |
| Interior removal &amp; build out for HVAC system &amp; related piping as shown on drawings\. Full EN package filed in BIS, application \# 340725941\.  No change in use, egress or occupancy\. | 187328440 | 210 JORALEMON STREET | New York | NY | 2026\-12\-08 | WELKIN MECHANICAL, LLC | Mechanical Systems |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| work\_description | text |
| project\_value\_usd | double precision |
| address | text |
| city | text |
| state | text |
| issue\_date | text |
| contractor\_business\_name | text |
| permit\_type | text |
| permit\_number | text |
| work\_type | text |
| zip\_code | text |
| permit\_status | text |
| new\_construction | boolean |
| housing\_units | integer |
| latitude | double precision |
| longitude | double precision |
| source\_name | text |
| source\_url | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["published"]
  n1["discover"]
  n2["read#95;cities"]
  n3["prepare#95;batches"]
  n4["collect#95;batches"]
  n5["monthly#95;limit"]
  n6["permits"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n0 --> n1
  n0 --> n1
```

- **published**: Previously published permits used for city and permit number deduplication\.
- **discover**: Plan the eight city sources using the initial date or a fourteen\-day overlap and previously saved permit identities\.
- **read\_cities**: Read each supplied public source, paginate issued permits, and count unreadable records\. Boston uses only its CSV download\.
- **prepare\_batches**: Deduplicate city and permit numbers and prepare small batches for privacy screening and saving\.
- **collect\_batches**: Screen free text for personal information and retain company names only, saving batches of up to one hundred permits\.
- **monthly\_limit**: Admit unseen permits within the fifty\-thousand monthly cap while preserving retry eligibility\.
- **permits**: One issued permit per city and permit number, without personal contact fields\.

## Version history

- 2026-11-03T07:58:52.490899Z: v1: Add a private Chicago building permit collection with source\-matched fields, new\-permit\-only updates, batch saving and a monthly limit\. Scheduling remains off\.
- 2026-11-03T08:09:06.157277Z: v2: Use the latest saved permit issue date as the strict cutoff for future updates, preserving the existing fields, exclusions and monthly cap\.
- 2026-11-06T07:39:15.477569Z: v3: Expanded to eight city permit sources with one unified table, company\-only contractors, weekly fourteen\-day checks and a 35,000 monthly cap\. Initial coverage remains open until source exhaustion and successful publication are verified\.
- 2026-11-06T07:56:38.278521Z: v4: Corrected San Francisco permit labels, Los Angeles work subtypes, Seattle units\-added mapping and combined New York work types\.
- 2026-11-10T13:04:40.523715Z: v5: Raised the monthly new\-permit limit from 35,000 to 50,000\. Existing sources, fields, Thursday schedule and fourteen\-day look\-back are unchanged\.
- 2026-11-26T06:25:33.754841Z: v6: Fixed updates stopping as permit tracking grows, while keeping the monthly limit and duplicate checks unchanged\.

## Recorded repairs

- 2026-11-26T06:21:14.679357Z: no change
- 2026-11-26T06:25:45.013215Z: repaired
- 2026-11-26T06:28:16.469471Z: repaired

[Get the full dataset for free](https://www.jsonify.com/datasets/us-building-permits-e1c447fbcc9c?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
