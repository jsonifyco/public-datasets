# Irish Wine and Spirits Prices by Retailer

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Irish wine and spirits catalogue prices with separate listed and promotional prices\.

[Get the full dataset for free](https://www.jsonify.com/datasets/irish-wine-and-spirits-prices-by-retailer-ece8b068e56b?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 5
- Last published: 2026-11-30T11:23:07.632391Z

## The brief

> I need this data: Irish wine and spirits catalogue prices with separate listed and promotional prices\.

Summary from the public dataset description.

## Clinks Irish drinks prices / prices

473 total rows · 50 sampled · Output revision 1
Published: 2026-11-30T11:23:07.632391Z · Producing pipeline version: 5

[CSV sample](outputs/2691647d92db/prices-fe81f9390ffe/sample.csv) · [JSON sample](outputs/2691647d92db/prices-fe81f9390ffe/sample.json) · [Schema](outputs/2691647d92db/prices-fe81f9390ffe/schema.json)

| product\_name | brand | price\_eur | promo\_price\_eur | abv | category | collected\_at | in\_stock |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Pepperbox Shiraz 75cl 13\.5% | Pepperbox | 15\.99 | 12\.99 | 13\.5 | wine red | 2026\-11\-30T11:21:19\.035185\+00:00 | True |
| Wildflower Sauvignon Blanc | Wildflower | 14\.99 | 9\.49 | 12\.5 | wine white | 2026\-11\-30T11:20:12\.786344\+00:00 | True |
| Mionetto Prosecco DOC Treviso 750ml | Mionetto | 12\.5 | 11 | 11 | wine sparkling | 2026\-11\-30T11:20:46\.818688\+00:00 | True |
| Jameson Irish Whiskey \(20 cl\) | Jameson | 13\.4 | 11\.5 | 40 | whiskey | 2026\-11\-30T11:21:20\.039965\+00:00 | True |
| Wildflower Shiraz | Wildflower | 14\.99 | 9\.49 | 13\.5 | wine red | 2026\-11\-30T11:20:12\.789579\+00:00 | True |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| product\_name | text |
| brand | text |
| price\_eur | double precision |
| promo\_price\_eur | double precision |
| abv | double precision |
| category | text |
| collected\_at | text |
| in\_stock | boolean |
| product\_url | text |
| promo\_text | text |
| retailer | text |
| volume\_ml | double precision |

## Irish Wine and Spirits Prices by Retailer / prices

2,362 total rows · 50 sampled · Output revision 7
Published: 2026-11-09T08:07:45.304456Z · Producing pipeline version: 5

[CSV sample](outputs/bb7e3522209b/prices-fe81f9390ffe/sample.csv) · [JSON sample](outputs/bb7e3522209b/prices-fe81f9390ffe/sample.json) · [Schema](outputs/bb7e3522209b/prices-fe81f9390ffe/schema.json)

| product\_name | brand | price\_eur | promo\_price\_eur | product\_url | retailer | category | in\_stock |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Absolut Grapefruit Vodka 70cl | Absolut | 31 | None | [https://www\.obrienswine\.ie/products/absolut\-grapefruit\-70cl\-btl](<https://www.obrienswine.ie/products/absolut-grapefruit-70cl-btl>) | O'Briens Wine | vodka | True |
| Coole Swan Superior Irish Cream Liqueur 700ml | Coole Swan | 26 | 20 | [https://www\.dunnesstoresgrocery\.com/sm/delivery/rsid/258/product/coole\-swan\-superior\-irish\-cream\-liqueur\-700ml\-id\-100173115](<https://www.dunnesstoresgrocery.com/sm/delivery/rsid/258/product/coole-swan-superior-irish-cream-liqueur-700ml-id-100173115>) | Dunnes Stores | liqueur | True |
| Baileys Chocolate Cream Liqueur 50cl | Baileys | 15\.99 | None | [https://www\.obrienswine\.ie/products/baileys\-chocolate\-50cl](<https://www.obrienswine.ie/products/baileys-chocolate-50cl>) | O'Briens Wine | liqueur | True |
| Errazuriz Reserva Estate Cabernet Sauvignon 75cl | Errazuriz | 12\.5 | 10 | [https://www\.dunnesstoresgrocery\.com/sm/delivery/rsid/258/product/errazuriz\-reserva\-estate\-cabernet\-sauvignon\-75cl\-id\-100344095](<https://www.dunnesstoresgrocery.com/sm/delivery/rsid/258/product/errazuriz-reserva-estate-cabernet-sauvignon-75cl-id-100344095>) | Dunnes Stores | wine red | True |
| Smirnoff Vodka Bottle \(50 cl\) | Smirnoff | 19\.25 | None | [https://shop\.supervalu\.ie/sm/delivery/rsid/1733/product/smirnoff\-vodka\-bottle\-50\-cl\-id\-1306905000](<https://shop.supervalu.ie/sm/delivery/rsid/1733/product/smirnoff-vodka-bottle-50-cl-id-1306905000>) | SuperValu | vodka | True |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| product\_name | text |
| brand | text |
| price\_eur | double precision |
| promo\_price\_eur | double precision |
| product\_url | text |
| retailer | text |
| category | text |
| in\_stock | boolean |
| promo\_text | text |
| volume\_ml | double precision |
| abv | double precision |
| collected\_at | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["plan"]
  n1["listings"]
  n2["deduplicate"]
  n3["details"]
  n4["validate"]
  n5["prices"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
```

- **plan**: Select the first wine and spirit listings from the four required retailers, plus a small optional Tesco check\.
- **listings**: Read each public category and retain its listing order, prices, promotions and product links\.
- **deduplicate**: Keep distinct retailer products and interleave retailers before reading product details\.
- **details**: Fill bottle size, alcohol content and brand from the selected products' own detail pages where needed\.
- **validate**: Check retailer coverage, product identity and euro price fields before saving the daily observation sample\.
- **prices**: Daily Irish retailer product\-price observations, preserving loyalty\-offer terms\.

## Version history

- 2026-11-06T20:24:05.714850Z: v1: Added the Clinks Irish wine and spirits price sample, including Tesco Ireland, with separate regular and loyalty prices and timestamped history\.
- 2026-11-06T20:48:54.840192Z: v2: Recover O’Briens catalogue collection using a verified rendered feed route after raw requests were rate\-limited\.
- 2026-11-06T21:16:22.306045Z: v3: Make the four accessible retailers required, keep Tesco optional and bounded, and correct sale\-pack volume parsing\.
- 2026-11-06T21:19:09.417378Z: v4: Preserve wine bottle sizes while using explicit can volumes ahead of unit\-price comparisons\.
- 2026-11-06T21:44:20.057917Z: v5: Exclude cocktail tools and distinguish alcohol strength from ingredient percentages\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/irish-wine-and-spirits-prices-by-retailer-ece8b068e56b?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
