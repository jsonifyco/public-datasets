# Medicaid Preferred Drug Lists: Ohio, Minnesota and Oregon

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Medicaid preferred drug list data for Ohio, Minnesota and Oregon, including preferred status, prior authorization information and drug class\.

[Get the full dataset for free](https://www.jsonify.com/datasets/medicaid-preferred-drug-lists-ohio-minnesota-oregon-26aa24bbd89e?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 3
- Last published: 2026-12-14T11:02:31.694168Z

## The brief

> I need this data: Medicaid preferred drug list data for Ohio, Minnesota and Oregon, including preferred status, prior authorization information and drug class\.

Summary from the public dataset description.

## Medicaid preferred drug lists / pdl\_drugs

7,926 total rows · 50 sampled · Output revision 3
Published: 2026-12-14T11:02:31.694168Z · Producing pipeline version: 3

[CSV sample](outputs/1b0784af4d96/pdl-drugs-dca99f55233f/sample.csv) · [JSON sample](outputs/1b0784af4d96/pdl-drugs-dca99f55233f/sample.json) · [Schema](outputs/1b0784af4d96/pdl-drugs-dca99f55233f/schema.json)

| drug\_name | drug\_class | pdl\_status | pa\_required | state\_name | program | route | effective\_date |
| --- | --- | --- | --- | --- | --- | --- | --- |
| EKTERLY \(ORAL\) | HAE TREATMENTS | non\_preferred | True | Minnesota | Minnesota Medicaid Uniform PDL | ORAL | 2026\-08\-04 |
| REDNESS RELIEF | Ophthalmic Medications for Allergies | non\_preferred | True | Oregon | Oregon Medicaid FFS |  |  |
| BELLADONNA\-OPIUM | Opioids, Short\-Acting | non\_preferred | True | Oregon | Oregon Medicaid FFS |  |  |
| ETHOSUXIMIDE CAPSULE \(ORAL\) | ANTICONVULSANTS | preferred | None | Minnesota | Minnesota Medicaid Uniform PDL | ORAL | 2026\-08\-04 |
| BASAGLAR KWIKPEN U\-100 | Diabetes, Insulins | non\_preferred | True | Oregon | Oregon Medicaid FFS |  |  |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| drug\_name | text |
| drug\_class | text |
| pdl\_status | text |
| pa\_required | boolean |
| state\_name | text |
| program | text |
| route | text |
| effective\_date | text |
| state | text |
| status\_raw | text |
| criteria\_note | text |
| source\_url | text |
| first\_seen\_at | text |
| last\_seen\_at | text |
| row\_key | text |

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
