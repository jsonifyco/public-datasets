# Medicaid Preferred Drug Lists: Ohio, Minnesota and Oregon

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Medicaid preferred drug list data for Ohio, Minnesota and Oregon, including preferred status, prior authorization information and drug class\.

[Get the full dataset for free](https://www.jsonify.com/datasets/medicaid-preferred-drug-lists-ohio-minnesota-oregon-26aa24bbd89e?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 3
- Last published: 2026-12-13T08:55:15.060012Z

## The brief

> I need this data: Medicaid preferred drug list data for Ohio, Minnesota and Oregon, including preferred status, prior authorization information and drug class\.

Summary from the public dataset description.

## Medicaid preferred drug lists / pdl\_drugs

7,926 total rows · 50 sampled · Output revision 2
Published: 2026-12-13T08:55:15.060012Z · Producing pipeline version: 3

[CSV sample](outputs/1b0784af4d96/pdl-drugs-dca99f55233f/sample.csv) · [JSON sample](outputs/1b0784af4d96/pdl-drugs-dca99f55233f/sample.json) · [Schema](outputs/1b0784af4d96/pdl-drugs-dca99f55233f/schema.json)

| row\_key | state | state\_name | program | drug\_class | drug\_name | route | pdl\_status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| df20ec6afdf612575a6b2a5106fe9ad08cdec1692acb1fa22216208b250c40e4 | OR | Oregon | Oregon Medicaid FFS | Cystic Fibrosis | CAYSTON |  | non\_preferred |
| 2885f2caef7114abfc4b2433fccb7abe145e3addba6fd14a082c2fa38b7b21ef | OH | Ohio | Ohio Medicaid Unified PDL | Analgesic Agents: NSAIDs | indomethacin IR, ER |  | preferred |
| 676926d946603ef7e0b6684e16af629d2a60ea957df66fb584879921fd3968c7 | OR | Oregon | Oregon Medicaid FFS | Laxatives, Chronic Constipation | GENERLAC |  | preferred |
| 59e2595b1c3adede4ec44821786a21b1d7543cd4d3baa9b70374f3f219b58ae5 | OH | Ohio | Ohio Medicaid Unified PDL | Endocrine Agents: Diabetes – Non\-Insulin \- Sulfonylureas &amp; Combinations | glyburide |  | preferred |
| 0630bfd18dfe1685615d659a5b82c4de7a839002156cdf4ce5429af16e51325a | OR | Oregon | Oregon Medicaid FFS | Corticosteroids, Inhaled | PULMICORT FLEXHALER |  | preferred |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| row\_key | text |
| state | text |
| state\_name | text |
| program | text |
| drug\_class | text |
| drug\_name | text |
| route | text |
| pdl\_status | text |
| status\_raw | text |
| pa\_required | boolean |
| criteria\_note | text |
| effective\_date | text |
| source\_url | text |
| first\_seen\_at | text |
| last\_seen\_at | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["directory"]
  n1["read#95;lists"]
  n2["track"]
  n3["pdl#95;drugs"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

- **directory**: Find Oregon classes using the state’s PDL\-only filter and include both state PDFs\.
- **read\_lists**: Read printed drug columns in the two PDFs and checkpoint individual Oregon class tables\.
- **track**: Keep the first listed drug per key, count omissions, and update observation times within the monthly limit\.
- **pdl\_drugs**: sink

## Version history

- 2026-12-13T08:34:46.862376Z: v1: Combine Medicaid preference and authorization information from Ohio, Minnesota and Oregon in one table\.
- 2026-12-13T08:44:06.656069Z: v2: Replaced Minnesota’s stale list with the August 4, 2026 Uniform PDL\. Only newer dated DHS lists with matching cover dates can replace it\.
- 2026-12-13T08:53:33.261798Z: v3: Oregon’s prior authorization flag now requires an explicit PA note for preferred and voluntary nonpreferred drugs\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/medicaid-preferred-drug-lists-ohio-minnesota-oregon-26aa24bbd89e?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
