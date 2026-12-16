# Netherlands Fashion Competitor Prices

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Netherlands fashion competitor prices with product colours, EUR prices, markdowns, and size availability\.

[Get the full dataset for free](https://www.jsonify.com/datasets/netherlands-fashion-competitor-prices-cbaaa49bc3b1?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 3
- Last published: 2026-11-11T02:25:33.742247Z

## The brief

> I need this data: Netherlands fashion competitor prices with product colours, EUR prices, markdowns, and size availability\.

Summary from the public dataset description.

## Weekday competitor fashion sample · Netherlands · 9 Nov 2026 / Products

3,657 total rows · 50 sampled · Output revision 3
Published: 2026-11-11T02:25:33.742247Z · Producing pipeline version: 3

[CSV sample](outputs/81ff836ef0b1/products-4edc8bfafc6b/sample.csv) · [JSON sample](outputs/81ff836ef0b1/products-4edc8bfafc6b/sample.json) · [Schema](outputs/81ff836ef0b1/products-4edc8bfafc6b/schema.json)

| product\_name | brand | current\_price | currency | image\_url | original\_price | product\_url | category |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Baggy jumpsuit with belt | Mango | 39\.99 | EUR | [https://media\.mango\.com/is/image/punto/37053278\-02\-001](<https://media.mango.com/is/image/punto/37053278-02-001>) | 59\.99 | [https://shop\.mango\.com/nl/en/p/women/dresses\-and\-jumpsuits/jumpsuits/baggy\-jumpsuit\-with\-belt/37053278/02/00](<https://shop.mango.com/nl/en/p/women/dresses-and-jumpsuits/jumpsuits/baggy-jumpsuit-with-belt/37053278/02/00>) | Dresses &amp; jumpsuits |
| EXTENDED WHALE COAT | Our Legacy | 1100 | EUR | [https://ourlegacy\.centracdn\.net/client/dynamic/images/15356\_54374d273a\-m4261eds\_1\-rtail\-big\.jpg](<https://ourlegacy.centracdn.net/client/dynamic/images/15356_54374d273a-m4261eds_1-rtail-big.jpg>) | None | [https://www\.ourlegacy\.com/extended\-whale\-coat\-deep\-pangoa\-issue\-wool](<https://www.ourlegacy.com/extended-whale-coat-deep-pangoa-issue-wool>) | Outerwear &amp; tailoring |
| Crochet ankle strap ballerinas | Mango | 39\.99 | EUR | [https://media\.mango\.com/is/image/punto/37061373\-PL\-052](<https://media.mango.com/is/image/punto/37061373-PL-052>) | 55\.99 | [https://shop\.mango\.com/nl/en/p/women/shoes/ballet\-flats/crochet\-ankle\-strap\-ballerinas/37061373/PL/00](<https://shop.mango.com/nl/en/p/women/shoes/ballet-flats/crochet-ankle-strap-ballerinas/37061373/PL/00>) | Footwear |
| OVERSIZE HOUNDSTOOTH DOUBLE\-BREASTED BLAZER | Zara | 25\.99 | EUR | [https://static\.zara\.net/assets/public/58db/1b5c/05fc4b28b389/3b2e6e346eeb/02753622064\-f1/02753622064\-f1\.jpg?ts=1786974375497](<https://static.zara.net/assets/public/58db/1b5c/05fc4b28b389/3b2e6e346eeb/02753622064-f1/02753622064-f1.jpg?ts=1786974375497>) | 45\.95 | [https://www\.zara\.com/nl/en/oversized\-double\-breasted\-blazer\-p02753522\.html?v1=587000326](<https://www.zara.com/nl/en/oversized-double-breasted-blazer-p02753522.html?v1=587000326>) | Outerwear &amp; tailoring |
| 100% CASHMERE REGULAR FIT JUMPER | Zara | 99\.95 | EUR | [https://static\.zara\.net/assets/public/8e81/8b6c/7d9c42a1b4cb/e605aa56328a/02893300672\-f1/02893300672\-f1\.jpg?ts=1793810750988](<https://static.zara.net/assets/public/8e81/8b6c/7d9c42a1b4cb/e605aa56328a/02893300672-f1/02893300672-f1.jpg?ts=1793810750988>) | None | [https://www\.zara\.com/nl/en/100\-cashmere\-regular\-fit\-jumper\-p02893300\.html?v1=560830070](<https://www.zara.com/nl/en/100-cashmere-regular-fit-jumper-p02893300.html?v1=560830070>) | Knitwear |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| product\_name | text |
| brand | text |
| current\_price | double precision |
| currency | text |
| image\_url | text |
| original\_price | double precision |
| product\_url | text |
| category | text |
| gender | text |
| colour | text |
| discount\_pct | double precision |
| is\_new\_arrival | boolean |
| is\_on\_sale | boolean |
| storefront | text |
| captured\_at | text |
| source\_page | text |
| source\_category | text |
| availability | text |
| size\_availability | jsonb |
| sizes | jsonb |

## How the pipeline works

```mermaid
flowchart LR
  n0["catalogues"]
  n1["discover"]
  n2["product#95;work"]
  n3["product#95;details"]
  n4["validate#95;products"]
  n5["Products"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
```

- **catalogues**: Choose the official Netherlands men's and women's new\-arrival and sale sections for all four brands\.
- **discover**: Read each complete catalogue, following source pagination and checking whether public sales are open\.
- **product\_work**: Combine repeated catalogue memberships and group colourways by exact product identity before reading details\.
- **product\_details**: Read current EUR prices, exact colourways and size\-level stock for one source product; retain all its catalogue memberships\.
- **validate\_products**: Merge duplicate colourways, preserve gender and catalogue memberships, and validate prices, images and size arrays\.
- **Products**: One current Netherlands fashion product\-colour listing, with EUR prices, markdowns and size availability\.

## Version history

- 2026-11-10T11:58:26.413785Z: v1: Saved the Netherlands fashion collection as a pipeline that reads all four official stores and writes current prices, markdowns and size availability into the existing dataset\.
- 2026-11-10T17:58:28.126696Z: v2: New\-arrival flags now follow retailer new\-section membership, and repeated photographic looks are merged into one product colourway\.
- 2026-11-10T18:42:32.666112Z: v3: Zara product\-name changes no longer stop collection when the product and colourway remain the same\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/netherlands-fashion-competitor-prices-cbaaa49bc3b1?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
