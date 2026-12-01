# UK grocery and beauty prices

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

UK online listings for personal\-care products, with prices and advertised offers where shown\.

[Get the full dataset for free](https://www.jsonify.com/datasets/uk-grocery-and-beauty-prices-2c453ad7da13?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 1
- Last published: 2026-12-01T09:59:21.495344Z

## The brief

> I need this data: UK online listings for personal\-care products, with prices and advertised offers where shown\.

Summary from the public dataset description.

## UK grocery and beauty prices / prices

213 total rows · 50 sampled · Output revision 1
Published: 2026-12-01T09:59:21.495344Z · Producing pipeline version: 1

[CSV sample](outputs/a55e7694ab43/prices-fe81f9390ffe/sample.csv) · [JSON sample](outputs/a55e7694ab43/prices-fe81f9390ffe/sample.json) · [Schema](outputs/a55e7694ab43/prices-fe81f9390ffe/schema.json)

| brand | category\_path | collected\_at | coverage\_note | current\_price\_gbp | exact\_pack\_key | image\_url | in\_stock |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Boots | beauty &amp; skincare &gt; skincare &gt; facial skincare | 2026\-12\-01T09:51:39\.708313\+00:00 | Represented retailers: Boots, Sainsbury's, Superdrug, Tesco | 9\.6 | boots\|collagenyouthactivatingnightcream\|50ml | None | True |
| Nizoral | Toiletries &gt; Hair &gt; Shampoo | 2026\-12\-01T09:51:39\.599115\+00:00 | Represented retailers: Boots, Sainsbury's, Superdrug, Tesco | 12\.99 | nizoral\|antidandrufftreatment2wwshampoo\|100ml | None | True |
| Aveeno | Toiletries &gt; Hair &gt; Shampoo | 2026\-12\-01T09:51:39\.601877\+00:00 | Represented retailers: Boots, Sainsbury's, Superdrug, Tesco | 8\.5 | aveeno\|haircaredailymoistureoatmilkblendshampoo\|300ml | None | True |
| PURITO | Marketplace &gt; Health &amp; Beauty &gt; Skincare &gt; Eye Cream and Drops | 2026\-12\-01T09:54:46\.644213\+00:00 | Represented retailers: Boots, Sainsbury's, Superdrug, Tesco | 14\.5 | None | [https://digitalcontent\.api\.tesco\.com/v2/media/marketplace/6d62f9fa\-5e71\-41ba\-813c\-458b29379cbe/61471b42f6cd4aa9a3583cc6f281893f\_38694878\.jpeg?w=225](<https://digitalcontent.api.tesco.com/v2/media/marketplace/6d62f9fa-5e71-41ba-813c-458b29379cbe/61471b42f6cd4aa9a3583cc6f281893f_38694878.jpeg?w=225>) | True |
| No7 | beauty &amp; skincare &gt; skincare &gt; facial skincare | 2026\-12\-01T09:51:39\.699534\+00:00 | Represented retailers: Boots, Sainsbury's, Superdrug, Tesco | 39 | None | None | True |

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
