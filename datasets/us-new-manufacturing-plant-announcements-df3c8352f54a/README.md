# New Manufacturing Plants: US Plant Announcements from 6 States

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Manufacturing plant announcements from state economic development agencies, with company, location, stated investment and new jobs\.

[Get the full dataset for free](https://www.jsonify.com/datasets/us-new-manufacturing-plant-announcements-df3c8352f54a?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 3
- Last published: 2026-12-09T10:10:15.242250Z

## The brief

> I need this data: Manufacturing plant announcements from state economic development agencies, with company, location, stated investment and new jobs\.

Summary from the public dataset description.

## US New Manufacturing Plant Announcements / Announcements

180 total rows · 50 sampled · Output revision 7
Published: 2026-12-09T10:10:15.242250Z · Producing pipeline version: 3

[CSV sample](outputs/ffa86e28bc70/announcements-fe02680f2479/sample.csv) · [JSON sample](outputs/ffa86e28bc70/announcements-fe02680f2479/sample.json) · [Schema](outputs/ffa86e28bc70/announcements-fe02680f2479/schema.json)

| agency | announcement\_date | city | company\_name | county | first\_seen\_at | headline | industry |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Tennessee Department of Economic and Community Development | 2026\-11\-24 | Collinwood | C\-Wood Lumber | Wayne County | 2026\-12\-03 09:29:38\.552439\+00:00 | C\-Wood Lumber to Expand Wood Drying Presence in Wayne County | Lumber drying and processing |
| Louisiana Economic Development | 2026\-02\-26 | Shreveport | Akston | Caddo Parish | 2026\-12\-03 09:29:38\.552439\+00:00 | Akston Chooses Louisiana for Major Life Sciences Manufacturing Expansion | Biotechnology \(animal health manufacturing\) |
| Louisiana Economic Development | 2026\-06\-09 | Monroe | Faith Technologies Incorporated™ | Ouachita Parish | 2026\-12\-03 09:29:38\.552439\+00:00 | Faith Technologies Incorporated™ to Power Northeast Louisiana Growth With $80\.5 Million Investment | Electrical equipment manufacturing |
| Arkansas Economic Development Commission | 2026\-07\-31 | Heber Springs | James &amp; James LLC | None | 2026\-12\-03 09:29:38\.552439\+00:00 | James &amp; James Developing State\-of\-the\-Art Manufacturing Facility in Heber Springs, Arkansas | Hardwood furniture manufacturing |
| Tennessee Department of Economic and Community Development | 2026\-10\-19 | Memphis | ITT Goulds Pumps | Shelby County | 2026\-12\-03 09:29:38\.552439\+00:00 | ITT Goulds Pumps Announces Establishment of Tennessee Manufacturing, Distribution Presence in Shelby County | pump manufacturing and distribution |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| agency | text |
| announcement\_date | text |
| city | text |
| company\_name | text |
| county | text |
| first\_seen\_at | text |
| headline | text |
| industry | text |
| investment\_usd | double precision |
| jobs\_new | double precision |
| project\_type | text |
| row\_key | text |
| source\_url | text |
| state | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["existing"]
  n1["agencies"]
  n2["lists"]
  n3["merge"]
  n4["Announcements"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n0 --> n1
  n0 --> n2
  n0 --> n3
```

- **existing**: Published announcements with original observation times
- **agencies**: Start with the six selected state newsrooms\.
- **lists**: Read and checkpoint qualifying links in six independent state archives\.
- **merge**: Keep the first observation time and limit monthly additions\.
- **Announcements**: sink

## Version history

- 2026-12-03T10:08:15.797601Z: v1: Refresh the corrected dataset over a rolling 30\-day window, reuse saved releases, and recognize abbreviated dollar figures and jobs stated in thousands\.
- 2026-12-05T07:53:23.899736Z: v2: Keep individual press releases and remove out\-of\-scope projects from the saved announcements\.
- 2026-12-05T08:31:00.582330Z: v3: Keep the earliest saved announcement when a release refers to the same company using legal suffix or punctuation variants\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/us-new-manufacturing-plant-announcements-df3c8352f54a?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
