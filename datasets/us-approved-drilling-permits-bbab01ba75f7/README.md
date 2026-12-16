# Drilling Permits: Oil and Gas Permits Across Multiple States

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

A combined table of drilling permits published by state regulators, with operator, county, depth, well type and approval date\.

[Get the full dataset for free](https://www.jsonify.com/datasets/us-approved-drilling-permits-bbab01ba75f7?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 3
- Last published: 2026-12-15T07:05:17.699316Z

## The brief

> I need this data: A combined table of drilling permits published by state regulators, with operator, county, depth, well type and approval date\.

Summary from the public dataset description.

## US Approved Drilling Permits / permits

2,265 total rows · 50 sampled · Output revision 7
Published: 2026-12-15T07:05:17.699316Z · Producing pipeline version: 3

[CSV sample](outputs/810b7daf8bdd/permits-f9b6938a67e1/sample.csv) · [JSON sample](outputs/810b7daf8bdd/permits-f9b6938a67e1/sample.json) · [Schema](outputs/810b7daf8bdd/permits-f9b6938a67e1/schema.json)

| operator\_name | field\_name | county | state | permit\_type | status | permit\_approved\_date | well\_type |
| --- | --- | --- | --- | --- | --- | --- | --- |
| PIONEER NATURAL RES\. USA, INC\. | None | Martin | TX | 01 | A | 2026\-12\-01 | B |
| BURLINGTON RESOURCES O &amp; G CO LP | None | DeWitt | TX | 01 | A | 2026\-10\-07 | B |
| DIAMONDBACK E&amp;P LLC | None | Midland | TX | 01 | A | 2026\-11\-12 | B |
| RFE OPERATING, LLC | None | Harrison | TX | 01 | A | 2026\-11\-09 | G |
| KERR MCGEE OIL &amp; GAS ONSHORE LP | WATTENBERG | Weld | CO | DR | AP | 2026\-11\-25 | None |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| operator\_name | text |
| field\_name | text |
| county | text |
| state | text |
| permit\_type | text |
| status | text |
| permit\_approved\_date | text |
| well\_type | text |
| api\_number | text |
| first\_seen\_date | text |
| latitude | text |
| longitude | text |
| operator\_number | text |
| permit\_expiration\_date | text |
| permit\_number | text |
| source\_name | text |
| source\_url | text |
| target\_formation | text |
| total\_depth\_ft | text |
| wellbore\_profile | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["prior#95;permits"]
  n1["plan"]
  n2["collect"]
  n3["reconcile"]
  n4["save#95;batches"]
  n5["permits"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n0 --> n1
  n0 --> n1
```

- **prior\_permits**: Previously published permits, used to retain first\-seen dates and emit only changes\.
- **plan**: Choose the initial sixty\-day Texas and Colorado downloads, or a fourteen\-day refresh, plus Oklahoma’s seven\-day permit file\.
- **collect**: Read only regulator\-published download files, parsing each state’s records and counting unreadable files or records\.
- **reconcile**: Exclude personal operators and incomplete permits, deduplicate each state and permit number, and keep only new or changed records within the monthly cap\.
- **save\_batches**: Validate and checkpoint batches of at most one hundred public permit records\.
- **permits**: One approved permit per state and published permit identifier, excluding personal operators\.

## Version history

- 2026-11-22T08:58:35.775673Z: v1: Collects approved permits from Texas, Oklahoma and Colorado, excluding personal operators\. Starts with a sixty\-day Texas and Colorado backfill and Oklahoma’s seven\-day download, then saves only new or changed permits\.
- 2026-11-22T09:51:17.696863Z: v2: Converts Texas and Colorado county codes to official Census county names in saved and future permits\. Unmatched codes remain unchanged and are counted\.
- 2026-11-22T10:20:20.074424Z: v3: Refreshes now compare depth and coordinates by numeric value, so formatting differences no longer trigger updates to unchanged permits\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/us-approved-drilling-permits-bbab01ba75f7?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
