# HMV and Rarewaves data: UK 4K Blu\-ray price dataset

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

UK 4K UHD Blu\-ray listings from HMV and Rarewaves, with prices in GBP, displayed was/RRP prices, advertised offers and stock status\. Export the price data to CSV, Excel or Google Sheets\.

[Get the full dataset for free](https://www.jsonify.com/datasets/uk-4k-uhd-blu-ray-daily-price-history-4a20f55e05c8?action=get) — CSV or JSON · Email required

- Refresh: daily
- Active pipeline version: 1
- Last published: 2026-12-15T09:02:22.374881Z

## The brief

> I need this data: UK 4K UHD Blu\-ray listings from HMV and Rarewaves, with prices in GBP, displayed was/RRP prices, advertised offers and stock status\. Export the price data to CSV, Excel or Google Sheets\.

Summary from the public dataset description.

## UK 4K UHD Blu\-ray Price History / price\_history

3,367 total rows · 50 sampled · Output revision 27
Published: 2026-12-15T09:02:22.374881Z · Producing pipeline version: 1

[CSV sample](outputs/1468933064cd/price-history-3b9b0d17ff6d/sample.csv) · [JSON sample](outputs/1468933064cd/price-history-3b9b0d17ff6d/sample.json) · [Schema](outputs/1468933064cd/price-history-3b9b0d17ff6d/schema.json)

| title | price\_gbp | was\_rrp\_gbp | store | format | advertised\_discount\_pct | in\_stock | product\_url |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Memories of Murder | 19\.99 | None | Rarewaves | 4K Ultra HD | None | True | [https://www\.rarewaves\.com/products/5021866029528\-memories\-of\-murder\-4k\-uhdblu\-ray](<https://www.rarewaves.com/products/5021866029528-memories-of-murder-4k-uhdblu-ray>) |
| Star Wars: The Mandalorian and Grogu Limited Edition 4K UHD Steelbook | 36\.46 | None | Rarewaves | 4K Ultra HD | None | True | [https://www\.rarewaves\.com/products/5056719202360\-star\-wars\-the\-mandalorian\-and\-grogu](<https://www.rarewaves.com/products/5056719202360-star-wars-the-mandalorian-and-grogu>) |
| The Apartment Limited Edition | 30\.41 | None | Rarewaves | 4K Ultra HD | None | True | [https://www\.rarewaves\.com/products/5027035029368\-the\-apartment\-limited\-edition\-4k\-uhd](<https://www.rarewaves.com/products/5027035029368-the-apartment-limited-edition-4k-uhd>) |
| Gremlins | 14\.99 | None | HMV | 4K Ultra HD Blu\-ray | 20 | False | [https://hmv\.com/store/film\-tv/4k\-ultra\-hd\-blu\-ray/gremlins](<https://hmv.com/store/film-tv/4k-ultra-hd-blu-ray/gremlins>) |
| Blow Out \- The Criterion Collection | 29\.99 | None | HMV | 4K Ultra HD Blu\-ray | None | False | [https://hmv\.com/store/film\-tv/4k\-ultra\-hd\-blu\-ray/blow\-out\-the\-criterion\-collection](<https://hmv.com/store/film-tv/4k-ultra-hd-blu-ray/blow-out-the-criterion-collection>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| price\_gbp | double precision |
| was\_rrp\_gbp | double precision |
| store | text |
| format | text |
| advertised\_discount\_pct | double precision |
| in\_stock | boolean |
| product\_url | text |
| advertised\_offer | text |
| edition\_note | text |
| rank | integer |
| capture\_date | text |
| captured\_at | text |
| store\_product\_id | text |
| observation\_key | text |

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
