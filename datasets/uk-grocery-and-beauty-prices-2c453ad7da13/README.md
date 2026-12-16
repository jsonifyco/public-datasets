# UK grocery and beauty prices

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

UK online listings for personal\-care products, with prices and advertised offers where shown\.

[Get the full dataset for free](https://www.jsonify.com/datasets/uk-grocery-and-beauty-prices-2c453ad7da13?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 1
- Last published: 2026-12-14T06:16:18.828894Z

## The brief

> I need this data: UK online listings for personal\-care products, with prices and advertised offers where shown\.

Summary from the public dataset description.

## UK grocery and beauty prices / prices

291 total rows · 50 sampled · Output revision 3
Published: 2026-12-14T06:16:18.828894Z · Producing pipeline version: 1

[CSV sample](outputs/a55e7694ab43/prices-fe81f9390ffe/sample.csv) · [JSON sample](outputs/a55e7694ab43/prices-fe81f9390ffe/sample.json) · [Schema](outputs/a55e7694ab43/prices-fe81f9390ffe/schema.json)

| product\_name | brand | current\_price\_gbp | image\_url | promo\_price\_gbp | loyalty\_price\_gbp | product\_url | retailer |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Lynx Fragrance Edition Gift Set | Lynx | 24 | [https://assets\.sainsburys\-groceries\.co\.uk/gol/8265903/image\.jpg](<https://assets.sainsburys-groceries.co.uk/gol/8265903/image.jpg>) | None | 12 | [https://www\.sainsburys\.co\.uk/gol\-ui/product/lynx\-fragrance\-edition\-gift\-set](<https://www.sainsburys.co.uk/gol-ui/product/lynx-fragrance-edition-gift-set>) | Sainsbury's |
| L'Oréal Paris Triple Active Dry Sensitive Moisturiser 50ml | L'Oreal Paris | 7\.49 | [https://media\.superdrug\.com//medias/sys\_master/prd\-images/h1d/ha6/14710891347998/prd\-front\-584061\_195x195/prd\-front\-584061\-195x195\.jpg](<https://media.superdrug.com//medias/sys_master/prd-images/h1d/ha6/14710891347998/prd-front-584061_195x195/prd-front-584061-195x195.jpg>) | None | None | [https://www\.superdrug\.com/skin/face\-skin\-care/anti\-ageing\-face\-cream/loreal\-paris\-triple\-active\-dry\-sensitive\-moisturiser\-50ml/p/584061](<https://www.superdrug.com/skin/face-skin-care/anti-ageing-face-cream/loreal-paris-triple-active-dry-sensitive-moisturiser-50ml/p/584061>) | Superdrug |
| Amphora Aromatics Jojoba Oil 25ml | Amphora Aromatics | 5\.2 | [https://media\.superdrug\.com//medias/prd\-front\-mp\-00003970\-195x195?context=bWFzdGVyfHByZC1pbWFnZXN8ODAyOXxpbWFnZS9qcGVnfGFHRmtMMmhsWWk4NU5EYzRNRE00TnpFMk5EUTJMM0J5WkMxbWNtOXVkQzF0Y0Mwd01EQXdNemszTUY4eE9UVjRNVGsxfDg5OWEwOWE0YzQ3ODlkMmU5ZWQwODExNWQzZmVmYzM1ZGMyYzdiNWEzMzZmMjk3NTI4OWIwNmZjYmI2OGZlNDI](<https://media.superdrug.com//medias/prd-front-mp-00003970-195x195?context=bWFzdGVyfHByZC1pbWFnZXN8ODAyOXxpbWFnZS9qcGVnfGFHRmtMMmhsWWk4NU5EYzRNRE00TnpFMk5EUTJMM0J5WkMxbWNtOXVkQzF0Y0Mwd01EQXdNemszTUY4eE9UVjRNVGsxfDg5OWEwOWE0YzQ3ODlkMmU5ZWQwODExNWQzZmVmYzM1ZGMyYzdiNWEzMzZmMjk3NTI4OWIwNmZjYmI2OGZlNDI>) | None | None | [https://www\.superdrug\.com/skin/body\-care/body\-oils/amphora\-aromatics\-jojoba\-oil\-25ml/p/mp\-00003970](<https://www.superdrug.com/skin/body-care/body-oils/amphora-aromatics-jojoba-oil-25ml/p/mp-00003970>) | Superdrug |
| L'Oreal Paris Revitalift Anti Wrinkle Night Cream £50ml | L'Oreal Paris | 16 | [https://assets\.sainsburys\-groceries\.co\.uk/gol/2891378/image\.jpg](<https://assets.sainsburys-groceries.co.uk/gol/2891378/image.jpg>) | None | 7\.5 | [https://www\.sainsburys\.co\.uk/gol\-ui/product/l\-oreal\-paris\-revitalift\-anti\-wrinkle\-night\-cream\-50ml](<https://www.sainsburys.co.uk/gol-ui/product/l-oreal-paris-revitalift-anti-wrinkle-night-cream-50ml>) | Sainsbury's |
| CeraVe Cream to Foam Cleanser with Hyaluronic Acid for Dry Skin 473ml | CeraVe | 23\.49 | [https://media\.superdrug\.com//medias/sys\_master/prd\-images/h8c/h9d/13424543236126/prd\-front\-840477\_195x195/prd\-front\-840477\-195x195\.jpg](<https://media.superdrug.com//medias/sys_master/prd-images/h8c/h9d/13424543236126/prd-front-840477_195x195/prd-front-840477-195x195.jpg>) | None | None | [https://www\.superdrug\.com/skin/face\-wash/cerave\-cream\-to\-foam\-cleanser\-with\-hyaluronic\-acid\-for\-dry\-skin\-473ml/p/840477](<https://www.superdrug.com/skin/face-wash/cerave-cream-to-foam-cleanser-with-hyaluronic-acid-for-dry-skin-473ml/p/840477>) | Superdrug |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| product\_name | text |
| brand | text |
| current\_price\_gbp | double precision |
| image\_url | text |
| promo\_price\_gbp | double precision |
| loyalty\_price\_gbp | double precision |
| product\_url | text |
| retailer | text |
| pack\_size | text |
| unit\_price | text |
| promo\_text | text |
| in\_stock | boolean |
| rating | double precision |
| review\_count | integer |
| category\_path | text |
| collected\_at | text |
| coverage\_note | text |
| exact\_pack\_key | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["pages"]
  n1["read#95;prices"]
  n2["boots#95;details"]
  n3["snapshot"]
  n4["prices"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
  n3 --> n4
```

- **pages**: Select official personal care aisles and pharmacy product pages\.
- **read\_prices**: Read listed products with their public prices and offers\.
- **boots\_details**: Check Boots product pages for missing images and customer ratings\.
- **snapshot**: Check retailer coverage and remove repeat listings\.
- **prices**: sink

## Version history

- 2026-12-01T09:48:10.071708Z: v1: Preserve both source observations for conflicting pack sizes and flag comparisons that cannot be trusted\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/uk-grocery-and-beauty-prices-2c453ad7da13?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
