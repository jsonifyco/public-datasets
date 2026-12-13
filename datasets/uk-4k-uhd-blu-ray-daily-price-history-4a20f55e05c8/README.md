# HMV and Rarewaves data: UK 4K Blu\-ray price dataset

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

UK 4K UHD Blu\-ray listings from HMV and Rarewaves, with prices in GBP, displayed was/RRP prices, advertised offers and stock status\. Export the price data to CSV, Excel or Google Sheets\.

[Get the full dataset for free](https://www.jsonify.com/datasets/uk-4k-uhd-blu-ray-daily-price-history-4a20f55e05c8?action=get) — CSV or JSON · Email required

- Refresh: daily
- Active pipeline version: 1
- Last published: 2026-12-13T09:03:22.163435Z

## The brief

> I need this data: UK 4K UHD Blu\-ray listings from HMV and Rarewaves, with prices in GBP, displayed was/RRP prices, advertised offers and stock status\. Export the price data to CSV, Excel or Google Sheets\.

Summary from the public dataset description.

## UK 4K UHD Blu\-ray Price History / price\_history

3,074 total rows · 50 sampled · Output revision 25
Published: 2026-12-13T09:03:22.163435Z · Producing pipeline version: 1

[CSV sample](outputs/1468933064cd/price-history-3b9b0d17ff6d/sample.csv) · [JSON sample](outputs/1468933064cd/price-history-3b9b0d17ff6d/sample.json) · [Schema](outputs/1468933064cd/price-history-3b9b0d17ff6d/schema.json)

| store | title | format | edition\_note | product\_url | store\_product\_id | captured\_at | capture\_date |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Rarewaves | Memories of Murder | 4K Ultra HD | Dual Format | [https://www\.rarewaves\.com/products/5021866029528\-memories\-of\-murder\-4k\-uhdblu\-ray](<https://www.rarewaves.com/products/5021866029528-memories-of-murder-4k-uhdblu-ray>) | 5021866029528 | 2026\-12\-01T09:05:50\.689651\+00:00 | 2026\-12\-01 |
| Rarewaves | Star Wars: The Mandalorian and Grogu Limited Edition 4K UHD Steelbook | 4K Ultra HD | Steelbook | [https://www\.rarewaves\.com/products/5056719202360\-star\-wars\-the\-mandalorian\-and\-grogu](<https://www.rarewaves.com/products/5056719202360-star-wars-the-mandalorian-and-grogu>) | 5056719202360 | 2026\-12\-12T09:01:40\.732437\+00:00 | 2026\-12\-12 |
| Rarewaves | The Apartment Limited Edition | 4K Ultra HD | Limited Edition | [https://www\.rarewaves\.com/products/5027035029368\-the\-apartment\-limited\-edition\-4k\-uhd](<https://www.rarewaves.com/products/5027035029368-the-apartment-limited-edition-4k-uhd>) | 5027035029368 | 2026\-12\-09T09:00:38\.422717\+00:00 | 2026\-12\-09 |
| HMV | Gremlins | 4K Ultra HD Blu\-ray | Gremlins | [https://hmv\.com/store/film\-tv/4k\-ultra\-hd\-blu\-ray/gremlins](<https://hmv.com/store/film-tv/4k-ultra-hd-blu-ray/gremlins>) | 591297 | 2026\-11\-25T09:00:28\.192798\+00:00 | 2026\-11\-25 |
| HMV | Blow Out \- The Criterion Collection | 4K Ultra HD Blu\-ray | Blow Out \- The Criterion Collection | [https://hmv\.com/store/film\-tv/4k\-ultra\-hd\-blu\-ray/blow\-out\-the\-criterion\-collection](<https://hmv.com/store/film-tv/4k-ultra-hd-blu-ray/blow-out-the-criterion-collection>) | 334909 | 2026\-12\-07T09:07:55\.932398\+00:00 | 2026\-12\-07 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| store | text |
| title | text |
| format | text |
| edition\_note | text |
| product\_url | text |
| store\_product\_id | text |
| captured\_at | text |
| capture\_date | text |
| observation\_key | text |
| was\_rrp\_gbp | double precision |
| advertised\_discount\_pct | double precision |
| price\_gbp | double precision |
| advertised\_offer | text |
| in\_stock | boolean |
| rank | integer |

## How the pipeline works

```mermaid
flowchart LR
  n0["prior#95;captures"]
  n1["stores"]
  n2["ranked#95;titles"]
  n3["refresh#95;retained"]
  n4["price#95;history"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n0 --> n1
  n0 --> n2
```

- **prior\_captures**: Previously captured product identities to retain when importing an earlier capture; empty for a new tracker\.
- **stores**: Start a fresh UTC capture for HMV and Rarewaves\.
- **ranked\_titles**: Read each store’s bestselling 4K selection and retain every title seen on earlier days\.
- **refresh\_retained**: Reuse today’s ranked prices and revisit product pages for titles that dropped out of the chart\.
- **price\_history**: Daily GBP price observations, preserving earlier captures and separately recording retailer reference prices\.

## Version history

- 2026-11-19T11:19:41.748123Z: v1: Adds daily HMV and Rarewaves 4K UHD price history and keeps refreshing previously captured titles\.

## Recorded repairs

- 2026-11-21T09:01:25.276218Z: no change
- 2026-11-21T09:01:54.639560Z: repaired
- 2026-11-21T09:03:15.088066Z: repaired

[Get the full dataset for free](https://www.jsonify.com/datasets/uk-4k-uhd-blu-ray-daily-price-history-4a20f55e05c8?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
