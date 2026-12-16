# Public Grocery and Marketplace Offers

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Public grocery and marketplace examples with product details, prices, offers, store information, and a recall notice\.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-grocery-and-marketplace-offers-29dc2957810b?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-12-15T15:04:15.888081Z

## The brief

> I need this data: Public grocery and marketplace examples with product details, prices, offers, store information, and a recall notice\.

Summary from the public dataset description.

## Public grocery and marketplace offers / Examples

34 total rows · 10 sampled · Output revision 1
Published: 2026-12-15T15:04:15.888081Z · Producing pipeline version: 1

[CSV sample](outputs/86936e6417bb/examples-e68ee04dff59/sample.csv) · [JSON sample](outputs/86936e6417bb/examples-e68ee04dff59/sample.json) · [Schema](outputs/86936e6417bb/examples-e68ee04dff59/schema.json)

| title | source\_slug | source\_url | category | brand | city | region | price |
| --- | --- | --- | --- | --- | --- | --- | --- |
| JBL Charge 6 Bluetooth Speaker | flipkart | [https://flipkart\.com/jbl\-charge\-6\-powerful\-pro\-sound\-ai\-boost\-28\-hrs\-playtime\-ip68\-waterproof\-45\-w\-bluetooth\-speaker/p/itm527f8c657864b](<https://flipkart.com/jbl-charge-6-powerful-pro-sound-ai-boost-28-hrs-playtime-ip68-waterproof-45-w-bluetooth-speaker/p/itm527f8c657864b>) | None | JBL | None | None | 22999 |
| Lactantia PūrFiltre 2% milk | metro\_ca | [https://www\.metro\.ca/en/online\-grocery/aisles/dairy\-eggs/milk\-cream\-butter/2\-whole\-milk/2\-milk/p/068200010120](<https://www.metro.ca/en/online-grocery/aisles/dairy-eggs/milk-cream-butter/2-whole-milk/2-milk/p/068200010120>) | Milk | None | None | None | 4\.99 |
| Dairy Mannor UHT skimmed milk, 0\.3% fat | lidl\_gb | [https://www\.lidl\.co\.uk/p/dairy\-mannor\-uht\-skimmed\-milk\-0\-3/p10017357](<https://www.lidl.co.uk/p/dairy-mannor-uht-skimmed-milk-0-3/p10017357>) | Milk | None | None | None | None |
| LEGO Classic Bricks and Ideas Building Kit | walmart\_ca | [https://www\.walmart\.ca/en/ip/LEGO\-Classic\-Bricks\-and\-Ideas\-11001\-Building\-Kit\-123\-Piece/6000198855237](<https://www.walmart.ca/en/ip/LEGO-Classic-Bricks-and-Ideas-11001-Building-Kit-123-Piece/6000198855237>) | None | LEGO | None | None | 13\.98 |
| Côte d’Or banana milk chocolate bars | colruyt | [https://www\.colruyt\.be/nl/producten/2268](<https://www.colruyt.be/nl/producten/2268>) | Chocolate | None | None | None | None |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| source\_slug | text |
| source\_url | text |
| category | text |
| brand | text |
| city | text |
| region | text |
| price | double precision |
| currency | text |
| product\_code | text |
| location\_count | integer |
| pickup\_available | boolean |
| organic | boolean |
| serving\_ml | integer |
| calories\_per\_serving | integer |
| protein\_g\_per\_serving | integer |
| record\_type | text |
| country\_code | text |
| package\_size | double precision |
| package\_unit | text |
| pack\_count | integer |
| alternate\_price | double precision |
| alternate\_price\_type | text |
| offer\_start | text |
| offer\_end | text |
| verified\_on | text |
| price\_basis | text |
| minimum\_item\_count | integer |
| maximum\_item\_count | integer |
| notice\_type | text |
| regular\_opening\_days | text |
| regular\_opens\_at | text |
| regular\_closes\_at | text |
| model | text |
| stock\_status | text |
| condition | text |
| factory\_price\_amount | integer |
| price\_reported\_on | text |
| power\_watts | integer |
| screen\_diagonal\_cm | double precision |
| speaker\_diameter\_cm | integer |
| piece\_count | integer |
| capacity\_ml | integer |
| upholstery\_color\_count | integer |
| wood\_finish\_count | integer |
| original\_dataset\_id | text |
| original\_dataset\_version | integer |

## How the pipeline works

```mermaid
flowchart LR
  n0["snapshot#95;4"]
  n1["snapshot#95;3"]
  n2["snapshot#95;2"]
  n3["snapshot#95;1"]
  n4["select#95;examples"]
  n5["Examples"]
  n4 --> n5
  n0 --> n4
  n1 --> n4
  n2 --> n4
  n3 --> n4
```

- **snapshot\_4**: Saved public marketplace examples
- **snapshot\_3**: Saved public grocery examples
- **snapshot\_2**: Saved public grocery examples
- **snapshot\_1**: Saved public grocery examples
- **select\_examples**: Select one approved example per source from the four saved public snapshots, keeping only reviewed fields and snapshot provenance\.
- **Examples**: sink

## Version history

- 2026-12-15T15:03:53.580460Z: v1: Added a one\-time table with one public example from each of the 34 approved sources\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-grocery-and-marketplace-offers-29dc2957810b?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
