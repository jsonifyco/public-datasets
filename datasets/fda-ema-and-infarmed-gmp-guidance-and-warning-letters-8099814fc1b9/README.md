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

| agency | captured\_at | captured\_date | change\_basis | change\_type | company | content\_hash | content\_hash\_basis |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Infarmed | 2026\-11\-30T11:36:49\.232808\+00:00 | 2026\-11\-30 | First observation of this document | new |  | f8543dcd831145292c626b60632a97bf593a95172d1f26489fa381da42f72d76 | SHA\-256 of complete PDF bytes |
| FDA | 2026\-11\-30T11:36:49\.232808\+00:00 | 2026\-11\-30 | First observation of this document | new | Alkem Laboratories Limited | d5e75cf56ea253ffc4837e758cdeacb47eef6eb62fa2797cdb839734de11bc85 | SHA\-256 of complete normalized document text, excluding website navigation and footer |
| Infarmed | 2026\-11\-30T11:36:49\.232808\+00:00 | 2026\-11\-30 | Compared with the previous successfully published document hash | unchanged |  | 843e736f04c01e13064d92fb00eda3246a9e59cbea4c4289ffa768c79232d2fb | SHA\-256 of complete PDF bytes |
| FDA | 2026\-11\-30T11:36:49\.232808\+00:00 | 2026\-11\-30 | Compared with the previous successfully published document hash | unchanged | Natural Essentials, Inc\. | d22492342afddfbc8e0e0a6ff3ab6287f7ea70d3133f8cd2d37e88a90ca9bb3d | SHA\-256 of complete normalized document text, excluding website navigation and footer |
| FDA | 2026\-11\-30T11:36:49\.232808\+00:00 | 2026\-11\-30 | Compared with the previous successfully published document hash | unchanged | Umicore Argentina S\.A\. | be7ed044ef54dfaab2e685c70c2c2d1d55d3cb684572d227ce45c34c8c9d6fd1 | SHA\-256 of complete normalized document text, excluding website navigation and footer |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| agency | text |
| captured\_at | text |
| captured\_date | text |
| change\_basis | text |
| change\_type | text |
| company | text |
| content\_hash | text |
| content\_hash\_basis | text |
| date | text |
| date\_basis | text |
| document\_id | text |
| document\_key | text |
| document\_pdf\_url | text |
| document\_type | text |
| first\_seen\_at | text |
| issuing\_office | text |
| last\_modified\_date | text |
| listing\_url | text |
| product\_area | text |
| publication\_date | text |
| revision\_number | text |
| source\_date\_notes | text |
| source\_url | text |
| summary\_or\_violation\_category | text |
| title | text |
| unavailable\_document | boolean |
| url | text |

## FDA, EMA and Infarmed GMP Guidance and Warning Letters / Changes since 19 Nov

2 total rows · 2 sampled · Output revision 6
Published: 2026-11-30T12:55:15.076223Z · Producing pipeline version: Unknown

[CSV sample](outputs/5bafad016020/changes-since-19-nov-95a82c018b35/sample.csv) · [JSON sample](outputs/5bafad016020/changes-since-19-nov-95a82c018b35/sample.json) · [Schema](outputs/5bafad016020/changes-since-19-nov-95a82c018b35/schema.json)

| change\_type | agency | title | document\_type | publication\_date | date | company | document\_id |
| --- | --- | --- | --- | --- | --- | --- | --- |
| new | FDA | Alkem Laboratories Limited \- GMP warning letter | Warning letter | 2026\-11\-24 | 2026\-11\-18 | Alkem Laboratories Limited | MARCS\-CMS 736113; 320\-27\-25 |
| new | Infarmed | Recolha dos medicamentos Entecavir Viatris 0,5 mg Comprimido revestido por película e Entecavir Viatris 1 mg Comprimido revestido por película | Recall circular | 2026\-11\-19 | 2026\-11\-19 |  | 108/CD/550\.20\.001 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| change\_type | text |
| agency | text |
| title | text |
| document\_type | text |
| publication\_date | text |
| date | text |
| company | text |
| document\_id | text |
| source\_url | text |
| content\_hash | text |
| change\_basis | text |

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
