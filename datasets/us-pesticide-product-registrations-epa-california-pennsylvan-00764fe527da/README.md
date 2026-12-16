# Pesticide Product Registrations: EPA, California and Pennsylvania

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

A dataset of pesticide product registration records from the US EPA, California Department of Pesticide Regulation and Pennsylvania Department of Agriculture\.

[Get the full dataset for free](https://www.jsonify.com/datasets/us-pesticide-product-registrations-epa-california-pennsylvan-00764fe527da?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 2
- Last published: 2026-12-15T12:01:56.645368Z

## The brief

> I need this data: A dataset of pesticide product registration records from the US EPA, California Department of Pesticide Regulation and Pennsylvania Department of Agriculture\.

Summary from the public dataset description.

## US pesticide product registrations / pesticide\_registrations

46,920 total rows · 50 sampled · Output revision 3
Published: 2026-12-15T12:01:56.645368Z · Producing pipeline version: 2

[CSV sample](outputs/92d7ee6f9566/pesticide-registrations-4510f74f7737/sample.csv) · [JSON sample](outputs/92d7ee6f9566/pesticide-registrations-4510f74f7737/sample.json) · [Schema](outputs/92d7ee6f9566/pesticide-registrations-4510f74f7737/schema.json)

| product\_name | registrant\_name | registration\_status | jurisdiction\_name | epa\_reg\_no | registered\_date | expiration\_date | cancellation\_date |
| --- | --- | --- | --- | --- | --- | --- | --- |
| COMBAT FLIK A | COMBAT INSECT CONTROL SYSTEMS | active | United States Environmental Protection Agency | 64240\-68 | 2010\-12\-28 | None | None |
| 0\.08% MESOTRIONE ON FERTILIZER | SYNGENTA CROP PROTECTION, LLC | active | United States Environmental Protection Agency | 100\-1266 | 2007\-12\-12 | None | None |
| Dicamba HD 5 | ALBAUGH LLC | active | Pennsylvania | 45002\-39 | 2022\-07\-07 | None | None |
| CLAIRE GERMICIDAL CLEANER \(country fresh scent\) | PLZ Corp | active | Pennsylvania | 706\-65 | 2023\-11\-09 | None | None |
| PROGUARD BROMINATING TABS | None | active | California | None | 2016\-10\-28 | None | None |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| product\_name | text |
| registrant\_name | text |
| registration\_status | text |
| jurisdiction\_name | text |
| epa\_reg\_no | text |
| registered\_date | text |
| expiration\_date | text |
| cancellation\_date | text |
| first\_seen\_at | text |
| jurisdiction | text |
| last\_seen\_at | text |
| minimum\_risk\_25b | text |
| signal\_word | text |
| source\_url | text |
| status\_raw | text |
| registration\_id | text |
| row\_key | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["saved"]
  n1["registers"]
  n2["monthly"]
  n3["pesticide#95;registrations"]
  n1 --> n2
  n2 --> n3
  n0 --> n1
  n0 --> n1
```

- **saved**: Last published pesticide registrations
- **registers**: Read the three public registers, match federal and California companies and compare each registration to its last recorded details\.
- **monthly**: Reserve monthly capacity for ordinary changes first\. Hold the California backfill until January 2027\.
- **pesticide\_registrations**: sink

## Version history

- 2026-12-15T08:27:44.249299Z: v1: Combine federal, California and Pennsylvania registrations and check changes against saved products\. Apply the corrected coverage range\.
- 2026-12-15T08:39:54.561083Z: v2: Add California federal registration numbers and registrant firms\. Defer enrichment\-only writes until January 2027, keeping monthly capacity available for weekly changes\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/us-pesticide-product-registrations-epa-california-pennsylvan-00764fe527da?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
