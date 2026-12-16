# US Print\-on\-Demand Market Sample

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

US print\-on\-demand market sample with 215 product records from Amazon and Etsy, including prices, review signals, and search positions\.

[Get the full dataset for free](https://www.jsonify.com/datasets/us-print-on-demand-market-sample-da51dc949369?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-11-16T10:34:18.373859Z

## The brief

> I need this data: US print\-on\-demand market sample with 215 product records from Amazon and Etsy, including prices, review signals, and search positions\.

Summary from the public dataset description.

## US print\-on\-demand market sample / Products

215 total rows · 50 sampled · Output revision 1
Published: 2026-11-16T10:34:18.373859Z · Producing pipeline version: 1

[CSV sample](outputs/9546f30b7ec7/products-4edc8bfafc6b/sample.csv) · [JSON sample](outputs/9546f30b7ec7/products-4edc8bfafc6b/sample.json) · [Schema](outputs/9546f30b7ec7/products-4edc8bfafc6b/schema.json)

| title | shop\_brand | price\_usd | url | marketplace | product\_type | niche\_keyword | rating |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Custom Teacher Name Floral Sweatshirt and Hoodie, Faux Patchwork Back To School Gift, Teacher Team Matching | CustomRapidTee | 21\.6 | [https://www\.etsy\.com/listing/4532650340/custom\-teacher\-name\-floral\-sweatshirt](<https://www.etsy.com/listing/4532650340/custom-teacher-name-floral-sweatshirt>) | Etsy | hoodie | teacher gift | 4\.8 |
| Off to Do Nurse Things Funny Nurse Duck Tee T\-Shirt for ER Nurses and Healthcare Workers | Emergency Department ER Nurse Funny Shirt | 14\.99 | [https://www\.amazon\.com/dp/B0H9F6SCBM](<https://www.amazon.com/dp/B0H9F6SCBM>) | Amazon Merch on Demand | t\-shirt | nurse | None |
| Vader Trooper Lack Cheer Christmas Graphic T\-Shirt T\-Shirt | STAR WARS | 16\.99 | [https://www\.amazon\.com/dp/B07JHDHH5G](<https://www.amazon.com/dp/B07JHDHH5G>) | Amazon Merch on Demand | t\-shirt | christmas | 4\.8 |
| Christmas Gift for Dad, I Wonder if My Grass is Thinking About Me Too, Gifts for Him, Funny Coffee Mug, Step Bonus Dad, Husband Birthday | PrintsThatWePromised | 17\.5 | [https://www\.etsy\.com/listing/1729739841/dad\-christmas\-gift\-i\-wonder\-if\-my\-grass](<https://www.etsy.com/listing/1729739841/dad-christmas-gift-i-wonder-if-my-grass>) | Etsy | mug | gardening | 4\.9 |
| Grinch and Max \| Whoville Grinchmas Christmas T\-Shirt | Dr\. Seuss | 16\.99 | [https://www\.amazon\.com/dp/B07KW25YKL](<https://www.amazon.com/dp/B07KW25YKL>) | Amazon Merch on Demand | t\-shirt | christmas | 4\.6 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| shop\_brand | text |
| price\_usd | double precision |
| url | text |
| marketplace | text |
| product\_type | text |
| niche\_keyword | text |
| rating | double precision |
| review\_count\_display | text |
| review\_count | integer |
| review\_count\_approximate | boolean |
| review\_scope | text |
| bestseller\_badge\_flags | text |
| search\_rank\_position | integer |
| rank\_notes | text |
| search\_url | text |
| pod\_verification | text |
| price\_notes | text |
| collected\_at | text |
| source\_id | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["saved"]
  n1["prepare"]
  n2["Products"]
  n1 --> n2
  n0 --> n1
  n0 --> n1
```

- **saved**: Read the existing saved snapshot without contacting sources\.
- **prepare**: Preserve the saved fields, correct documented QA issues where applicable, and sort for public reading\.
- **Products**: Saved sample records with original observation dates\.

## Version history

- 2026-11-16T10:34:06.060561Z: v1: Publish the existing saved sample with a neutral title and overview\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/us-print-on-demand-market-sample-da51dc949369?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
