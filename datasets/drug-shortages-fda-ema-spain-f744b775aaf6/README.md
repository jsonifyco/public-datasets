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

| row\_key | source | region | source\_record\_id | medicine\_name | active\_substance | dosage\_form | company\_name |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 37108b25151f461ad169765476563603718f1169350da51122678a7907f840fd | FDA | US | Carboplatin Injection\|Teva Pharmaceuticals USA, Inc\.\|Carboplatin, Injection, 10 mg/1 mL \(NDC 0703\-4246\-01\) | Carboplatin Injection | CARBOPLATIN | Injection | Teva Pharmaceuticals USA, Inc\. |
| c512004deef2f441cba616f23f625a4aab2abd768cf875d066acdb8f6c0af65d | FDA | US | Remifentanil Hydrochloride Injection\|Hikma Pharmaceuticals USA, Inc\.\|Remifentanil Hydrochloride, Injection, 1 mg per vial \(NDC 0143\-9391\-10\) | Remifentanil Hydrochloride Injection | REMIFENTANIL HYDROCHLORIDE | Injection | Hikma Pharmaceuticals USA, Inc\. |
| 781ec9a197abb9d38926895e95a961c8fca9e6ff6f0e59ea5191a057469f5414 | FDA | US | Promethazine Hydrochloride Injection\|Hikma Pharmaceuticals USA, Inc\.\|Phenergan, Injection, 50 mg/1 mL \(NDC 0641\-6085\-25\) | Promethazine Hydrochloride Injection | PROMETHAZINE HYDROCHLORIDE | Injection | Hikma Pharmaceuticals USA, Inc\. |
| 8d2dad9efc527ee37b7c92996492320a1135bcd11359630bada5b83a39b97775 | FDA | US | Clindamycin Phosphate Injection\|Baxter Healthcare\|Clindamycin Phosphate, Injection, 900 mg/50 mL \(NDC 0338\-9553\-50\) | Clindamycin Phosphate Injection | CLINDAMYCIN PHOSPHATE | Injection | Baxter Healthcare |
| 91758322d82566cf03a914802f384e6115ee262b28c91702149daa181b44389d | FDA | US | Lisdexamfetamine Dimesylate Capsule\|Mylan Pharmaceuticals Inc\., a Viatris Company\|Lisdexamfetamine Dimesylate, Capsule, 70 mg \(NDC 0378\-6860\-77\) | Lisdexamfetamine Dimesylate Capsule | LISDEXAMFETAMINE DIMESYLATE | Capsule | Mylan Pharmaceuticals Inc\., a Viatris Company |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| row\_key | text |
| source | text |
| region | text |
| source\_record\_id | text |
| medicine\_name | text |
| active\_substance | text |
| dosage\_form | text |
| company\_name | text |
| status | text |
| shortage\_reason | text |
| therapeutic\_category | text |
| notes | text |
| start\_date | text |
| expected\_end\_date | text |
| source\_updated\_date | text |
| source\_url | text |
| first\_seen\_at | text |
| last\_seen\_at | text |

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
