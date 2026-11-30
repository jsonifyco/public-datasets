# UK Timber Prices: Merchant Benchmarks

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

UK timber prices from visible merchant offers, with qualifying GBP prices and unverified listings reported separately\.

[Get the full dataset for free](https://www.jsonify.com/datasets/uk-timber-prices-merchant-benchmarks-f33ab566d0b4?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 1
- Last published: 2026-11-30T16:11:55.350250Z

## The brief

> I need this data: UK timber prices from visible merchant offers, with qualifying GBP prices and unverified listings reported separately\.

Summary from the public dataset description.

## UK merchant timber prices / prices

78 total rows · 10 sampled · Output revision 1
Published: 2026-11-30T16:11:55.350250Z · Producing pipeline version: 1

[CSV sample](outputs/5bbf4d40e3ea/prices-fe81f9390ffe/sample.csv) · [JSON sample](outputs/5bbf4d40e3ea/prices-fe81f9390ffe/sample.json) · [Schema](outputs/5bbf4d40e3ea/prices-fe81f9390ffe/schema.json)

| access\_note | collected\_at | dimension\_basis | grade\_treatment | in\_stock | length\_mm | merchant | price\_evidence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| None | 2026\-11\-30T16:08:45\.608892\+00:00 | stated | Suitable for structural use; BS EN 636: 2012\+A1:2015; CE marked | False | 2440 | B&amp;Q | Sold &amp; shipped by B&amp;Q £50 |
| None | 2026\-11\-30T16:08:40\.277370\+00:00 | stated | BB/CC; unfinished | None | 2440 | B&amp;Q | £27\.65 |
| None | 2026\-11\-30T16:11:38\.003609\+00:00 | actual | S/F Exc VI; untreated; kiln\-dried | None | 2400 | Wickes | Quantity: 1 £18\.80 |
| The £34\.50 price is visible without logging in\. Login is prompted for saving the project list permanently\. | 2026\-11\-30T16:11:39\.106967\+00:00 | stated | CE2\+ structural plywood, C\+/C grade, conforms to EN636\-2S; phenolic glue to EN 314\-2 Class 3\. Edges and faces must be sealed for exterior use\. | None | 2440 | Wickes | Quantity: 1 £34\.50 |
| Retail and trade prices are publicly displayed; the trade offer is marked “Access Trade Price”\. | 2026\-11\-30T16:10:46\.749719\+00:00 | actual | TP Best \(Unsorted Scandinavian\); planed all round | None | 1000 | Travis Perkins | Retail price £19\.52 per metre £16\.27 ex\. vat |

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

72 total rows · 10 sampled · Output revision 1
Published: 2026-11-30T16:11:55.350250Z · Producing pipeline version: 1

[CSV sample](outputs/5bbf4d40e3ea/coverage-c3a3091b9d32/sample.csv) · [JSON sample](outputs/5bbf4d40e3ea/coverage-c3a3091b9d32/sample.json) · [Schema](outputs/5bbf4d40e3ea/coverage-c3a3091b9d32/schema.json)

| collected\_at | coverage\_note | merchant | product\_url | record\_type | requested\_family |
| --- | --- | --- | --- | --- | --- |
| 2026\-11\-30T16:09:14\.005014\+00:00 | Jewson asks for a location to show local prices; no logged\-out price verified without a location\. | Jewson | [https://www\.jewson\.co\.uk/p/caberwood\-moisture\-resistant\-mdf\-panel\-2440\-x\-1220\-x\-12mm\-natural\-FDFLM18A](<https://www.jewson.co.uk/p/caberwood-moisture-resistant-mdf-panel-2440-x-1220-x-12mm-natural-FDFLM18A>) | coverage | MDF |
| 2026\-11\-30T16:10:19\.158176\+00:00 | Product page could not be verified; no public price established\. | Travis Perkins | [https://www\.travisperkins\.co\.uk/treated\-timber/22mm\-x\-150mm\-x\-2\-4m\-green\-treated\-unseasoned\-board/p/944531](<https://www.travisperkins.co.uk/treated-timber/22mm-x-150mm-x-2-4m-green-treated-unseasoned-board/p/944531>) | coverage | Decking boards |
| 2026\-11\-30T16:09:23\.836129\+00:00 | Jewson asks for a location to show local prices; no logged\-out price verified without a location\. | Jewson | [https://www\.jewson\.co\.uk/p/latvian\-birch\-plywood\-pefc\-2440\-x\-1220\-x\-18mm\-PBLP8418](<https://www.jewson.co.uk/p/latvian-birch-plywood-pefc-2440-x-1220-x-18mm-PBLP8418>) | coverage | Structural plywood |
| 2026\-11\-30T16:08:58\.628136\+00:00 | Jewson asks for a location to show local prices; no logged\-out price verified without a location\. | Jewson | [https://www\.jewson\.co\.uk/p/fsc\-incised\-post\-green\-treated\-2400\-x\-100\-x\-100mm\-TEP15G48](<https://www.jewson.co.uk/p/fsc-incised-post-green-treated-2400-x-100-x-100mm-TEP15G48>) | coverage | Fence posts |
| 2026\-11\-30T16:10:06\.186891\+00:00 | Starting price or sale unit not tied to a single verified variant\. | Selco | [https://www\.selcobw\.com/sawn\-treated\-easi\-edge\-150\-x\-47mm\-6\-x\-2\-kiln\-dried\-c24\-020062102p](<https://www.selcobw.com/sawn-treated-easi-edge-150-x-47mm-6-x-2-kiln-dried-c24-020062102p>) | coverage | Treated carcassing 47x150 |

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

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/uk-timber-prices-merchant-benchmarks-f33ab566d0b4?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
