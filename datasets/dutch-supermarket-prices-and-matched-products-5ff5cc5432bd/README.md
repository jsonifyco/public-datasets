# Dutch Supermarket Prices and Matched Products

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Dutch supermarket prices dataset with saved price observations, matched products and source coverage\.

[Get the full dataset for free](https://www.jsonify.com/datasets/dutch-supermarket-prices-and-matched-products-5ff5cc5432bd?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-11-13T16:02:24.087625Z

## The brief

> I need this data: Dutch supermarket prices dataset with saved price observations, matched products and source coverage\.

Summary from the public dataset description.

## Dutch supermarket prices and matched products / Prices

3,000 total rows · 50 sampled · Output revision 1
Published: 2026-11-13T16:02:24.087625Z · Producing pipeline version: 1

[CSV sample](outputs/3624f6928de2/prices-5a6e4f56c0a2/sample.csv) · [JSON sample](outputs/3624f6928de2/prices-5a6e4f56c0a2/sample.json) · [Schema](outputs/3624f6928de2/prices-5a6e4f56c0a2/schema.json)

| product\_name | brand | price | currency | promo\_price | unit\_price | pack\_size | URL |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Croky Bolognese Flavour 200 g | Croky | 2\.29 | EUR | None | EUR 11\.45/kg | 200 G | [https://www\.jumbo\.com/producten/croky\-bolognese\-flavour\-200\-g\-651802ZK](<https://www.jumbo.com/producten/croky-bolognese-flavour-200-g-651802ZK>) |
| Jumbo Allesreiniger Bloemen 1,25L | Jumbo | 0\.79 | EUR | None | EUR 0\.63/l | 1250 ml | [https://www\.jumbo\.com/producten/jumbo\-allesreiniger\-bloemen\-1,25l\-447831FLS](<https://www.jumbo.com/producten/jumbo-allesreiniger-bloemen-1,25l-447831FLS>) |
| Roze koeken mini | HEERLIJCK BANKET | 1\.48 | EUR | None | EUR 0\.18/st | 8 stuks | [https://www\.aldi\.nl/product/roze\-koeken\-mini\-1224043\.html](<https://www.aldi.nl/product/roze-koeken-mini-1224043.html>) |
| Jumbo Goed Begin 500 g | Jumbo | 0\.93 | EUR | None | EUR 1\.86/kg | 500 g | [https://www\.jumbo\.com/producten/jumbo\-goed\-begin\-500\-g\-383449CUP](<https://www.jumbo.com/producten/jumbo-goed-begin-500-g-383449CUP>) |
| Basilicum grote pot |  | 1\.89 | EUR | None |  | Per stuk | [https://www\.dirk\.nl/boodschappen/aardappelen\-groente\-fruit/sla\-verse\-kruiden/basilicum%20grote%20pot/58243](<https://www.dirk.nl/boodschappen/aardappelen-groente-fruit/sla-verse-kruiden/basilicum%20grote%20pot/58243>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| product\_name | text |
| brand | text |
| price | text |
| currency | text |
| promo\_price | text |
| unit\_price | text |
| pack\_size | text |
| URL | text |
| retailer | text |
| availability | text |
| category | text |
| source\_category | text |
| price\_context | text |
| captured\_date | text |
| EAN | text |
| promo\_text\_mechanic | text |
| unit\_price\_basis | text |
| match\_method | text |
| source\_product\_id | text |
| canonical\_product\_id | text |

## Dutch supermarket prices and matched products / Matched products

77 total rows · 10 sampled · Output revision 1
Published: 2026-11-13T16:02:24.087625Z · Producing pipeline version: 1

[CSV sample](outputs/3624f6928de2/matched-products-3cf034c164ec/sample.csv) · [JSON sample](outputs/3624f6928de2/matched-products-3cf034c164ec/sample.json) · [Schema](outputs/3624f6928de2/matched-products-3cf034c164ec/schema.json)

| product\_name | brand | pack\_size | Aldi\_NL\_price | currency | Aldi\_NL\_promo\_price | Dirk\_price | Dirk\_promo\_price |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Fanta Orange | Fanta | 1\.5 L | None | EUR | None | 2\.29 | None |
| Milka Chocoladereep oreo | Milka | 100 g | None | EUR | None | 1\.69 | None |
| Campina Langlekker halfvolle melk | Campina | 1 liter | None | EUR | None | None | None |
| Coolbest Fruitdrink mango | Coolbest | 1 liter | None | EUR | None | 2\.15 | None |
| Optimel Drinkyoghurt framboos 0% vet | Optimel | 1L | None | EUR | None | 1\.87 | 0\.99 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| product\_name | text |
| brand | text |
| pack\_size | text |
| Aldi\_NL\_price | text |
| currency | text |
| Aldi\_NL\_promo\_price | text |
| Dirk\_price | text |
| Dirk\_promo\_price | text |
| Jumbo\_price | text |
| Jumbo\_promo\_price | text |
| Lidl\_NL\_price | text |
| Lidl\_NL\_promo\_price | text |
| PLUS\_price | text |
| PLUS\_promo\_price | text |
| EAN | text |
| captured\_date | text |
| retailer\_count | integer |
| match\_method | text |
| canonical\_product\_id | text |

## Dutch supermarket prices and matched products / Coverage

6 total rows · 6 sampled · Output revision 1
Published: 2026-11-13T16:02:24.087625Z · Producing pipeline version: 1

[CSV sample](outputs/3624f6928de2/coverage-523487a5de21/sample.csv) · [JSON sample](outputs/3624f6928de2/coverage-523487a5de21/sample.json) · [Schema](outputs/3624f6928de2/coverage-523487a5de21/schema.json)

| coverage\_note | price\_rows | retailer | matched\_products | ean\_rows | dairy\_rows | drinks\_rows | fresh\_rows |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Priced public assortment/offer subset; unpriced listings excluded; no exact matches in this sample | 107 | Lidl NL | 0 | 31 | 1 | 5 | 86 |
| Public default online/in\-store prices; no selected postcode or local stock guarantee | 656 | Jumbo | 47 | 645 | 140 | 137 | 129 |
| Public default online/in\-store prices; no selected postcode or local stock guarantee | 888 | Dirk | 51 | 0 | 177 | 177 | 178 |
| Public pages direct customers to the app for current offers; no current product\-price catalogue collected | 0 | Picnic | 0 | 0 | 0 | 0 | 0 |
| Public default online/in\-store prices; no selected postcode or local stock guarantee | 594 | PLUS | 59 | 594 | 120 | 125 | 103 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| coverage\_note | text |
| price\_rows | integer |
| retailer | text |
| matched\_products | integer |
| ean\_rows | integer |
| dairy\_rows | integer |
| drinks\_rows | integer |
| fresh\_rows | integer |
| household\_rows | integer |
| snacks\_rows | integer |

## How the pipeline works

```mermaid
flowchart LR
  n0["saved2"]
  n1["saved1"]
  n2["saved0"]
  n3["prepare"]
  n4["tables"]
  n5["Prices"]
  n6["Matched products"]
  n7["Coverage"]
  n3 --> n4
  n0 --> n3
  n1 --> n3
  n2 --> n3
  n4 --> n7
  n4 --> n6
  n4 --> n5
  n2 --> n3
  n1 --> n3
  n0 --> n3
```

- **saved2**: Read the existing saved worksheet without contacting any sources\.
- **saved1**: Read the existing saved worksheet without contacting any sources\.
- **saved0**: Read the existing saved worksheet without contacting any sources\.
- **prepare**: Copy the saved sample and sort it for public reading without refreshing sources\.
- **tables**: Keep the saved worksheets separate in the public workbook\.
- **Prices**: Existing saved sample records\.
- **Matched products**: Existing saved sample records\.
- **Coverage**: Existing saved sample records\.

## Version history

- 2026-11-13T16:02:09.110713Z: v1: Make the saved sample available for a neutral public page without new collection\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/dutch-supermarket-prices-and-matched-products-5ff5cc5432bd?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
