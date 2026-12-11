# Olive Young, YesStyle and Stylevana data: K\-beauty price dataset

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

K\-beauty product price observations from public product pages on Olive Young Global, YesStyle, Stylevana and Amazon US\. Fields include current price, list price, advertised discount and stock status\. Export to CSV, JSON or Google Sheets\.

[Get the full dataset for free](https://www.jsonify.com/datasets/k-beauty-daily-price-tracker-05b714f9dbe0?action=get) — CSV or JSON · Email required

- Refresh: daily
- Active pipeline version: 5
- Last published: 2026-12-10T09:10:49.299930Z

## The brief

> I need this data: K\-beauty product price observations from public product pages on Olive Young Global, YesStyle, Stylevana and Amazon US\. Fields include current price, list price, advertised discount and stock status\. Export to CSV, JSON or Google Sheets\.

Summary from the public dataset description.

## K\-beauty Daily Price History / prices

635 total rows · 50 sampled · Output revision 23
Published: 2026-12-10T09:10:49.299930Z · Producing pipeline version: 5

[CSV sample](outputs/36aefab1c219/prices-fe81f9390ffe/sample.csv) · [JSON sample](outputs/36aefab1c219/prices-fe81f9390ffe/sample.json) · [Schema](outputs/36aefab1c219/prices-fe81f9390ffe/schema.json)

| advertised\_discount\_pct | brand | capture\_date | capture\_time | currency | current\_price | in\_stock | list\_price |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 33 | Torriden | 2026\-12\-02 | 2026\-12\-02T09:07:59\+00:00 | USD | 18\.62 | True | 28 |
| 14 | COSRX | 2026\-11\-22 | 2026\-11\-22T09:02:28\+00:00 | USD | 18\.8 | True | 22 |
| None | Torriden | 2026\-12\-02 | 2026\-12\-02T09:07:44\+00:00 | USD | 21\.6 | True | 27 |
| None | COSRX | 2026\-12\-07 | 2026\-12\-07T09:04:04\+00:00 | USD | 22 | True | None |
| None | Torriden | 2026\-12\-06 | 2026\-12\-06T09:04:41\+00:00 | USD | 20\.38 | None | 24 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| advertised\_discount\_pct | double precision |
| brand | text |
| capture\_date | text |
| capture\_time | text |
| currency | text |
| current\_price | double precision |
| in\_stock | boolean |
| list\_price | double precision |
| observation\_key | text |
| product | text |
| product\_key | text |
| product\_url | text |
| retailer | text |
| size | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["listings"]
  n1["panel"]
  n2["capture"]
  n3["check#95;retailers"]
  n4["prices"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n0 --> n1
  n0 --> n1
```

- **listings**: Exact product and size pages selected from the thirteen\-product panel\.
- **panel**: Load the selected single\-unit product pages\.
- **capture**: Read fresh public product pages, reject size and product mismatches, and capture displayed prices and stock\.
- **check\_retailers**: Stop the capture when any expected retailer has no verified price\.
- **prices**: Daily single\-unit displayed prices\. Advertised discounts are retailer claims, not verified savings versus historical prices\.

## Version history

- 2026-11-21T20:24:23.995084Z: v1: Created daily exact\-size K\-beauty price tracking with retained history and brand\-seller checks on Amazon\.
- 2026-11-21T20:35:45.876798Z: v2: Excluded first\-order coupon banners from advertised product discounts\.
- 2026-11-21T21:10:23.903213Z: v3: Replaced Round Lab Dokdo toner in future captures with Birch Juice sunscreen and added exact UTC capture times\. Existing history is retained\.
- 2026-11-29T19:12:19.342069Z: v4: Track all thirteen products, including renewed DIVE\-IN and Dokdo, restore retailer coverage and refuse silent whole\-store loss\.
- 2026-12-08T09:25:10.909590Z: v5: Restored the Stylevana lookup using the retailer’s exact US storefront pages while preserving prices for sold\-out items\.

## Recorded repairs

- 2026-12-08T09:08:56.039063Z: no change
- 2026-12-08T09:09:52.525638Z: repaired
- 2026-12-08T09:19:11.166608Z: no change
- 2026-12-08T09:25:17.675532Z: repaired
- 2026-12-08T09:32:13.579825Z: repaired

[Get the full dataset for free](https://www.jsonify.com/datasets/k-beauty-daily-price-tracker-05b714f9dbe0?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
