# FDA, EMA and Infarmed GMP Guidance and Warning Letters

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

GMP guidance and warning letters from FDA, EMA, EudraLex and Infarmed, with document dates, source links and change\-comparison fields\.

[Get the full dataset for free](https://www.jsonify.com/datasets/fda-ema-and-infarmed-gmp-guidance-and-warning-letters-8099814fc1b9?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 5
- Last published: 2026-11-30T12:55:15.076223Z

## The brief

> I need this data: GMP guidance and warning letters from FDA, EMA, EudraLex and Infarmed, with document dates, source links and change\-comparison fields\.

Summary from the public dataset description.

## FDA, EMA and Infarmed GMP Guidance and Warning Letters / main

412 total rows · 50 sampled · Output revision 6
Published: 2026-11-30T12:55:15.076223Z · Producing pipeline version: Unknown

[CSV sample](outputs/5bafad016020/main-0d6e4079e367/sample.csv) · [JSON sample](outputs/5bafad016020/main-0d6e4079e367/sample.json) · [Schema](outputs/5bafad016020/main-0d6e4079e367/schema.json)

| title | company | agency | change\_type | date | date\_basis | publication\_date | last\_modified\_date |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Recolha dos medicamentos Entecavir Viatris 0,5 mg Comprimido revestido por película e Entecavir Viatris 1 mg Comprimido revestido por película |  | Infarmed | new | 2026\-11\-19 | Circular issue date | 2026\-11\-19 | None |
| Alkem Laboratories Limited \- GMP warning letter | Alkem Laboratories Limited | FDA | new | 2026\-11\-18 | Letter issue date | 2026\-11\-24 | 2026\-11\-24 |
| Limeciclina Atral 408 mg Capsula Levantamento de Suspensao da AIM |  | Infarmed | unchanged | 2026\-11\-13 | Circular issue date | 2026\-11\-18 | None |
| Natural Essentials, Inc\. \- GMP warning letter | Natural Essentials, Inc\. | FDA | unchanged | 2026\-11\-10 | Letter issue date | 2026\-11\-17 | 2026\-11\-17 |
| Umicore Argentina S\.A\. \- GMP warning letter | Umicore Argentina S\.A\. | FDA | unchanged | 2026\-11\-06 | Letter issue date | 2026\-11\-17 | 2026\-11\-17 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| company | text |
| agency | text |
| change\_type | text |
| date | text |
| date\_basis | text |
| publication\_date | text |
| last\_modified\_date | text |
| document\_pdf\_url | text |
| source\_url | text |
| url | text |
| listing\_url | text |
| document\_type | text |
| product\_area | text |
| summary\_or\_violation\_category | text |
| issuing\_office | text |
| revision\_number | text |
| unavailable\_document | boolean |
| source\_date\_notes | text |
| captured\_date | text |
| captured\_at | text |
| first\_seen\_at | text |
| change\_basis | text |
| document\_id | text |
| content\_hash\_basis | text |
| document\_key | text |
| content\_hash | text |

## FDA, EMA and Infarmed GMP Guidance and Warning Letters / Changes since 19 Nov

2 total rows · 2 sampled · Output revision 6
Published: 2026-11-30T12:55:15.076223Z · Producing pipeline version: Unknown

[CSV sample](outputs/5bafad016020/changes-since-19-nov-95a82c018b35/sample.csv) · [JSON sample](outputs/5bafad016020/changes-since-19-nov-95a82c018b35/sample.json) · [Schema](outputs/5bafad016020/changes-since-19-nov-95a82c018b35/schema.json)

| title | company | change\_type | agency | document\_type | publication\_date | date | source\_url |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Alkem Laboratories Limited \- GMP warning letter | Alkem Laboratories Limited | new | FDA | Warning letter | 2026\-11\-24 | 2026\-11\-18 | [https://www\.fda\.gov/inspections\-compliance\-enforcement\-and\-criminal\-investigations/warning\-letters/alkem\-laboratories\-limited\-736113\-11182026](<https://www.fda.gov/inspections-compliance-enforcement-and-criminal-investigations/warning-letters/alkem-laboratories-limited-736113-11182026>) |
| Recolha dos medicamentos Entecavir Viatris 0,5 mg Comprimido revestido por película e Entecavir Viatris 1 mg Comprimido revestido por película |  | new | Infarmed | Recall circular | 2026\-11\-19 | 2026\-11\-19 | [https://www\.infarmed\.pt/documents/15786/12277901/Recolha\+dos\+medicamentos\+Entecavir\+Viatris\+0%2C5\+mg\+Comprimido\+revestido\+por\+pel%C3%ADcula\+e\+Entecavir\+Viatris\+1\+mg\+Comprimido\+revestido\+por\+pel%C3%ADcula/5c0549b5\-5639\-a240\-a5fa\-141a4d373625](<https://www.infarmed.pt/documents/15786/12277901/Recolha+dos+medicamentos+Entecavir+Viatris+0%2C5+mg+Comprimido+revestido+por+pel%C3%ADcula+e+Entecavir+Viatris+1+mg+Comprimido+revestido+por+pel%C3%ADcula/5c0549b5-5639-a240-a5fa-141a4d373625>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| company | text |
| change\_type | text |
| agency | text |
| document\_type | text |
| publication\_date | text |
| date | text |
| source\_url | text |
| change\_basis | text |
| document\_id | text |
| content\_hash | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["verified#95;index"]
  n1["previous"]
  n2["sources"]
  n3["discover"]
  n4["organize"]
  n5["documents"]
  n6["changes"]
  n7["main"]
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n6 --> n7
  n0 --> n2
  n1 --> n2
  n1 --> n2
  n0 --> n2
  n1 --> n3
  n0 --> n3
  n1 --> n5
  n1 --> n6
```

- **verified\_index**: Optional verified official document index from an interrupted refresh\. Omit for normal live discovery; use an exact captured dataset revision for recovery\.
- **previous**: Last published regulatory snapshot, used only for identity, first\-seen dates and change comparisons\.
- **sources**: Prepare official regulatory sources and read the previous published snapshot for change comparisons\.
- **discover**: Discover current documents in FDA, EMA, European Commission and Infarmed official indexes\.
- **organize**: Deduplicate document identities and interleave source families so bounded runs include balanced source coverage\.
- **documents**: Retrieve documents or retain verified index metadata with explicit unavailable status when the document cannot be acquired\.
- **changes**: Compare full document fingerprints with the last successfully published snapshot and retain original first\-seen dates\.
- **main**: Current official GMP regulatory documents with source traceability and changes since the last published snapshot\.

## Version history

- 2026-11-19T14:19:34.946580Z: v1: Added a reusable official\-source refresh with document links, references, source dates, complete\-document fingerprints and change tracking\.
- 2026-11-19T15:24:04.724917Z: v2: Retains the unavailable Sterisets notice with verified source details, a blank content hash, unknown change status and an explicit unavailable\-document flag so the other documents can refresh\.
- 2026-11-19T15:51:04.940785Z: v3: Improves document metadata processing so the refresh can continue after repeated processing errors\.
- 2026-11-19T17:52:36.003072Z: v4: Retain unavailable documents, including download timeouts, with verified metadata and unknown change status\. Recover interrupted refreshes from a verified index while fetching documents again\.
- 2026-11-30T11:35:29.377923Z: v5: Restore EMA discovery, preserve missing moved\-index entries, and reuse verified metadata for unchanged files\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/fda-ema-and-infarmed-gmp-guidance-and-warning-letters-8099814fc1b9?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
