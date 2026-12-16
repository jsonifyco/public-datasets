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

| substance | trade\_name | condition | designation\_status | approval\_status | sponsor | regulator | designation\_date |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ipilimumab | Yervoy | Treatment of high risk Stage II, Stage III, and Stage IV melanoma | Designated/Approved |  | Bristol\-Myers Squibb Company | FDA | 2004\-06\-03 |
| daunorubicin citrate liposome |  | Treatment of acute myeloid leukemia | Designated/Designation Withdrawn or Revoked | Not FDA Approved for Orphan Indication | Galen Limited | FDA | 2013\-04\-15 |
| Interferon alfa\-2b \(recombinant\) |  | Treatment of metastatic renal cell carcinoma\. | Designated/Designation Withdrawn or Revoked | Not FDA Approved for Orphan Indication | Schering Corporation | FDA | 1987\-06\-22 |
| avadomide |  | Treatment of follicular lymphoma | Designated/Designation Withdrawn or Revoked | Not FDA Approved for Orphan Indication | Celgene, a wholly owned subsidiary of Bristol\-Myers Squibb | FDA | 2018\-03\-12 |
| Piritrexim isethionate |  | Treatment of infections caused by Pneumocystis carinii, Toxoplasma gondii, and Mycobacterium avium\-intracellulare\. | Designated/Designation Withdrawn or Revoked | Not FDA Approved for Orphan Indication | Burroughs Wellcome Company | FDA | 1988\-06\-13 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| substance | text |
| trade\_name | text |
| condition | text |
| designation\_status | text |
| approval\_status | text |
| sponsor | text |
| regulator | text |
| designation\_date | text |
| approval\_date | text |
| approved\_indication | text |
| exclusivity\_end\_date | text |
| withdrawn\_date | text |
| sponsor\_country | text |
| source\_url | text |
| first\_seen\_at | text |
| updated\_at | text |
| record\_id | text |
| row\_key | text |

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
