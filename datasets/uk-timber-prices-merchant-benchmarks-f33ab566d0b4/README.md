# UK merchant timber prices

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Publicly displayed UK timber offers, with qualifying GBP prices and listings without a verified price reported separately\.

[Get the full dataset for free](https://www.jsonify.com/datasets/uk-timber-prices-merchant-benchmarks-f33ab566d0b4?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 3
- Last published: 2026-12-07T06:10:09.574046Z

## The brief

> I need this data: Publicly displayed UK timber offers, with qualifying GBP prices and listings without a verified price reported separately\.

Summary from the public dataset description.

## UK merchant timber prices / prices

79 total rows · 10 sampled · Output revision 3
Published: 2026-12-07T06:10:09.574046Z · Producing pipeline version: 3

[CSV sample](outputs/5bbf4d40e3ea/prices-fe81f9390ffe/sample.csv) · [JSON sample](outputs/5bbf4d40e3ea/prices-fe81f9390ffe/sample.json) · [Schema](outputs/5bbf4d40e3ea/prices-fe81f9390ffe/schema.json)

| access\_note | collected\_at | dimension\_basis | grade\_treatment | in\_stock | length\_mm | merchant | price\_evidence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Public price shown logged out; 'Log in to buy' prompt appears for purchase only | 2026\-12\-07T06:04:25\.412117\+00:00 | stated | OSB3 structural board, BBA approved, zero added formaldehyde | None | 2440 | Selco | £19\.39 Ex VAT £23\.27 Inc VAT |
| Trade price requires unlocking via Access Trade Price account | 2026\-12\-07T06:07:24\.094550\+00:00 | stated | UC4 pressure treated, incised, green | None | 2400 | Travis Perkins | Retail price £17\.46 each £14\.55 ex\. vat |
| Access Trade Price and the UNLOCK 14% OFF price require an account; the public retail ticket is visible without login\. | 2026\-12\-07T06:08:35\.774743\+00:00 | stated | C24 strength graded; Treatment Class 2; high pressure treated with Tanalith E \(or similar\); kiln dried; regularised | None | 2400 | Travis Perkins | Retail price £11\.23 each £9\.36 ex\. vat |
| The 12% unlock price \(£27\.18 Inc\. VAT\) and Access Trade Price require unlocking/account access; the public retail price is £31\.06 Inc\. VAT | 2026\-12\-07T06:08:56\.775873\+00:00 | nominal | C24 strength graded, kiln dried, regularised, Tanalith E pressure treated, Treatment Class 2 | None | 4200 | Travis Perkins | Retail price £31\.06 each £25\.88 ex\. vat |
| Club member 10% off when you spend £50 requires a club card and is not included in price\_gbp\. | 2026\-12\-07T06:01:04\.850259\+00:00 | stated | BB/CC; Unfinished | None | 2440 | B&amp;Q | £27\.65 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| access\_note | text |
| collected\_at | text |
| dimension\_basis | text |
| grade\_treatment | text |
| in\_stock | text |
| length\_mm | integer |
| merchant | text |
| price\_evidence | text |
| price\_ex\_vat | double precision |
| price\_gbp | double precision |
| price\_inc\_vat | double precision |
| product\_family | text |
| product\_name | text |
| product\_url | text |
| record\_type | text |
| stock\_context | text |
| thickness\_mm | double precision |
| timber\_type\_species | text |
| trade\_bulk\_price | text |
| unit | text |
| width\_mm | integer |

## UK merchant timber prices / coverage

71 total rows · 10 sampled · Output revision 3
Published: 2026-12-07T06:10:09.574046Z · Producing pipeline version: 3

[CSV sample](outputs/5bbf4d40e3ea/coverage-c3a3091b9d32/sample.csv) · [JSON sample](outputs/5bbf4d40e3ea/coverage-c3a3091b9d32/sample.json) · [Schema](outputs/5bbf4d40e3ea/coverage-c3a3091b9d32/schema.json)

| collected\_at | coverage\_note | merchant | product\_url | record\_type | requested\_family |
| --- | --- | --- | --- | --- | --- |
| 2026\-12\-07T06:01:43\.734503\+00:00 | Jewson asks for a location to show local prices; no logged\-out price verified without a location\. | Jewson | [https://www\.jewson\.co\.uk/p/caberwood\-mdf\-pro\-moisture\-resistant\-2440\-x\-1220\-x\-18mm\-FMDF18MR](<https://www.jewson.co.uk/p/caberwood-mdf-pro-moisture-resistant-2440-x-1220-x-18mm-FMDF18MR>) | coverage | MDF |
| 2026\-12\-07T06:01:34\.424979\+00:00 | Jewson asks for a location to show local prices; no logged\-out price verified without a location\. | Jewson | [https://www\.jewson\.co\.uk/p/hardwood\-plywood\-poplar\-core\-fsc\-2440\-x\-1220\-x\-12mm\-PEGF8412](<https://www.jewson.co.uk/p/hardwood-plywood-poplar-core-fsc-2440-x-1220-x-12mm-PEGF8412>) | coverage | Hardwood\-faced plywood |
| 2026\-12\-07T06:01:36\.791668\+00:00 | Jewson asks for a location to show local prices; no logged\-out price verified without a location\. | Jewson | [https://www\.jewson\.co\.uk/p/ultipro\-hardwood\-plywood\-fsc\-2440\-x\-1220\-x\-12mm\-PHBF8412](<https://www.jewson.co.uk/p/ultipro-hardwood-plywood-fsc-2440-x-1220-x-12mm-PHBF8412>) | coverage | Hardwood\-faced plywood |
| 2026\-12\-07T06:09:52\.189930\+00:00 | Alternate URL for a merchant SKU already counted in prices\. | Wickes | [https://www\.wickes\.co\.uk/Wickes\-C24\-Treated\-Kiln\-Dried\-Regularised\-Timber\-\-\-45\-x\-145\-x\-4800mm/p/178225](<https://www.wickes.co.uk/Wickes-C24-Treated-Kiln-Dried-Regularised-Timber---45-x-145-x-4800mm/p/178225>) | coverage | Treated sawn carcassing |
| 2026\-12\-07T06:01:43\.727411\+00:00 | Jewson asks for a location to show local prices; no logged\-out price verified without a location\. | Jewson | [https://www\.jewson\.co\.uk/p/essgee\-sg\-marine\-plywood\-fsc\-2440\-x\-1220\-x\-12mm\-PLYMBF12](<https://www.jewson.co.uk/p/essgee-sg-marine-plywood-fsc-2440-x-1220-x-12mm-PLYMBF12>) | coverage | Hardwood\-faced plywood |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| collected\_at | text |
| coverage\_note | text |
| merchant | text |
| product\_url | text |
| record\_type | text |
| requested\_family | text |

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
