# Electricity and Mini\-Grid Tariffs: Nigeria, Kenya, Tanzania

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Electricity and mini\-grid tariff information from NERC, EPRA and EWURA, including published amounts, units and source documents\.

[Get the full dataset for free](https://www.jsonify.com/datasets/electricity-and-mini-grid-tariffs-nigeria-kenya-tanzania-b42bd21c9ace?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 2
- Last published: 2026-12-09T12:47:20.112598Z

## The brief

> I need this data: Electricity and mini\-grid tariff information from NERC, EPRA and EWURA, including published amounts, units and source documents\.

Summary from the public dataset description.

## Electricity and Mini\-Grid Tariffs: Nigeria, Kenya, Tanzania / Tariffs

326 total rows · 50 sampled · Output revision 2
Published: 2026-12-09T12:47:20.112598Z · Producing pipeline version: 2

[CSV sample](outputs/f0c6b24f2e67/tariffs-390568fb2196/sample.csv) · [JSON sample](outputs/f0c6b24f2e67/tariffs-390568fb2196/sample.json) · [Schema](outputs/f0c6b24f2e67/tariffs-390568fb2196/schema.json)

| operator\_project | country | charge\_type | amount\_local | currency | amount\_usd | applicability | band |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Yola Electricity Distribution Plc | NG | energy | 209\.5 | NGN | 0\.15790108 | confirmed in source | Band A |
| Port Harcourt Electricity Distribution Plc | NG | energy | 55\.43 | NGN | 0\.04177784 | confirmed in source | Band D |
| NAL Offgrid Limited | KE | energy | 88\.4 | KES | 0\.68246738 | confirmed in source | None |
| None | TZ | methodology | None | None | None | Published methodology assumption, not an electricity price | None |
| Hydrobox Kenya Limited | KE | energy | 25\.42 | KES | 0\.19624797 | confirmed in source | None |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| operator\_project | text |
| country | text |
| charge\_type | text |
| amount\_local | double precision |
| currency | text |
| amount\_usd | double precision |
| applicability | text |
| band | text |
| checked\_date | text |
| conditions | text |
| customer\_class | text |
| decision\_reference | text |
| demand\_charge | double precision |
| demand\_charge\_unit | text |
| demand\_charge\_usd | double precision |
| effective\_date | text |
| effective\_until | text |
| energy\_charge | double precision |
| energy\_charge\_local | double precision |
| energy\_charge\_usd | double precision |
| fixed\_service\_charge | double precision |
| fixed\_service\_charge\_local | double precision |
| fixed\_service\_charge\_usd | double precision |
| fx\_date | text |
| fx\_source\_url | text |
| local\_currency | text |
| local\_currency\_per\_usd | double precision |
| published\_amount | double precision |
| regulator | text |
| service\_area | text |
| source\_page | integer |
| source\_quote | text |
| source\_url | text |
| tariff\_subtype | text |
| tariff\_type | text |
| unit | text |

## Electricity and Mini\-Grid Tariffs: Nigeria, Kenya, Tanzania / Coverage

61 total rows · 10 sampled · Output revision 2
Published: 2026-12-09T12:47:20.112598Z · Producing pipeline version: 2

[CSV sample](outputs/f0c6b24f2e67/coverage-523487a5de21/sample.csv) · [JSON sample](outputs/f0c6b24f2e67/coverage-523487a5de21/sample.json) · [Schema](outputs/f0c6b24f2e67/coverage-523487a5de21/schema.json)

| document\_title | country | status | source\_url | tariff\_type | regulator | checked\_date | source\_page |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Kenya Gazette 2026\-09\-25 | KE | Gazette issue completeness not verified | [https://new\.kenyalaw\.org/akn/ke/officialGazette/2026\-09\-25/171/eng@2026\-09\-25](<https://new.kenyalaw.org/akn/ke/officialGazette/2026-09-25/171/eng@2026-09-25>) | None | EPRA | 2026\-12\-09 | None |
| Kenya Gazette 2026\-10\-29 | KE | Gazette issue completeness not verified | [https://new\.kenyalaw\.org/akn/ke/officialGazette/2026\-10\-29/189/eng@2026\-10\-29](<https://new.kenyalaw.org/akn/ke/officialGazette/2026-10-29/189/eng@2026-10-29>) | None | EPRA | 2026\-12\-09 | None |
| Kenya Gazette 2026\-11\-19 | KE | Gazette issue check incomplete | [https://new\.kenyalaw\.org/akn/ke/officialGazette/2026\-11\-19/206/eng@2026\-11\-19](<https://new.kenyalaw.org/akn/ke/officialGazette/2026-11-19/206/eng@2026-11-19>) | None | EPRA | 2026\-12\-09 | None |
| Kenya Gazette 2026\-09\-21 | KE | Gazette issue completeness not verified | [https://new\.kenyalaw\.org/akn/ke/officialGazette/2026\-09\-21/167/eng@2026\-09\-21](<https://new.kenyalaw.org/akn/ke/officialGazette/2026-09-21/167/eng@2026-09-21>) | None | EPRA | 2026\-12\-09 | None |
| register | KE | no qualifying document located | [https://www\.epra\.go\.ke/electricity\-tariff\-registers](<https://www.epra.go.ke/electricity-tariff-registers>) | grid retail | EPRA | 2026\-12\-09 | None |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| document\_title | text |
| country | text |
| status | text |
| source\_url | text |
| tariff\_type | text |
| regulator | text |
| checked\_date | text |
| source\_page | text |
| note | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["official#95;indexes"]
  n1["document#95;links"]
  n2["select#95;documents"]
  n3["read#95;published#95;tariffs"]
  n4["convert#95;and#95;reconcile"]
  n5["separate#95;tariffs#95;and#95;coverage"]
  n6["tariff#95;columns"]
  n7["coverage#95;columns"]
  n8["Tariffs"]
  n9["Coverage"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n6 --> n8
  n7 --> n9
  n5 --> n7
  n5 --> n6
```

- **official\_indexes**: Start with public order indexes, notice pages and tariff reports from the three national regulators\.
- **document\_links**: Read the regulator listings and identify tariff schedules, project orders and the latest corroborating reports\.
- **select\_documents**: Select the latest applicable Nigerian order per company and the latest official schedules and coverage reports\.
- **read\_published\_tariffs**: Read each regulator document, reconcile applicable tariff columns, and flag unreadable or ambiguous tables\.
- **convert\_and\_reconcile**: Join the latest dated Treasury reference rates and keep unresolved currency values and coverage gaps visible\.
- **separate\_tariffs\_and\_coverage**: Put tariff lines and source coverage notes in separate worksheets\.
- **tariff\_columns**: Keep only the published tariff data and evidence columns\.
- **coverage\_columns**: Keep only the published coverage and document status columns\.
- **Tariffs**: Published tariff and methodology line items
- **Coverage**: Unreadable documents, missing approvals and important applicability notes

## Version history

- 2026-12-08T17:22:14.886455Z: v1: Flag unverified legal commencement dates and limit project notes to documents that name the project\.
- 2026-12-09T12:40:12.122562Z: v2: Adds Kenyan grid and project rates and clarifies Tanzania’s current charges, dates and methodology values\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/electricity-and-mini-grid-tariffs-nigeria-kenya-tanzania-b42bd21c9ace?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
