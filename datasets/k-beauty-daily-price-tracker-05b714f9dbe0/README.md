# Olive Young, YesStyle and Stylevana data: K\-beauty price dataset

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

K\-beauty product price observations from public product pages on Olive Young Global, YesStyle, Stylevana and Amazon US\. Fields include current price, list price, advertised discount and stock status\. Export to CSV, JSON or Google Sheets\.

[Get the full dataset for free](https://www.jsonify.com/datasets/k-beauty-daily-price-tracker-05b714f9dbe0?action=get) — CSV or JSON · Email required

- Refresh: daily
- Active pipeline version: 5
- Last published: 2026-12-15T09:09:54.224404Z

## The brief

> I need this data: K\-beauty product price observations from public product pages on Olive Young Global, YesStyle, Stylevana and Amazon US\. Fields include current price, list price, advertised discount and stock status\. Export to CSV, JSON or Google Sheets\.

Summary from the public dataset description.

## K\-beauty Daily Price History / prices

832 total rows · 50 sampled · Output revision 28
Published: 2026-12-15T09:09:54.224404Z · Producing pipeline version: 5

[CSV sample](outputs/36aefab1c219/prices-fe81f9390ffe/sample.csv) · [JSON sample](outputs/36aefab1c219/prices-fe81f9390ffe/sample.json) · [Schema](outputs/36aefab1c219/prices-fe81f9390ffe/schema.json)

| product | brand | current\_price | currency | list\_price | advertised\_discount\_pct | retailer | size |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DIVE\-IN Soothing Cream | Torriden | 18\.62 | USD | 28 | 33 | Olive Young Global | 100ml |
| Advanced Snail 96 Mucin Power Essence | COSRX | 18\.8 | USD | 22 | 14 | Olive Young Global | 100ml |
| DIVE\-IN Soothing Cream | Torriden | 21\.6 | USD | 27 | None | Stylevana | 100ml |
| Glow Serum Propolis \+ Niacinamide | Beauty of Joseon | 13\.6 | USD | 17 | None | Stylevana | 30ml |
| Advanced Snail 96 Mucin Power Essence | COSRX | 22 | USD | None | None | Olive Young Global | 100ml |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| product | text |
| brand | text |
| current\_price | double precision |
| currency | text |
| list\_price | double precision |
| advertised\_discount\_pct | double precision |
| retailer | text |
| size | text |
| product\_url | text |
| capture\_date | text |
| in\_stock | boolean |
| capture\_time | text |
| product\_key | text |
| observation\_key | text |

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
