# Amazon\.eg and Noon Egypt price comparison dataset

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Product offer data from Amazon\.eg and Noon Egypt, including prices in Egyptian pounds, discounts, stock status, seller and fulfilment\.

[Get the full dataset for free](https://www.jsonify.com/datasets/amazon-egypt-vs-noon-egypt-daily-prices-e1cc059a7f38?action=get) — CSV or JSON · Email required

- Refresh: daily
- Active pipeline version: 2
- Last published: 2026-12-15T09:03:38.568905Z

## The brief

> I need this data: Product offer data from Amazon\.eg and Noon Egypt, including prices in Egyptian pounds, discounts, stock status, seller and fulfilment\.

Summary from the public dataset description.

## Egypt Retail Price History / price\_history

888 total rows · 50 sampled · Output revision 18
Published: 2026-12-15T09:03:38.568905Z · Producing pipeline version: 2

[CSV sample](outputs/a022452a87f5/price-history-3b9b0d17ff6d/sample.csv) · [JSON sample](outputs/a022452a87f5/price-history-3b9b0d17ff6d/sample.json) · [Schema](outputs/a022452a87f5/price-history-3b9b0d17ff6d/schema.json)

| product\_name | brand | price\_egp | was\_price\_egp | discount\_pct | retailer | model\_or\_size | product\_url |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Braun MultiQuick 5 Hand Blender | Braun | 3890 | None | None | amazon\_eg | MQ5235 WH | [https://www\.amazon\.eg/dp/B0C9XNMLNP?language=en\_AE](<https://www.amazon.eg/dp/B0C9XNMLNP?language=en_AE>) |
| Galaxy A17 | Samsung | 16950 | 18888 | 10\.26 | noon\_eg | 4G, 8 GB RAM / 256 GB, Gray | [https://www\.noon\.com/egypt\-en/galaxy\-a17\-dual\-sim\-4g\-gray\-8gb\-ram\-256gb\-middle\-east\-version/N70214274V/p/](<https://www.noon.com/egypt-en/galaxy-a17-dual-sim-4g-gray-8gb-ram-256gb-middle-east-version/N70214274V/p/>) |
| Galaxy A16 | Samsung | None | None | None | amazon\_eg | 4G, 4 GB RAM / 128 GB, Gray | [https://www\.amazon\.eg/dp/B0DM1R9X2P?language=en\_AE](<https://www.amazon.eg/dp/B0DM1R9X2P?language=en_AE>) |
| Pampers Baby Dry Taped Diapers | Pampers | 379\.99 | 392 | 3\.06 | amazon\_eg | Size 2, 60 diapers | [https://www\.amazon\.eg/dp/B08X68PNCQ?language=en\_AE](<https://www.amazon.eg/dp/B08X68PNCQ?language=en_AE>) |
| Pampers Premium Extra Care Taped Diapers | Pampers | 398 | 504 | 21\.03 | amazon\_eg | Size 4, 58 diapers | [https://www\.amazon\.eg/dp/B0BF5DP9RN?language=en\_AE](<https://www.amazon.eg/dp/B0BF5DP9RN?language=en_AE>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| product\_name | text |
| brand | text |
| price\_egp | double precision |
| was\_price\_egp | double precision |
| discount\_pct | double precision |
| retailer | text |
| model\_or\_size | text |
| product\_url | text |
| capture\_date | text |
| in\_stock | boolean |
| offer\_status | text |
| seller\_name | text |
| fulfilled\_by | text |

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
