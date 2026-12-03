# DOT Bid Tabs: Highway Bid Results from 6 State DOTs

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Bid totals for highway construction lettings from Washington, New Jersey, Alabama, South Dakota, Florida and Colorado DOTs, with bidder names and, where published, rank and engineer's estimate\.

[Get the full dataset for free](https://www.jsonify.com/datasets/dot-bid-tabs-246bcfb75e89?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 2
- Last published: 2026-12-03T08:04:04.550305Z

## The brief

> I need this data: Bid totals for highway construction lettings from Washington, New Jersey, Alabama, South Dakota, Florida and Colorado DOTs, with bidder names and, where published, rank and engineer's estimate\.

Summary from the public dataset description.

## DOT Bid Tabs / bids

3,649 total rows · 50 sampled · Output revision 5
Published: 2026-12-03T08:04:04.550305Z · Producing pipeline version: 2

[CSV sample](outputs/bcb74a8aba47/bids-afd5201312cc/sample.csv) · [JSON sample](outputs/bcb74a8aba47/bids-afd5201312cc/sample.json) · [Schema](outputs/bcb74a8aba47/bids-afd5201312cc/schema.json)

| agency | award\_status | bid\_amount | bid\_rank | bidder\_count | bidder\_name | contract\_id | county |
| --- | --- | --- | --- | --- | --- | --- | --- |
| South Dakota Department of Transportation | None | 974594\.86 | None | None | Lehtola Builders, Inc\. | 09MQ | Spink |
| Florida Department of Transportation | Non\-Winning Bid | 3099405\.21 | 5 | None | ECONOLITE SYSTEMS, INC\. | E7V15 | PINELLAS |
| South Dakota Department of Transportation | None | 3631739\.8 | None | None | BITUMINOUS PAVING, INC\. | 06R5 | Hutchinson, Turner |
| Florida Department of Transportation | Non\-Winning Bid | 105967564\.67 | 4 | None | LEAD ENGINEERING CONTRACTORS, LLC | E8V64 | BROWARD |
| South Dakota Department of Transportation | None | 666491\.85 | None | None | MIDWEST CONTRACTING, LLC | 09MR | Grant |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| agency | text |
| award\_status | text |
| bid\_amount | double precision |
| bid\_rank | double precision |
| bidder\_count | text |
| bidder\_name | text |
| contract\_id | text |
| county | text |
| engineer\_estimate | double precision |
| first\_seen\_date | text |
| is\_low\_bid | boolean |
| letting\_date | text |
| project\_description | text |
| project\_ids | text |
| row\_key | text |
| source\_format | text |
| source\_url | text |
| state | text |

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
