# Amazon\.eg and Noon Egypt data: daily price comparison dataset, refreshed daily

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Daily prices in Egyptian pounds for the same products on Amazon\.eg and Noon Egypt: Samsung phones, earbuds, kitchen appliances, Pampers and Nescafé\. Price, was price, discount, stock, seller\.

[Get the full dataset for free](https://www.jsonify.com/datasets/amazon-egypt-vs-noon-egypt-daily-prices-e1cc059a7f38?action=get) — CSV or JSON · Email required

- Refresh: daily
- Active pipeline version: 2
- Last published: 2026-11-30T09:06:49.957349Z

## The brief

> I need this data: Daily prices in Egyptian pounds for the same products on Amazon\.eg and Noon Egypt: Samsung phones, earbuds, kitchen appliances, Pampers and Nescafé\. Price, was price, discount, stock, seller\.

Summary from the public dataset description.

## Egypt Retail Price History / price\_history

138 total rows · 50 sampled · Output revision 3
Published: 2026-11-30T09:06:49.957349Z · Producing pipeline version: 2

[CSV sample](outputs/a022452a87f5/price-history-3b9b0d17ff6d/sample.csv) · [JSON sample](outputs/a022452a87f5/price-history-3b9b0d17ff6d/sample.json) · [Schema](outputs/a022452a87f5/price-history-3b9b0d17ff6d/schema.json)

| brand | capture\_date | discount\_pct | fulfilled\_by | in\_stock | model\_or\_size | offer\_status | price\_egp |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Braun | 2026\-11\-29 | None | Amazon | True | MQ5235 WH | ok | 3890 |
| Samsung | 2026\-11\-29 | 10\.26 | noon Express | True | 4G, 8 GB RAM / 256 GB, Gray | ok | 16950 |
| Samsung | 2026\-11\-29 | None | None | None | 4G, 4 GB RAM / 128 GB, Gray | None | None |
| Pampers | 2026\-11\-29 | 3\.06 | Amazon | True | Size 2, 60 diapers | ok | 379\.99 |
| Pampers | 2026\-11\-29 | 21\.03 | None | True | Size 4, 58 diapers | None | 398 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| brand | text |
| capture\_date | text |
| discount\_pct | double precision |
| fulfilled\_by | text |
| in\_stock | boolean |
| model\_or\_size | text |
| offer\_status | text |
| price\_egp | double precision |
| product\_name | text |
| product\_url | text |
| retailer | text |
| seller\_name | text |
| was\_price\_egp | double precision |

## How the pipeline works

```mermaid
flowchart LR
  n0["pick#95;basket"]
  n1["read#95;offer"]
  n2["pair#95;offers"]
  n3["price#95;history"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

- **pick\_basket**: Prepare the exact variants and retailer product links to check today\.
- **read\_offer**: Read the public featured offer and check the listing still shows the selected model and variant\.
- **pair\_offers**: Record every tracked listing, separating failed reads from confirmed availability and prices\.
- **price\_history**: sink

## Version history

- 2026-11-29T21:28:50.444469Z: v1: Adds a price history for exact products on Amazon Egypt and Noon Egypt\. Featured offers include the retailer’s delivery classification when it is shown\.
- 2026-11-29T22:18:54.476039Z: v2: Distinguishes failed reads from unavailable items and missing featured offers\. Refreshes the 25\-variant basket for more two\-price comparisons\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/amazon-egypt-vs-noon-egypt-daily-prices-e1cc059a7f38?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
