# UK merchant timber prices

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Publicly displayed UK timber offers, with qualifying GBP prices and listings without a verified price reported separately\.

[Get the full dataset for free](https://www.jsonify.com/datasets/uk-timber-prices-merchant-benchmarks-f33ab566d0b4?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 3
- Last published: 2026-12-14T06:14:03.347443Z

## The brief

> I need this data: Publicly displayed UK timber offers, with qualifying GBP prices and listings without a verified price reported separately\.

Summary from the public dataset description.

## UK merchant timber prices / prices

48 total rows · 10 sampled · Output revision 4
Published: 2026-12-14T06:14:03.347443Z · Producing pipeline version: 3

[CSV sample](outputs/5bbf4d40e3ea/prices-fe81f9390ffe/sample.csv) · [JSON sample](outputs/5bbf4d40e3ea/prices-fe81f9390ffe/sample.json) · [Schema](outputs/5bbf4d40e3ea/prices-fe81f9390ffe/schema.json)

| product\_name | merchant | price\_gbp | access\_note | collected\_at | dimension\_basis | grade\_treatment | in\_stock |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TG4 Roof &amp; Flooring OSB3 Sheet \- 18 x 590 x 2440mm | Wickes | 19\.5 | Click &amp; Collect requires selecting a store; delivery stock check requires entering a postcode | 2026\-12\-14T06:12:15\.731981\+00:00 | stated | OSB3; Formaldehyde Class E1; tongue and grooved on all 4 edges; Moisture Resistant: No; Interior use; not treated | None |
| Wickes Kiln Dried Regularised Treated C24 Timber \- 45 x 145 4800mm | Wickes | 37 | Price publicly visible when logged out; login prompts relate only to saving the project list | 2026\-12\-14T06:13:07\.872766\+00:00 | actual | C24 strength graded, regularised, kiln dried, pressure treated | None |
| General Purpose MDF Sheet \- 18 x 1220 x 2440mm | Wickes | 30 | Price £30 is displayed on the product page without requiring login\. | 2026\-12\-14T06:11:51\.293323\+00:00 | stated | Formaldehyde Class E1; interior use; not moisture resistant; not structural | None |
| Wickes Pro Timber Deck Board \- 27 x 144 x 2400mm | Wickes | 14 | Postcode is required to check delivery stock and add to basket; Click &amp; Collect requires selecting a store or postcode | 2026\-12\-14T06:11:25\.472808\+00:00 | stated | Pressure treated, UC3, kiln dried, grooved, reversible natural pine | None |
| General Purpose Plywood 2440 x 1220 x 18mm | Selco | 32\.22 | Log in to buy button shown; public price is visible without login\. Click &amp; Collect requires choosing a branch\. | 2026\-12\-14T06:05:40\.022917\+00:00 | stated | CE2\+ structurally rated; B/BB face; EN636\-2 use class stated; formaldehyde emission class E1; smooth sanded; suitable for external covered applications | None |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| product\_name | text |
| merchant | text |
| price\_gbp | double precision |
| access\_note | text |
| collected\_at | text |
| dimension\_basis | text |
| grade\_treatment | text |
| in\_stock | boolean |
| length\_mm | integer |
| price\_evidence | text |
| price\_ex\_vat | double precision |
| price\_inc\_vat | double precision |
| product\_family | text |
| product\_url | text |
| record\_type | text |
| stock\_context | text |
| thickness\_mm | double precision |
| timber\_type\_species | text |
| trade\_bulk\_price | text |
| unit | text |
| width\_mm | integer |

## UK merchant timber prices / coverage

102 total rows · 50 sampled · Output revision 4
Published: 2026-12-14T06:14:03.347443Z · Producing pipeline version: 3

[CSV sample](outputs/5bbf4d40e3ea/coverage-c3a3091b9d32/sample.csv) · [JSON sample](outputs/5bbf4d40e3ea/coverage-c3a3091b9d32/sample.json) · [Schema](outputs/5bbf4d40e3ea/coverage-c3a3091b9d32/schema.json)

| merchant | requested\_family | collected\_at | coverage\_note | product\_url | record\_type |
| --- | --- | --- | --- | --- | --- |
| Travis Perkins | Treated carcassing 47x100 | 2026\-12\-14T06:10:23\.064692\+00:00 | No qualifying public product price verified\. | [https://www\.travisperkins\.co\.uk/treated\-timber/47mm\-x\-100mm\-x\-2\-4m\-regularised\-treated\-sawn\-timber\-c24/p/206905](<https://www.travisperkins.co.uk/treated-timber/47mm-x-100mm-x-2-4m-regularised-treated-sawn-timber-c24/p/206905>) | coverage |
| Jewson | Decking boards | 2026\-12\-14T06:01:08\.958964\+00:00 | Jewson asks for a location to show local prices; no logged\-out price verified without a location\. | [https://www\.jewson\.co\.uk/p/redwood\-decking\-treated\-pefc\-32\-x\-150\-x\-4800mm\-act\-size\-26\-x\-141\-PR321548](<https://www.jewson.co.uk/p/redwood-decking-treated-pefc-32-x-150-x-4800mm-act-size-26-x-141-PR321548>) | coverage |
| Travis Perkins | Structural plywood | 2026\-12\-14T06:10:16\.130430\+00:00 | No qualifying public product price verified\. | [https://www\.travisperkins\.co\.uk/plywood/18mm\-x\-2440mm\-x\-1220mm\-softwood\-shuttering\-plywood/p/683573](<https://www.travisperkins.co.uk/plywood/18mm-x-2440mm-x-1220mm-softwood-shuttering-plywood/p/683573>) | coverage |
| Travis Perkins | Treated carcassing 47x100 | 2026\-12\-14T06:10:29\.729454\+00:00 | No qualifying public product price verified\. | [https://www\.travisperkins\.co\.uk/treated\-timber/47mm\-x\-100mm\-x\-4\-8m\-regularised\-treated\-sawn\-timber\-c24/p/206910](<https://www.travisperkins.co.uk/treated-timber/47mm-x-100mm-x-4-8m-regularised-treated-sawn-timber-c24/p/206910>) | coverage |
| B&amp;Q | Treated carcassing 47x150 | 2026\-12\-14T06:00:59\.506032\+00:00 | B&amp;Q direct seller not confirmed; marketplace prices excluded\. | [https://www\.diy\.com/departments/47mm\-x\-150mm\-sawn\-treated\-timber\-c24\-6\-x\-2\-2\-4m\-pack\-of\-20/5678904001201\_BQ\.prd](<https://www.diy.com/departments/47mm-x-150mm-sawn-treated-timber-c24-6-x-2-2-4m-pack-of-20/5678904001201_BQ.prd>) | coverage |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| merchant | text |
| requested\_family | text |
| collected\_at | text |
| coverage\_note | text |
| product\_url | text |
| record\_type | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["products"]
  n1["product#95;panel"]
  n2["check#95;product"]
  n3["validate#95;panel"]
  n4["separate#95;offers"]
  n5["prices"]
  n6["coverage"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n0 --> n1
  n4 --> n6
  n4 --> n5
  n0 --> n1
```

- **products**: Benchmark product pages across the five UK merchants\.
- **product\_panel**: Load distinct merchant product pages from the common timber comparison panel\.
- **check\_product**: Read the logged\-out offer, validate quoted prices and distinguish access gaps from verified stock\.
- **validate\_panel**: Keep an empty or incomplete collection from replacing a usable benchmark\.
- **separate\_offers**: Separate verified merchant prices from unverified listings and account notices\.
- **prices**: Verified logged\-out timber product prices in GBP\.
- **coverage**: Product pages without a verified qualifying public price\.

## Version history

- 2026-11-30T16:08:09.423706Z: v1: Adds weekly merchant timber price comparisons, separating location\-dependent availability, advertised trade tiers and listings without verified public prices\.
- 2026-12-01T09:10:04.669096Z: v2: A product returning an extra field no longer stops the merchant price refresh\. Published columns and price verification remain unchanged\.
- 2026-12-01T09:21:55.971721Z: v3: Keeps verified timber prices updating when an individual listing cannot be read, and avoids double\-counting Wickes and Travis Perkins products with alternate URLs\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/uk-timber-prices-merchant-benchmarks-f33ab566d0b4?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
