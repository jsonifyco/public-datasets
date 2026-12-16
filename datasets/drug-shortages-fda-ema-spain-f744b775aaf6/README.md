# Drug Shortage List: FDA, EMA and Spain \(AEMPS\)

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Drug shortage data from the FDA, EMA and Spain's AEMPS in one table, with medicine, company, status, reason and dates\.

[Get the full dataset for free](https://www.jsonify.com/datasets/drug-shortages-fda-ema-spain-f744b775aaf6?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 1
- Last published: 2026-12-10T09:02:17.221586Z

## The brief

> I need this data: Drug shortage data from the FDA, EMA and Spain's AEMPS in one table, with medicine, company, status, reason and dates\.

Summary from the public dataset description.

## Drug Shortages / shortages

2,657 total rows · 50 sampled · Output revision 2
Published: 2026-12-10T09:02:17.221586Z · Producing pipeline version: 1

[CSV sample](outputs/e64022ee48e2/shortages-31bc7ec2b63c/sample.csv) · [JSON sample](outputs/e64022ee48e2/shortages-31bc7ec2b63c/sample.json) · [Schema](outputs/e64022ee48e2/shortages-31bc7ec2b63c/schema.json)

| medicine\_name | active\_substance | status | region | start\_date | expected\_end\_date | company\_name | shortage\_reason |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Carboplatin Injection | CARBOPLATIN | Current | US | 2023\-04\-28 | None | Teva Pharmaceuticals USA, Inc\. | None |
| Remifentanil Hydrochloride Injection | REMIFENTANIL HYDROCHLORIDE | Current | US | 2022\-06\-28 | None | Hikma Pharmaceuticals USA, Inc\. | Demand increase for the drug |
| Promethazine Hydrochloride Injection | PROMETHAZINE HYDROCHLORIDE | Current | US | 2023\-11\-21 | None | Hikma Pharmaceuticals USA, Inc\. | Other |
| Clindamycin Phosphate Injection | CLINDAMYCIN PHOSPHATE | Current | US | 2023\-03\-21 | None | Baxter Healthcare | None |
| Lisdexamfetamine Dimesylate Capsule | LISDEXAMFETAMINE DIMESYLATE | Current | US | 2023\-07\-14 | None | Mylan Pharmaceuticals Inc\., a Viatris Company | None |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| medicine\_name | text |
| active\_substance | text |
| status | text |
| region | text |
| start\_date | text |
| expected\_end\_date | text |
| company\_name | text |
| shortage\_reason | text |
| source\_url | text |
| source\_updated\_date | text |
| source | text |
| dosage\_form | text |
| therapeutic\_category | text |
| notes | text |
| first\_seen\_at | text |
| last\_seen\_at | text |
| source\_record\_id | text |
| row\_key | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["regulators"]
  n1["read"]
  n2["history"]
  n3["shortages"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

- **regulators**: Check each regulator independently\.
- **read**: Read all regulator pages and normalize only reported fields\.
- **history**: Merge sightings by regulator key, retain prior records and enforce the monthly change allowance\.
- **shortages**: sink

## Version history

- 2026-12-05T08:11:24.578473Z: v1: Adds a shortage history from FDA, EMA and Spain’s medicines regulator\. It tracks first and latest sightings and retains resolved records\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/drug-shortages-fda-ema-spain-f744b775aaf6?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
