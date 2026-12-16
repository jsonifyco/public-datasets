# Public Restaurants and Menus

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Examples of public restaurant and menu information, including venue details, prices, services, and a historical Gojek fee bulletin\.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-restaurants-and-menus-2a31ec526a7c?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-12-15T16:03:51.088557Z

## The brief

> I need this data: Examples of public restaurant and menu information, including venue details, prices, services, and a historical Gojek fee bulletin\.

Summary from the public dataset description.

## Public restaurants and menus / Examples

25 total rows · 10 sampled · Output revision 1
Published: 2026-12-15T16:03:51.088557Z · Producing pipeline version: 1

[CSV sample](outputs/9ab45cdcc233/examples-e68ee04dff59/sample.csv) · [JSON sample](outputs/9ab45cdcc233/examples-e68ee04dff59/sample.json) · [Schema](outputs/9ab45cdcc233/examples-e68ee04dff59/schema.json)

| title | source\_url | city | country\_code | facts | source\_slug | original\_dataset\_id | original\_dataset\_version |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Dubai Japanese restaurant profile | [https://eatapp\.co/zuma\-difc](<https://eatapp.co/zuma-difc>) | Dubai | AE | \{"cuisine": "Japanese", "price\_tier": "$$$", "dining\_style": "Fine dining"} | eatapp | 77276756a33a | 1 |
| Nando’s restaurant in Manchester | [https://www\.nandos\.co\.uk/restaurants/manchester\-arndale](<https://www.nandos.co.uk/restaurants/manchester-arndale>) | Manchester | GB | \{"wifi": true, "carryout": true, "example\_type": "location\_detail", "organization": "Nando’s", "wheelchair\_access": true} | nandos\_uk | 575b2960967b | 1 |
| McDonald’s menu in Milan | [https://www\.justeat\.it/restaurants\-mcdonalds\-\-\-oberdan\-milano/menu](<https://www.justeat.it/restaurants-mcdonalds---oberdan-milano/menu>) | Milan | IT | \{"price": 3\.8, "product": "Mac&amp;Cheese Bites", "category": "Novità e Promozioni", "currency": "EUR", "example\_type": "menu", "organization": "McDonald’s"} | justeat\_italy | 575b2960967b | 1 |
| Baguette nutrition | [https://www\.pret\.co\.uk/en\-GB/products/UK001040/brie\-tomato\-and\-basil\-baguette](<https://www.pret.co.uk/en-GB/products/UK001040/brie-tomato-and-basil-baguette>) | None | GB | \{"fat\_g": 15\.2, "item\_name": "Brie, Tomato &amp; Basil Baguette", "protein\_g": 17\.6, "example\_type": "product nutrition", "calories\_kcal": 439, "nutrition\_basis": "Per serving"} | pret\_uk | 11791ef84b0c | 1 |
| San Jose pizza location directory | [https://pizza\.dominos\.com/california/san\-jose](<https://pizza.dominos.com/california/san-jose>) | San Jose | US | \{"directory\_listing\_count": 11} | dominos\_us | 77276756a33a | 1 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| source\_url | text |
| city | text |
| country\_code | text |
| facts | jsonb |
| source\_slug | text |
| original\_dataset\_id | text |
| original\_dataset\_version | integer |

## How the pipeline works

```mermaid
flowchart LR
  n0["snapshot#95;3"]
  n1["snapshot#95;2"]
  n2["snapshot#95;1"]
  n3["select#95;examples"]
  n4["Examples"]
  n3 --> n4
  n0 --> n3
  n1 --> n3
  n2 --> n3
```

- **snapshot\_3**: Saved public examples, snapshot 3\.
- **snapshot\_2**: Saved public examples, snapshot 2\.
- **snapshot\_1**: Saved public examples, snapshot 1\.
- **select\_examples**: Select the approved example from each public source and retain its useful facts and snapshot provenance\.
- **Examples**: sink

## Version history

- 2026-12-15T16:03:32.056018Z: v1: Combined the approved public snapshot examples into one table, retaining source facts and provenance\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-restaurants-and-menus-2a31ec526a7c?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
