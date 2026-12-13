# Olive Young, YesStyle and Stylevana data: K\-beauty price dataset

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

K\-beauty product price observations from public product pages on Olive Young Global, YesStyle, Stylevana and Amazon US\. Fields include current price, list price, advertised discount and stock status\. Export to CSV, JSON or Google Sheets\.

[Get the full dataset for free](https://www.jsonify.com/datasets/k-beauty-daily-price-tracker-05b714f9dbe0?action=get) — CSV or JSON · Email required

- Refresh: daily
- Active pipeline version: 5
- Last published: 2026-12-13T09:09:59.207684Z

## The brief

> I need this data: K\-beauty product price observations from public product pages on Olive Young Global, YesStyle, Stylevana and Amazon US\. Fields include current price, list price, advertised discount and stock status\. Export to CSV, JSON or Google Sheets\.

Summary from the public dataset description.

## K\-beauty Daily Price History / prices

753 total rows · 50 sampled · Output revision 26
Published: 2026-12-13T09:09:59.207684Z · Producing pipeline version: 5

[CSV sample](outputs/36aefab1c219/prices-fe81f9390ffe/sample.csv) · [JSON sample](outputs/36aefab1c219/prices-fe81f9390ffe/sample.json) · [Schema](outputs/36aefab1c219/prices-fe81f9390ffe/schema.json)

| capture\_date | retailer | brand | product | size | product\_key | product\_url | currency |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2026\-12\-02 | Olive Young Global | Torriden | DIVE\-IN Soothing Cream | 100ml | torriden\_dive\_in\_soothing\_cream\_100ml | [https://global\.oliveyoung\.com/product/detail?prdtNo=GA260540587](<https://global.oliveyoung.com/product/detail?prdtNo=GA260540587>) | USD |
| 2026\-11\-22 | Olive Young Global | COSRX | Advanced Snail 96 Mucin Power Essence | 100ml | cosrx\_advanced\_snail\_96\_mucin\_power\_essence\_100ml | [https://global\.oliveyoung\.com/product/detail?prdtNo=GA210000530](<https://global.oliveyoung.com/product/detail?prdtNo=GA210000530>) | USD |
| 2026\-12\-02 | Stylevana | Torriden | DIVE\-IN Soothing Cream | 100ml | torriden\_dive\_in\_soothing\_cream\_100ml | [https://www\.stylevana\.com/en\_US/deal\-torriden\-dive\-in\-low\-molecule\-hyaluronic\-acid\-soothing\-cream\-100ml\.html](<https://www.stylevana.com/en_US/deal-torriden-dive-in-low-molecule-hyaluronic-acid-soothing-cream-100ml.html>) | USD |
| 2026\-12\-13 | Stylevana | Beauty of Joseon | Glow Serum Propolis \+ Niacinamide | 30ml | beauty\_of\_joseon\_glow\_serum\_propolis\_niacinamide\_30ml | [https://www\.stylevana\.com/en\_US/beauty\-of\-joseon\-glow\-serum\-propolis\-niacinamide\-30ml24182\.html](<https://www.stylevana.com/en_US/beauty-of-joseon-glow-serum-propolis-niacinamide-30ml24182.html>) | USD |
| 2026\-12\-07 | Olive Young Global | COSRX | Advanced Snail 96 Mucin Power Essence | 100ml | cosrx\_advanced\_snail\_96\_mucin\_power\_essence\_100ml | [https://global\.oliveyoung\.com/product/detail?prdtNo=GA210000530](<https://global.oliveyoung.com/product/detail?prdtNo=GA210000530>) | USD |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| capture\_date | text |
| retailer | text |
| brand | text |
| product | text |
| size | text |
| product\_key | text |
| product\_url | text |
| currency | text |
| observation\_key | text |
| list\_price | double precision |
| advertised\_discount\_pct | double precision |
| current\_price | double precision |
| in\_stock | boolean |
| capture\_time | text |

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
