# DOT Bid Tabs: Highway Bid Results from 6 State DOTs

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Highway construction bid totals from Washington, New Jersey, Alabama, South Dakota, Florida and Colorado DOTs, with bidder names and, where published, rank and engineer's estimate\.

[Get the full dataset for free](https://www.jsonify.com/datasets/dot-bid-tabs-246bcfb75e89?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 2
- Last published: 2026-12-10T08:03:41.498766Z

## The brief

> I need this data: Highway construction bid totals from Washington, New Jersey, Alabama, South Dakota, Florida and Colorado DOTs, with bidder names and, where published, rank and engineer's estimate\.

Summary from the public dataset description.

## DOT Bid Tabs / bids

3,707 total rows · 50 sampled · Output revision 6
Published: 2026-12-10T08:03:41.498766Z · Producing pipeline version: 2

[CSV sample](outputs/bcb74a8aba47/bids-afd5201312cc/sample.csv) · [JSON sample](outputs/bcb74a8aba47/bids-afd5201312cc/sample.json) · [Schema](outputs/bcb74a8aba47/bids-afd5201312cc/schema.json)

| row\_key | state | agency | letting\_date | contract\_id | project\_ids | county | project\_description |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 810c995ed77df43d058483de2c5d1587dc23ad4af0201688fe9dcd45bd38889a | SD | South Dakota Department of Transportation | 2026\-10\-07 | 09MQ | BRO\-B 8058\(34\) | Spink | Structure \(4\-12x12 CIP RCBC\) &amp; Approach Grading |
| a280ab7ff6aad54fea7c69b51297a670f53c9f40b0ca46a511abf7618f9022d1 | FL | Florida Department of Transportation | 2026\-11\-19 | E6Q61\-R0 | 44603837201 | MIAMI\-DADE | ASPHALT REPAIR MIAMI\-DADE COUNTY \- ROUTINE MAINTENANCE |
| 97151157c57352f1f4a86d4d27fa5889e3f3c061a48cc36ef19ec498e754c3dd | FL | Florida Department of Transportation | 2026\-11\-04 | E7V15 | 45408415201 | PINELLAS | I\-275/SR 687 \- ITS COMMUNICATION SYSTEM |
| 793a6f83e33752cb190c9755000a76d100fe0aa315c430b22049e5c735735c0d | SD | South Dakota Department of Transportation | 2026\-10\-07 | 06R5 | NH\-P 0044\(232\)377 | Hutchinson, Turner | Cold Milling, Asphalt Concrete Resurfacing, Modify Intersection, Structure \(10x4 Precast RCBC\) &amp; Pipe Work |
| 7da98da70f78706eb1a28b58b5dd820d5e59081cd340f1c06a2f6347c2c44203 | FL | Florida Department of Transportation | 2026\-11\-19 | E6Q60\-R0 | 45107737201 | MIAMI\-DADE | DRAINAGE CLEANING MIAMI\-DADE COUNTY \- ROUTINE MAINTENANCE |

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
| bidder\_count | text |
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
