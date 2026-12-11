# Orphan Drug List: FDA, EMA and UK Designations

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Orphan drug data from the FDA, EMA and MHRA, including substance, condition, status, dates, exclusivity and sponsor where available\.

[Get the full dataset for free](https://www.jsonify.com/datasets/orphan-drug-designations-fda-ema-mhra-b0e53b20dac3?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 2
- Last published: 2026-12-11T09:24:06.324874Z

## The brief

> I need this data: Orphan drug data from the FDA, EMA and MHRA, including substance, condition, status, dates, exclusivity and sponsor where available\.

Summary from the public dataset description.

## Orphan Drug Designations / designations

11,855 total rows · 50 sampled · Output revision 4
Published: 2026-12-11T09:24:06.324874Z · Producing pipeline version: 2

[CSV sample](outputs/8742ac6726f7/designations-0172d6315fc3/sample.csv) · [JSON sample](outputs/8742ac6726f7/designations-0172d6315fc3/sample.json) · [Schema](outputs/8742ac6726f7/designations-0172d6315fc3/schema.json)

| row\_key | regulator | record\_id | substance | trade\_name | condition | approved\_indication | designation\_status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 4934ee4ce299a85d678db1c801ee5317425eac8f91a51348cbcbc3c7b728fb2c | FDA | 177703 | ipilimumab | Yervoy | Treatment of high risk Stage II, Stage III, and Stage IV melanoma | For the adjuvant treatment of patients with cutaneous melanoma with pathologic involvement of regional lymph nodes of more than 1 mm, who have undergone complete resection including total lymphadenectomy\. | Designated/Approved |
| 91abb093eb911b50986fe93f485673e2325480c9b7f4746d35c9e9f81a42c86b | FDA | 393413 | daunorubicin citrate liposome |  | Treatment of acute myeloid leukemia |  | Designated/Designation Withdrawn or Revoked |
| 4b68b83984167f1329825ddb85c0eafa9c6be81907cce30c61215f0adb952c64 | FDA | 19787 | Interferon alfa\-2b \(recombinant\) |  | Treatment of metastatic renal cell carcinoma\. |  | Designated/Designation Withdrawn or Revoked |
| 2290fc0f8c051fe108a285f93f7978f296d29de5fc9d5fda5e4c36c4dcae871a | FDA | 629418 | avadomide |  | Treatment of follicular lymphoma |  | Designated/Designation Withdrawn or Revoked |
| 864ef9e65ff3cb9dc361f3bbed5d08284255b44cae2602a265501fabc03c6801 | FDA | 29188 | Piritrexim isethionate |  | Treatment of infections caused by Pneumocystis carinii, Toxoplasma gondii, and Mycobacterium avium\-intracellulare\. |  | Designated/Designation Withdrawn or Revoked |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| row\_key | text |
| regulator | text |
| record\_id | text |
| substance | text |
| trade\_name | text |
| condition | text |
| approved\_indication | text |
| designation\_status | text |
| approval\_status | text |
| designation\_date | text |
| approval\_date | text |
| exclusivity\_end\_date | text |
| withdrawn\_date | text |
| sponsor | text |
| sponsor\_country | text |
| source\_url | text |
| first\_seen\_at | text |
| updated\_at | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["published"]
  n1["registers"]
  n2["collect"]
  n3["changes"]
  n4["designations"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n0 --> n1
  n0 --> n3
```

- **published**: Saved designation rows for comparison
- **registers**: Read each regulator's complete register and retain its designation fields\.
- **collect**: Read complete regulator files and exclude personal sponsor information\.
- **changes**: Keep stable identifiers and first\-seen dates, writing only new or changed designations\.
- **designations**: sink

## Version history

- 2026-12-11T09:03:40.152922Z: v1: Preserve distinct FDA approvals, compare saved observations and allow no\-change refreshes\.
- 2026-12-11T09:22:13.563775Z: v2: Restore company sponsor names and exclude EMA rows without designation numbers\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/orphan-drug-designations-fda-ema-mhra-b0e53b20dac3?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
