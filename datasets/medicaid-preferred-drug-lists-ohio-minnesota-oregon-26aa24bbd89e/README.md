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

| row\_key | state | state\_name | program | drug\_class | drug\_name | route | pdl\_status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| c4f68c8fd7c2d7be45a5bfb1c2c16a521161c8313efbef9be122683603bb55f4 | MN | Minnesota | Minnesota Medicaid Uniform PDL | HAE TREATMENTS | EKTERLY \(ORAL\) | ORAL | non\_preferred |
| 916af6100f7b1400c255c97432b136920641bfc5cbe248fe486c805af118e4da | OR | Oregon | Oregon Medicaid FFS | Ophthalmic Medications for Allergies | REDNESS RELIEF |  | non\_preferred |
| 5366596895577326f4701e0ab2952c309ae24c73785b96f44907f5ac66dabc71 | OR | Oregon | Oregon Medicaid FFS | Opioids, Short\-Acting | BELLADONNA\-OPIUM |  | non\_preferred |
| 3ddfe51d4aa96d123bf15127ee272ff51ecbb8d76d7cbd0d80dbf0c5d2da5fdd | MN | Minnesota | Minnesota Medicaid Uniform PDL | ANTICONVULSANTS | ETHOSUXIMIDE CAPSULE \(ORAL\) | ORAL | preferred |
| c3d83f7fab9506837701714808d56cd04f8911a62509d66f5b21d5111e4e5326 | OR | Oregon | Oregon Medicaid FFS | Diabetes, Insulins | BASAGLAR KWIKPEN U\-100 |  | non\_preferred |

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
