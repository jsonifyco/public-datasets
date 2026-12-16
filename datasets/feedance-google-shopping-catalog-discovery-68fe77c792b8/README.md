# Google Shopping Catalog Discovery

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Google Shopping catalog discovery mappings for products, with catalog, match, and fetch\-status details\.

[Get the full dataset for free](https://www.jsonify.com/datasets/feedance-google-shopping-catalog-discovery-68fe77c792b8?action=get) — CSV or JSON · Email required

- Refresh: daily
- Active pipeline version: 1
- Last published: 2026-12-15T05:02:27.908548Z

## The brief

> I need this data: Google Shopping catalog discovery mappings for products, with catalog, match, and fetch\-status details\.

Summary from the public dataset description.

## Feedance • Google Shopping catalog discovery / mappings

150 total rows · 50 sampled · Output revision 34
Published: 2026-12-15T05:02:27.908548Z · Producing pipeline version: 1

[CSV sample](outputs/989f33938d9f/mappings-4f166fdeeb59/sample.csv) · [JSON sample](outputs/989f33938d9f/mappings-4f166fdeeb59/sample.json) · [Schema](outputs/989f33938d9f/mappings-4f166fdeeb59/schema.json)

| canonical\_title | matched\_title | brand | title | currency | own\_price | candidate | identity\_source\_url |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Philips 2000 Series NA231/00 Air Fryer, 6\.2L | None | Philips | Philips 2000 Series NA231/00 Air Fryer, 6\.2L | GBP | None | Philips air fryer NA231/00 | [https://www\.desertcart\.ae/products/621345074\-philips\-air\-fryer\-na231\-00\-with\-touch\-panel\-6\-2\#1](<https://www.desertcart.ae/products/621345074-philips-air-fryer-na231-00-with-touch-panel-6-2#1>) |
| Philips Daily Collection HD9350/90 Electric Kettle, 1\.7L | Philips HD9350/90 Kettle | Philips | Philips Daily Collection HD9350/90 Electric Kettle, 1\.7L | GBP | None | Philips HD9350/90 kettle | [https://icecat\.nl/rest/product\-pdf?productId=37642076&amp;lang=en\#1\#1\#1](<https://icecat.nl/rest/product-pdf?productId=37642076&amp;lang=en#1#1#1>) |
| La Roche\-Posay Anthelios UVMune 400 Invisible Fluid SPF50\+, 50ml | La Roche\-Posay Anthelios UVMune 400 Invisible Fluid Non\-Perfumed Suncream SPF50\+ 50ml | La | La Roche\-Posay Anthelios UVMune 400 Invisible Fluid SPF50\+, 50ml | EUR | None | La Roche Posay Anthelios UVMune 400 SPF50 invisible fluid 50ml | [https://eu\.lookfantastic\.com/p/la\-roche\-posay\-anthelios\-uvmune\-400\-invisible\-fluid\-non\-perfumed\-suncream\-spf50\-50ml/13494906/?out\-of\-stock\-alternative](<https://eu.lookfantastic.com/p/la-roche-posay-anthelios-uvmune-400-invisible-fluid-non-perfumed-suncream-spf50-50ml/13494906/?out-of-stock-alternative>) |
| The Ordinary Niacinamide 10% \+ Zinc 1% Serum, 30ml | The Ordinary Niacinamide 10% \+ Zinc 1% Blemish Formula 30ml | The | The Ordinary Niacinamide 10% \+ Zinc 1% Serum, 30ml | GBP | None | The Ordinary Niacinamide 10% Zinc 1% 30ml | [https://bazaarica\.com/en/product/the\-ordinary\-10\-niacinamide\-1\-zinc\-serum\-30ml\#1](<https://bazaarica.com/en/product/the-ordinary-10-niacinamide-1-zinc-serum-30ml#1>) |
| Sony WF\-1000XM5 True Wireless Earbuds, Black | None | Sony | Sony WF\-1000XM5 True Wireless Earbuds, Black | TRY | None | Sony WF\-1000XM5 black | [https://business\.brack\.ch/en/product/1585929](<https://business.brack.ch/en/product/1585929>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| canonical\_title | text |
| matched\_title | text |
| brand | text |
| title | text |
| currency | text |
| own\_price | text |
| candidate | text |
| identity\_source\_url | text |
| popularity\_source\_url | text |
| gtin | text |
| mpn | text |
| country | text |
| category | text |
| status | text |
| fetch\_status | text |
| match\_confidence | double precision |
| match\_method | text |
| match\_reason | text |
| identity\_evidence | text |
| popularity\_evidence | text |
| discovered\_at | text |
| last\_verified\_at | text |
| failure\_reason | text |
| candidate\_cards | jsonb |
| matching\_tokens | jsonb |
| requests | jsonb |
| gid | text |
| pid | text |
| sku\_id | text |
| product\_id | text |
| catalog\_id | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["products"]
  n1["observations"]
  n2["inputs"]
  n3["discover"]
  n4["qualify"]
  n5["mappings"]
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n0 --> n2
  n1 --> n2
  n0 --> n2
  n1 --> n3
```

- **products**: All 150 original product\-country identities, retaining original roster evidence\.
- **observations**: Retained discovery observations for rechecking matching without recollecting source pages\.
- **inputs**: Validate all product\-country identities and reuse fresh mappings until their monthly refresh\.
- **discover**: Try identifier and fallback searches, reject incompatible variants and save one high\-confidence catalog mapping with review evidence\.
- **qualify**: Recheck retained matching evidence against explicit colour, size, edition and packaging requirements before saving a catalog match\.
- **mappings**: Persistent product\-country catalog mappings, candidate evidence and acquisition failures\.

## Version history

- 2026-11-11T21:06:30.148320Z: v1: Save country\-specific catalog discovery separately from tracking, with retained candidates and strict variant qualification\.

## Recorded repairs

- 2026-12-01T06:18:49.071730Z: no change
- 2026-12-01T06:18:58.749000Z: temporary blocker
- 2026-12-02T06:20:38.152847Z: no change
- 2026-12-02T06:21:37.486443Z: repaired
- 2026-12-02T06:25:11.257763Z: repaired

[Get the full dataset for free](https://www.jsonify.com/datasets/feedance-google-shopping-catalog-discovery-68fe77c792b8?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
