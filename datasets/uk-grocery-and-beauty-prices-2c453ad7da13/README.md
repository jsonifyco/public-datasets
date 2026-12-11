# UK grocery and beauty prices

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

UK online listings for personal\-care products, with prices and advertised offers where shown\.

[Get the full dataset for free](https://www.jsonify.com/datasets/uk-grocery-and-beauty-prices-2c453ad7da13?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 1
- Last published: 2026-12-07T06:23:43.673022Z

## The brief

> I need this data: UK online listings for personal\-care products, with prices and advertised offers where shown\.

Summary from the public dataset description.

## UK grocery and beauty prices / prices

370 total rows · 50 sampled · Output revision 2
Published: 2026-12-07T06:23:43.673022Z · Producing pipeline version: 1

[CSV sample](outputs/a55e7694ab43/prices-fe81f9390ffe/sample.csv) · [JSON sample](outputs/a55e7694ab43/prices-fe81f9390ffe/sample.json) · [Schema](outputs/a55e7694ab43/prices-fe81f9390ffe/schema.json)

| brand | category\_path | collected\_at | coverage\_note | current\_price\_gbp | exact\_pack\_key | image\_url | in\_stock |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Benecos | Skin &gt; Body Care &gt; Body Oils | 2026\-12\-07T06:15:22\.132941\+00:00 | Represented retailers: Boots, Sainsbury's, Superdrug, Tesco | 8\.97 | benecos\|organicmiracletreebodyoil\|100ml | [https://media\.superdrug\.com//medias/prd\-front\-mp\-00549046\-195x195?context=bWFzdGVyfHByZC1pbWFnZXN8ODMzMnxpbWFnZS9qcGVnfGFEVmpMMmcwTkM4eE5Ea3dOelkwTWpVME5ERTFPQzl3Y21RdFpuSnZiblF0YlhBdE1EQTFORGt3TkRaZk1UazFlREU1TlF8OGRlYzkzZjY5MTU0NzUxZTlmM2FkM2E0NjZhMTlkMmZlYjU4NTgzYTZmMzg1YWUzZWZmYThmNzQ5OTQ5NzhkMQ](<https://media.superdrug.com//medias/prd-front-mp-00549046-195x195?context=bWFzdGVyfHByZC1pbWFnZXN8ODMzMnxpbWFnZS9qcGVnfGFEVmpMMmcwTkM4eE5Ea3dOelkwTWpVME5ERTFPQzl3Y21RdFpuSnZiblF0YlhBdE1EQTFORGt3TkRaZk1UazFlREU1TlF8OGRlYzkzZjY5MTU0NzUxZTlmM2FkM2E0NjZhMTlkMmZlYjU4NTgzYTZmMzg1YWUzZWZmYThmNzQ5OTQ5NzhkMQ>) | True |
| Cetaphil | Skin &gt; Body Care &gt; Body Lotions | 2026\-12\-07T06:07:13\.474447\+00:00 | Represented retailers: Boots, Sainsbury's, Superdrug, Tesco | 16\.99 | cetaphil\|moisturisingbodycream\|450g | [https://media\.superdrug\.com//medias/sys\_master/prd\-images/hd6/h7b/14321556291614/prd\-front\-754856\_195x195/prd\-front\-754856\-195x195\.jpg](<https://media.superdrug.com//medias/sys_master/prd-images/hd6/h7b/14321556291614/prd-front-754856_195x195/prd-front-754856-195x195.jpg>) | True |
| L'Oreal Paris Men Expert | Skin &gt; Moisturisers &gt; Mens Face Moisturisers | 2026\-12\-07T06:03:27\.067952\+00:00 | Represented retailers: Boots, Sainsbury's, Superdrug, Tesco | 6\.49 | lorealparismenexpert\|loralmenexperthydraenergeticmoisturiserwithvitaminc\|50ml | [https://media\.superdrug\.com//medias/sys\_master/prd\-images/hae/h17/15263560040478/prd\-front\-141968\_195x195/prd\-front\-141968\-195x195\.jpg](<https://media.superdrug.com//medias/sys_master/prd-images/hae/h17/15263560040478/prd-front-141968_195x195/prd-front-141968-195x195.jpg>) | True |
| Original Penguin | Toiletries &gt; Hair &gt; Shampoo | 2026\-12\-07T06:02:34\.179133\+00:00 | Represented retailers: Boots, Sainsbury's, Superdrug, Tesco | 40 | None | None | None |
| L’Oréal Paris | Toiletries &gt; Hair &gt; Shampoo | 2026\-12\-07T06:02:34\.176567\+00:00 | Represented retailers: Boots, Sainsbury's, Superdrug, Tesco | 8 | loralparis\|elvivehydrapure72hpurifyingshampooforoilyscalpdehydratedlengths\|400ml | None | None |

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
