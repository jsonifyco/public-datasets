# UK merchant timber prices

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

UK timber prices from visible merchant offers, with qualifying GBP prices and unverified listings reported separately\.

[Get the full dataset for free](https://www.jsonify.com/datasets/uk-timber-prices-merchant-benchmarks-f33ab566d0b4?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 3
- Last published: 2026-12-01T09:22:16.829705Z

## The brief

> I need this data: UK timber prices from visible merchant offers, with qualifying GBP prices and unverified listings reported separately\.

Summary from the public dataset description.

## UK merchant timber prices / prices

80 total rows · 10 sampled · Output revision 2
Published: 2026-12-01T09:22:16.829705Z · Producing pipeline version: 3

[CSV sample](outputs/5bbf4d40e3ea/prices-fe81f9390ffe/sample.csv) · [JSON sample](outputs/5bbf4d40e3ea/prices-fe81f9390ffe/sample.json) · [Schema](outputs/5bbf4d40e3ea/prices-fe81f9390ffe/schema.json)

| access\_note | collected\_at | dimension\_basis | grade\_treatment | in\_stock | length\_mm | merchant | price\_evidence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| The £7 product price is visible without logging in\. | 2026\-12\-01T09:12:08\.081097\+00:00 | actual | C16 \(EN14081\), pressure treated and kiln dried | None | 2400 | Wickes | Product code: 166403 £7 |
| None | 2026\-12\-01T09:10:38\.536005\+00:00 | stated | Green pressure treated \(UC4\), incised, rough sawn | None | 2400 | Travis Perkins | Retail price £17\.35 each £14\.46 ex\. vat |
| Price is publicly displayed\. The login prompt is for saving the project list permanently\. | 2026\-12\-01T09:11:43\.342319\+00:00 | actual | C16, untreated | None | 2400 | Wickes | Quantity: 1 £6 |
| None | 2026\-12\-01T09:10:38\.382500\+00:00 | stated | Brown, rough sawn, incised and pressure treated to UC4 for ground contact | None | 2400 | Travis Perkins | Retail price £17\.35 each £14\.46 ex\. vat |
| None | 2026\-12\-01T09:11:42\.216036\+00:00 | actual | C24; high\-pressure treated with Tanalith 'E' \(or similar\), Treatment Class 2 | None | 6000 | Travis Perkins | Retail price £48\.86 each £40\.72 ex\. vat |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| access\_note | text |
| collected\_at | text |
| dimension\_basis | text |
| grade\_treatment | text |
| in\_stock | boolean |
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

70 total rows · 10 sampled · Output revision 2
Published: 2026-12-01T09:22:16.829705Z · Producing pipeline version: 3

[CSV sample](outputs/5bbf4d40e3ea/coverage-c3a3091b9d32/sample.csv) · [JSON sample](outputs/5bbf4d40e3ea/coverage-c3a3091b9d32/sample.json) · [Schema](outputs/5bbf4d40e3ea/coverage-c3a3091b9d32/schema.json)

| collected\_at | coverage\_note | merchant | product\_url | record\_type | requested\_family |
| --- | --- | --- | --- | --- | --- |
| 2026\-12\-01T08:59:28\.567175\+00:00 | Jewson asks for a location to show local prices; no logged\-out price verified without a location\. | Jewson | [https://www\.jewson\.co\.uk/p/sterlingosb\-zero\-osb3\-2440\-x\-1220\-x\-18mm\-FSBBBA18](<https://www.jewson.co.uk/p/sterlingosb-zero-osb3-2440-x-1220-x-18mm-FSBBBA18>) | coverage | OSB3 |
| 2026\-12\-01T08:58:57\.047271\+00:00 | B&amp;Q direct seller not confirmed; marketplace prices excluded\. | B&amp;Q | [https://www\.diy\.com/departments/pack\-of\-15\-total\-15\-units\-premium\-green\-treated\-slotted\-corner\-timber\-fence\-post\-100mm\-w\-x\-100mm\-h\-x\-2400mm\-l\-/0701017758532\_BQ\.prd](<https://www.diy.com/departments/pack-of-15-total-15-units-premium-green-treated-slotted-corner-timber-fence-post-100mm-w-x-100mm-h-x-2400mm-l-/0701017758532_BQ.prd>) | coverage | Fence posts |
| 2026\-12\-01T08:59:25\.014886\+00:00 | Jewson asks for a location to show local prices; no logged\-out price verified without a location\. | Jewson | [https://www\.jewson\.co\.uk/p/caberwood\-mdf\-pro\-moisture\-resistant\-2440\-x\-1220\-x\-18mm\-FMDF18MR](<https://www.jewson.co.uk/p/caberwood-mdf-pro-moisture-resistant-2440-x-1220-x-18mm-FMDF18MR>) | coverage | MDF |
| 2026\-12\-01T08:59:24\.898335\+00:00 | Jewson asks for a location to show local prices; no logged\-out price verified without a location\. | Jewson | [https://www\.jewson\.co\.uk/p/essgee\-sg\-marine\-plywood\-fsc\-2440\-x\-1220\-x\-12mm\-PLYMBF12](<https://www.jewson.co.uk/p/essgee-sg-marine-plywood-fsc-2440-x-1220-x-12mm-PLYMBF12>) | coverage | Hardwood\-faced plywood |
| 2026\-12\-01T09:11:49\.383679\+00:00 | No qualifying public product price verified\. | Wickes | [https://www\.wickes\.co\.uk/Wickes\-Incised\-Exterior\-Grade\-Timber\-Joist\-\-\-47\-x\-150mm\-x\-2\-4m/p/256400](<https://www.wickes.co.uk/Wickes-Incised-Exterior-Grade-Timber-Joist---47-x-150mm-x-2-4m/p/256400>) | coverage | Decking boards |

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
