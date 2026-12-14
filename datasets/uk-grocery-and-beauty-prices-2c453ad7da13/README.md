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

| brand | category\_path | collected\_at | coverage\_note | current\_price\_gbp | exact\_pack\_key | image\_url | in\_stock |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Lynx | Mens deodorants and body sprays | 2026\-12\-14T06:13:14\.113807\+00:00 | Represented retailers: Sainsbury's, Superdrug, Tesco | 24 | None | [https://assets\.sainsburys\-groceries\.co\.uk/gol/8265903/image\.jpg](<https://assets.sainsburys-groceries.co.uk/gol/8265903/image.jpg>) | True |
| L'Oreal Paris | Skin &gt; Face Skin Care &gt; Anti\-Ageing Face Cream | 2026\-12\-14T06:08:30\.331829\+00:00 | Represented retailers: Sainsbury's, Superdrug, Tesco | 7\.49 | lorealparis\|loralparistripleactivedrysensitivemoisturiser\|50ml | [https://media\.superdrug\.com//medias/sys\_master/prd\-images/h1d/ha6/14710891347998/prd\-front\-584061\_195x195/prd\-front\-584061\-195x195\.jpg](<https://media.superdrug.com//medias/sys_master/prd-images/h1d/ha6/14710891347998/prd-front-584061_195x195/prd-front-584061-195x195.jpg>) | True |
| Amphora Aromatics | Skin &gt; Body Care &gt; Body Oils | 2026\-12\-14T06:08:57\.096565\+00:00 | Represented retailers: Sainsbury's, Superdrug, Tesco | 5\.2 | amphoraaromatics\|jojobaoil\|25ml | [https://media\.superdrug\.com//medias/prd\-front\-mp\-00003970\-195x195?context=bWFzdGVyfHByZC1pbWFnZXN8ODAyOXxpbWFnZS9qcGVnfGFHRmtMMmhsWWk4NU5EYzRNRE00TnpFMk5EUTJMM0J5WkMxbWNtOXVkQzF0Y0Mwd01EQXdNemszTUY4eE9UVjRNVGsxfDg5OWEwOWE0YzQ3ODlkMmU5ZWQwODExNWQzZmVmYzM1ZGMyYzdiNWEzMzZmMjk3NTI4OWIwNmZjYmI2OGZlNDI](<https://media.superdrug.com//medias/prd-front-mp-00003970-195x195?context=bWFzdGVyfHByZC1pbWFnZXN8ODAyOXxpbWFnZS9qcGVnfGFHRmtMMmhsWWk4NU5EYzRNRE00TnpFMk5EUTJMM0J5WkMxbWNtOXVkQzF0Y0Mwd01EQXdNemszTUY4eE9UVjRNVGsxfDg5OWEwOWE0YzQ3ODlkMmU5ZWQwODExNWQzZmVmYzM1ZGMyYzdiNWEzMzZmMjk3NTI4OWIwNmZjYmI2OGZlNDI>) | True |
| L'Oreal Paris | Day cream | 2026\-12\-14T06:12:56\.164603\+00:00 | Represented retailers: Sainsbury's, Superdrug, Tesco | 16 | lorealparis\|revitaliftantiwrinklenightcream\|50ml | [https://assets\.sainsburys\-groceries\.co\.uk/gol/2891378/image\.jpg](<https://assets.sainsburys-groceries.co.uk/gol/2891378/image.jpg>) | True |
| CeraVe | Skin &gt; Face Wash | 2026\-12\-14T06:03:21\.271677\+00:00 | Represented retailers: Sainsbury's, Superdrug, Tesco | 23\.49 | cerave\|creamtofoamcleanserwithhyaluronicacidfordryskin\|473ml | [https://media\.superdrug\.com//medias/sys\_master/prd\-images/h8c/h9d/13424543236126/prd\-front\-840477\_195x195/prd\-front\-840477\-195x195\.jpg](<https://media.superdrug.com//medias/sys_master/prd-images/h8c/h9d/13424543236126/prd-front-840477_195x195/prd-front-840477-195x195.jpg>) | True |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| brand | text |
| category\_path | text |
| collected\_at | text |
| coverage\_note | text |
| current\_price\_gbp | double precision |
| exact\_pack\_key | text |
| image\_url | text |
| in\_stock | boolean |
| loyalty\_price\_gbp | double precision |
| pack\_size | text |
| product\_name | text |
| product\_url | text |
| promo\_price\_gbp | double precision |
| promo\_text | text |
| rating | double precision |
| retailer | text |
| review\_count | integer |
| unit\_price | text |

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
