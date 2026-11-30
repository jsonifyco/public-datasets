# Data Centre Planning and Permit Records

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Data centre planning and permit records with case references, authorities, locations, status, dates, and project details\.

[Get the full dataset for free](https://www.jsonify.com/datasets/data-centre-planning-and-permit-records-28c248ad93a2?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 2
- Last published: 2026-11-30T18:28:29.343137Z

## The brief

> I need this data: Data centre planning and permit records with case references, authorities, locations, status, dates, and project details\.

Summary from the public dataset description.

## Powerload \| Recent data\-centre planning sample / main

274 total rows · 50 sampled · Output revision 7
Published: 2026-11-30T18:28:29.343137Z · Producing pipeline version: 2

[CSV sample](outputs/e7866f19c055/main-0d6e4079e367/sample.csv) · [JSON sample](outputs/e7866f19c055/main-0d6e4079e367/sample.json) · [Schema](outputs/e7866f19c055/main-0d6e4079e367/schema.json)

| New since 16 Nov | applicant | application\_reference | authority | baseline\_comparison | capacity\_basis | capacity\_evidence | collected\_at |
| --- | --- | --- | --- | --- | --- | --- | --- |
| False | FalconConnect 1 B\.V\. | 11103361 | Gedeputeerde Staten van Noord\-Holland | unchanged | None | None | 2026\-11\-30T18:21:02\.429247\+00:00 |
| False | Iron Mountain Data Centers España, S\. L\. U\. | 2024P1397 | Comunidad de Madrid, Dirección General de Transición Energética y Economía Circular | status not comparable | None | None | 2026\-11\-30T18:19:16\.743664\+00:00 |
| False | Goodman Mona Logistics \(Netherlands\) B\.V\. | Zaaknummer: 13742315; DSO nummer: 2025041800362; OLO nummer 6759419 \(underlying permit\) | Omgevingsdienst Noordzeekanaalgebied, namens Provincie Noord\-Holland | unchanged | None | None | 2026\-11\-30T18:22:13\.123059\+00:00 |
| True | INFRASTRUCTURE ITALIA LAND 5 S\.R\.L\. | 15383 | MASE | new case | None | None | 2026\-11\-30T18:24:18\.843051\+00:00 |
| False | Equinix \(Netherlands\) B\.V\. | 11481892; OLO\-7229697 | Provincie Noord\-Holland \(via Omgevingsdienst Noordzeekanaalgebied\) | status discrepancy; no confirmed post\-baseline transition | None | None | 2026\-11\-30T18:16:36\.736672\+00:00 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| New since 16 Nov | boolean |
| applicant | text |
| application\_reference | text |
| authority | text |
| baseline\_comparison | text |
| capacity\_basis | text |
| capacity\_evidence | text |
| collected\_at | text |
| country | text |
| decision\_date | text |
| description | text |
| floor\_area | text |
| key\_dates | text |
| mw\_grid\_import | double precision |
| mw\_it\_load | double precision |
| notes | text |
| qualifying\_date | text |
| recency\_basis | text |
| record\_type | text |
| site\_address | text |
| status | text |
| status\_detail | text |
| submitted\_date | text |
| supporting\_url | text |
| url | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["source#95;cases"]
  n1["cases"]
  n2["collect"]
  n3["verify"]
  n4["main"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n0 --> n1
  n0 --> n1
```

- **source\_cases**: Original Powerload source URLs and case identity hints\. All result fields are collected again from these sources\.
- **cases**: Read the saved Powerload source list, keeping each distinct planning or enabling procedure\.
- **collect**: Re\-read each original public source and supporting document, extract the exact case, and reject unconfirmed identities or unsupported facts\.
- **verify**: Confirm every selected source case produced exactly one record and no case was duplicated before replacing the saved snapshot\.
- **main**: Re\-collected Powerload planning procedures in the original sample schema\.

## Version history

- 2026-11-10T12:19:58.302923Z: v1: Created a saved collector for the Powerload planning sample that revisits its public sources and preserves the existing dataset columns\.
- 2026-11-30T18:15:54.343220Z: v2: Compares like\-for\-like procedural outcomes even when approval or refusal is not stated\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/data-centre-planning-and-permit-records-28c248ad93a2?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
