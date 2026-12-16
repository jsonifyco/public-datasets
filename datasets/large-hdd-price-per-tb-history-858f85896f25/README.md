# Newegg, Memory Express and B&amp;H hard drive price\-per\-TB dataset

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Hard drive offer data from Newegg\.ca, Memory Express, Newegg\.com and B&amp;H Photo, including listed price, previous price, seller, condition and stock status in CAD or USD\.

[Get the full dataset for free](https://www.jsonify.com/datasets/large-hdd-price-per-tb-history-858f85896f25?action=get) — CSV or JSON · Email required

- Refresh: daily
- Active pipeline version: 2
- Last published: 2026-12-15T09:02:50.807020Z

## The brief

> I need this data: Hard drive offer data from Newegg\.ca, Memory Express, Newegg\.com and B&amp;H Photo, including listed price, previous price, seller, condition and stock status in CAD or USD\.

Summary from the public dataset description.

## Large HDD price history / prices

3,439 total rows · 50 sampled · Output revision 19
Published: 2026-12-15T09:02:50.807020Z · Producing pipeline version: 2

[CSV sample](outputs/5d1f9ae99878/prices-fe81f9390ffe/sample.csv) · [JSON sample](outputs/5d1f9ae99878/prices-fe81f9390ffe/sample.json) · [Schema](outputs/5d1f9ae99878/prices-fe81f9390ffe/schema.json)

| model | brand | price | currency | capacity\_tb | price\_per\_tb | retailer | country |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 4XB7A69714 | Toshiba | 374 | CAD | 18 | 20\.7778 | Newegg\.ca | CA |
| 4XB7A69714 | Toshiba | 374 | CAD | 18 | 20\.7778 | Newegg\.ca | CA |
| 4XB7A69714 | Toshiba | 374 | CAD | 18 | 20\.7778 | Newegg\.ca | CA |
| 4XB7A69714 | Toshiba | 374 | CAD | 18 | 20\.7778 | Newegg\.ca | CA |
| ST16000NM010G\-HP\-NOTRAY | Seagate | 349 | USD | 16 | 21\.8125 | Newegg\.com | US |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| model | text |
| brand | text |
| price | double precision |
| currency | text |
| capacity\_tb | integer |
| price\_per\_tb | double precision |
| retailer | text |
| country | text |
| in\_stock | boolean |
| product\_url | text |
| capture\_time | text |
| product\_line | text |
| drive\_type | text |
| condition | text |
| sold\_by | text |
| was\_price | double precision |
| is\_bundle | boolean |
| units\_in\_bundle | integer |

## How the pipeline works

```mermaid
flowchart LR
  n0["searches"]
  n1["offers"]
  n2["sample"]
  n3["prices"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

- **searches**: Prepare searches across retailers and drive capacities\.
- **offers**: Read the current offer and drive identity from each retailer listing\.
- **sample**: Keep distinct offers up to the per\-retailer sample limit\.
- **prices**: sink

## Version history

- 2026-11-28T08:37:27.969362Z: v1: Track large HDD item prices per TB before shipping and keep every capture\.
- 2026-11-28T09:20:39.926349Z: v2: Record drive counts independently of whether a bundle has a comparable price per TB\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/large-hdd-price-per-tb-history-858f85896f25?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
