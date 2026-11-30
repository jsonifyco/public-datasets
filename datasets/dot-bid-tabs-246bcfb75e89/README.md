# DOT Bid Tabs: Highway Bid Results from 6 State DOTs

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

DOT bid tabs in one table: every bidder's total on highway construction lettings from WA, NJ, AL, SD, FL and CO DOTs, with rank and engineer's estimate, updated weekly\.

[Get the full dataset for free](https://www.jsonify.com/datasets/dot-bid-tabs-246bcfb75e89?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 2
- Last published: 2026-11-30T10:07:24.348638Z

## The brief

> I need this data: DOT bid tabs in one table: every bidder's total on highway construction lettings from WA, NJ, AL, SD, FL and CO DOTs, with rank and engineer's estimate, updated weekly\.

Summary from the public dataset description.

## DOT Bid Tabs / bids

3,593 total rows · 50 sampled · Output revision 4
Published: 2026-11-30T10:07:24.348638Z · Producing pipeline version: Unknown

[CSV sample](outputs/bcb74a8aba47/bids-afd5201312cc/sample.csv) · [JSON sample](outputs/bcb74a8aba47/bids-afd5201312cc/sample.json) · [Schema](outputs/bcb74a8aba47/bids-afd5201312cc/schema.json)

| row\_key | state | agency | letting\_date | contract\_id | project\_ids | county | project\_description |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 96cefb622afd6b6a05f957c706598eba15096627da0efb1c619f1447855446d3 | NJ | New Jersey Department of Transportation | 2026\-11\-24 | 26602 | F00S\(213\), 133060, 2208294, 26602 | STATEWIDE | ITS Maintenance Job Order Contract Statewide \- 2026; Federal Project No: F00S\(213\); UPC No: 133060; CE No: 2208294; DP No: 26602 |
| a871e8ba6351358cfa13a9743c917bf836d729a18e4c600a43c3ea373fc15523 | NJ | New Jersey Department of Transportation | 2026\-11\-24 | 26602 | F00S\(213\), 133060, 2208294, 26602 | STATEWIDE | ITS Maintenance Job Order Contract Statewide \- 2026; Federal Project No: F00S\(213\); UPC No: 133060; CE No: 2208294; DP No: 26602 |
| 446a8fa1de102bed33d061c331d8dc0f64731c987f3ca81996769ef2ed20e189 | NJ | New Jersey Department of Transportation | 2026\-11\-24 | 26602 | F00S\(213\), 133060, 2208294, 26602 | STATEWIDE | ITS Maintenance Job Order Contract Statewide \- 2026; Federal Project No: F00S\(213\); UPC No: 133060; CE No: 2208294; DP No: 26602 |
| 49c704a14fd2418f379c210c5b75ba824b7e497bfd378cbdbc7df967afd7dee8 | NJ | New Jersey Department of Transportation | 2026\-11\-19 | 047143590 | None | PASSAIC, MORRIS, BERGEN | Rt 287, Rt 202 to Ramapo River Contract No\. 047143590 CONCRETE PAVEMENT REHABILITATION Montville Township, Pequannock Township, Kinnelon Borough &amp; Riverdale Borough \- Morris County; Bloomingdale Borough, Pompton Lakes Borough &amp; Wanaque Borough \- Passaic County; Oakland Borough \- Bergen County |
| 2717195d5e90db3d8b2aa972135fe31c94755105c56ccd5d4ff33bb4e84f43ea | NJ | New Jersey Department of Transportation | 2026\-11\-19 | 047143590 | None | PASSAIC, MORRIS, BERGEN | Rt 287, Rt 202 to Ramapo River Contract No\. 047143590 CONCRETE PAVEMENT REHABILITATION Montville Township, Pequannock Township, Kinnelon Borough &amp; Riverdale Borough \- Morris County; Bloomingdale Borough, Pompton Lakes Borough &amp; Wanaque Borough \- Passaic County; Oakland Borough \- Bergen County |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| row\_key | text |
| state | text |
| agency | text |
| letting\_date | text |
| contract\_id | text |
| project\_ids | text |
| county | text |
| project\_description | text |
| bidder\_name | text |
| bid\_rank | double precision |
| bid\_amount | double precision |
| is\_low\_bid | boolean |
| bidder\_count | double precision |
| engineer\_estimate | double precision |
| award\_status | text |
| source\_url | text |
| source\_format | text |
| first\_seen\_date | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["published#95;bids"]
  n1["sources"]
  n2["indexes"]
  n3["hold#95;index#95;reports"]
  n4["details"]
  n5["hold#95;detail#95;reports"]
  n6["months"]
  n7["report#95;queue"]
  n8["bid#95;totals"]
  n9["publishable"]
  n10["stage#95;bid#95;batches"]
  n11["bids"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n6 --> n7
  n7 --> n8
  n8 --> n9
  n9 --> n10
  n10 --> n11
  n0 --> n1
  n0 --> n1
  n0 --> n9
```

- **published\_bids**: Previously saved bid totals, used to preserve first\-seen dates and verify the backfill was saved\.
- **sources**: Choose the six official state indexes and the letting dates to read\.
- **indexes**: Read official letting indexes and identify monthly pages, letting pages, and linked bid reports\.
- **hold\_index\_reports**: Keep directly linked reports while resolving the indexes that require another page\.
- **details**: Follow monthly and individual letting pages to official bid PDFs\.
- **hold\_detail\_reports**: Keep reports already found while resolving Washington monthly pages\.
- **months**: Find Washington’s contract reports on the appropriate monthly pages\.
- **report\_queue**: Remove duplicate report links and preserve a checkpoint for each official report\.
- **bid\_totals**: Read text\-based report headers and reported bidder totals, skipping each inaccessible or unusable report\.
- **publishable**: Validate required values, reconcile duplicate keys and low bids, and apply the monthly collection limit\.
- **stage\_bid\_batches**: Save the validated bid records in retryable batches of at most two hundred rows before updating the table\.
- **bids**: One total bid from one business on one highway construction contract\.

## Version history

- 2026-11-29T13:50:38.131743Z: v1: Checkpoint complete bid records in batches of at most 200 and retain Washington’s printed project and job identifiers\.
- 2026-11-30T10:10:32.652045Z: v2: Read Alabama’s bidder totals against each contract’s letting date, including when another date appears on the page\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/dot-bid-tabs-246bcfb75e89?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
