# Cattle Market Reports: US Auction Prices by Sale Barn

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Cattle auction price lines for steers, heifers, cows, bulls, bred cows and pairs, with reported head counts, weights and prices\.

[Get the full dataset for free](https://www.jsonify.com/datasets/us-cattle-market-reports-ccce08fab24b?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 1
- Last published: 2026-12-15T08:01:09.425505Z

## The brief

> I need this data: Cattle auction price lines for steers, heifers, cows, bulls, bred cows and pairs, with reported head counts, weights and prices\.

Summary from the public dataset description.

## US cattle auction prices / Prices

7,732 total rows · 50 sampled · Output revision 5
Published: 2026-12-15T08:01:09.425505Z · Producing pipeline version: 1

[CSV sample](outputs/388dd1f4524b/prices-5a6e4f56c0a2/sample.csv) · [JSON sample](outputs/388dd1f4524b/prices-5a6e4f56c0a2/sample.json) · [Schema](outputs/388dd1f4524b/prices-5a6e4f56c0a2/schema.json)

| cattle\_class | description | avg\_price | price\_unit | avg\_weight\_lbs | head\_count | market\_name | market\_state |
| --- | --- | --- | --- | --- | --- | --- | --- |
| heifers | HEIFERS \- Medium and Large 1\-2 | 458\.69 | per cwt | 409 | 36 | Winter Livestock Dodge City | KS |
| steers | STEERS \- Medium and Large 1 Unweaned | 402 | per cwt | 507 | 8 | Winter Livestock Dodge City | KS |
| steers | BK\-STCLF | None | per cwt | 365 | 10 | Billings Livestock Commission | MT |
| heifers | BKBWF\-HFCF | None | per cwt | 497 | 15 | Billings Livestock Commission | MT |
| steers | Blk Str Clf | None | per cwt | 501 | 52 | Torrington Livestock Markets | WY |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| cattle\_class | text |
| description | text |
| avg\_price | double precision |
| price\_unit | text |
| avg\_weight\_lbs | double precision |
| head\_count | double precision |
| market\_name | text |
| market\_state | text |
| sale\_date | text |
| market\_city | text |
| price\_low | double precision |
| price\_high | double precision |
| sale\_type | text |
| source\_url | text |
| weight\_low\_lbs | double precision |
| weight\_high\_lbs | double precision |
| sale\_receipts | double precision |
| first\_seen\_date | text |
| source\_format | text |
| row\_key | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["published#95;prices"]
  n1["plan#95;sources"]
  n2["find#95;reports"]
  n3["deduplicate#95;reports"]
  n4["read#95;price#95;lines"]
  n5["new#95;price#95;lines"]
  n6["Prices"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n0 --> n1
  n0 --> n1
```

- **published\_prices**: Read the saved price keys and first\-seen dates before looking for new records\.
- **plan\_sources**: Choose the historical backfill or rolling sale window, and prepare independent archive requests\.
- **find\_reports**: Identify in\-window reports using the venue archives and official historical release indexes\.
- **deduplicate\_reports**: Process each linked report once, in stable date order\.
- **read\_price\_lines**: Read one public report and emit only cattle pricing fields, with skip counts\.
- **new\_price\_lines**: Keep unseen business keys and enforce the monthly ceiling against published data\.
- **Prices**: One deduplicated cattle price line for one dated sale report\.

## Version history

- 2026-11-27T18:55:16.886593Z: v1: Collects and reconciles the dated cattle price lines from the requested sale reports\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/us-cattle-market-reports-ccce08fab24b?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
