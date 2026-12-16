# Mining Permits: State Mining Permit Data for NC, VA and PA

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Mining permits from North Carolina, Virginia and Pennsylvania, with permittee, commodity, county, acres, status and dates\.

[Get the full dataset for free](https://www.jsonify.com/datasets/us-state-mining-permits-12c2d09e84a4?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 4
- Last published: 2026-12-11T07:01:03.841382Z

## The brief

> I need this data: Mining permits from North Carolina, Virginia and Pennsylvania, with permittee, commodity, county, acres, status and dates\.

Summary from the public dataset description.

## US State Mining Permits / permits

1,001 total rows · 50 sampled · Output revision 7
Published: 2026-12-11T07:01:03.841382Z · Producing pipeline version: 4

[CSV sample](outputs/29825fb7d6a5/permits-f9b6938a67e1/sample.csv) · [JSON sample](outputs/29825fb7d6a5/permits-f9b6938a67e1/sample.json) · [Schema](outputs/29825fb7d6a5/permits-f9b6938a67e1/schema.json)

| permittee\_name | commodity | mine\_type | county | state | permit\_status | permit\_number | permitted\_acres |
| --- | --- | --- | --- | --- | --- | --- | --- |
| LUCK STONE CORPORATION | TRAPROCK | None | FAIRFAX | VA | Active | 05551AA | 150 |
| Imerys Mica Kings Mountain, Inc\. | Mica | None | Cleveland | NC | Active | 23\-03 | 447 |
| Hole of Hope, LLC | Sand and Gravel | None | Robeson | NC | Active | 78\-52 | 47 |
| AQUENERGY SYSTEMS, LLC | SAND; SAND &amp; CLAY; SAND &amp; GRAVEL | None | GRAYSON | VA | Active | 90430AC | 3 |
| Onslow Sand Inc | Sand and Gravel | None | Onslow | NC | Active | 67\-35 | 43 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| permittee\_name | text |
| commodity | text |
| mine\_type | text |
| county | text |
| state | text |
| permit\_status | text |
| permit\_number | text |
| permitted\_acres | text |
| affected\_acres | text |
| source\_url | text |
| source\_name | text |
| latitude | text |
| longitude | text |
| expiration\_date | text |
| original\_issue\_date | text |
| latest\_action | text |
| latest\_action\_date | text |
| latest\_revision\_date | text |
| first\_seen\_date | text |
| permit\_key | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["previous#95;permits"]
  n1["plan#95;sources"]
  n2["read#95;sources"]
  n3["reconcile"]
  n4["save#95;batch"]
  n5["permits"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n0 --> n1
  n0 --> n3
```

- **previous\_permits**: The last saved permits, used to preserve first\-seen dates and write only changes\.
- **plan\_sources**: Queue the three official state permit sources independently\.
- **read\_sources**: Read the North Carolina map and decisions, newest Virginia annual sheet, and Pennsylvania permit layer with the official county lookup\.
- **reconcile**: Count exclusions, collapse records by state and permit number, and preserve the first\-seen date when a record changes\.
- **save\_batch**: Checkpoint up to 50 checked permit rows at a time for the shared table\.
- **permits**: sink

## Version history

- 2026-11-22T08:22:16.923301Z: v1: Builds the three\-state permit table, including matched North Carolina decisions and Pennsylvania counties\.
- 2026-11-22T08:44:17.821981Z: v2: Corrects North Carolina no\-expiry dates and fills newly affected acreage\. Fixes Virginia date centuries and deduplicates multiline commodities\.
- 2026-11-22T08:52:19.835123Z: v3: Leaves North Carolina affected acreage blank, since newly affected acreage is a different measure\. Keeps the corrected dates and Virginia commodity lists\.
- 2026-11-22T09:20:20.462404Z: v4: Checks the full previous permit table to avoid rewriting unchanged records on weekly refreshes\. Keeps the existing permit key and monthly cap\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/us-state-mining-permits-12c2d09e84a4?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
