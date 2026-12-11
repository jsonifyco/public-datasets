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

| row\_key | state | agency | announcement\_date | company\_name | project\_type | industry | city |
| --- | --- | --- | --- | --- | --- | --- | --- |
| b439bc0673efeb78c89b0bbf75f4cc7266c4c9234464eead38502a34885c608d | TN | Tennessee Department of Economic and Community Development | 2026\-11\-24 | C\-Wood Lumber | expansion | Lumber drying and processing | Collinwood |
| 4d2a1d13803f92b26b10eb2a3157726ee3a68caf60be17512b1f999ede5e7236 | LA | Louisiana Economic Development | 2026\-02\-26 | Akston | new | Biotechnology \(animal health manufacturing\) | Shreveport |
| 42c3bd38d5dc860ddd1e0c49d6d0625755034259c9351d6178266729060fee9e | LA | Louisiana Economic Development | 2026\-06\-09 | Faith Technologies Incorporated™ | new | Electrical equipment manufacturing | Monroe |
| fc4a180612e500e0073c30fc78e8e25d6346bee41200edc94d297f6cfc42dbcb | AR | Arkansas Economic Development Commission | 2026\-07\-31 | James &amp; James LLC | new | Hardwood furniture manufacturing | Heber Springs |
| 03907e31d0464862755e31273407da4cbc96384d5f0454789fa08d1338a5bed0 | TN | Tennessee Department of Economic and Community Development | 2026\-10\-19 | ITT Goulds Pumps | new | pump manufacturing and distribution | Memphis |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| row\_key | text |
| state | text |
| agency | text |
| announcement\_date | text |
| company\_name | text |
| project\_type | text |
| industry | text |
| city | text |
| county | text |
| investment\_usd | double precision |
| jobs\_new | double precision |
| headline | text |
| source\_url | text |
| first\_seen\_at | text |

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
