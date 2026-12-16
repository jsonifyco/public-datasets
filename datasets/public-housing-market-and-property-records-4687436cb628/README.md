# Public Housing Market and Property Records

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Public housing data covering sale and rental listings, housing\-market statistics, and property records\.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-housing-market-and-property-records-4687436cb628?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-12-15T16:06:40.145744Z

## The brief

> I need this data: Public housing data covering sale and rental listings, housing\-market statistics, and property records\.

Summary from the public dataset description.

## Public housing market and property records / property\_examples

29 total rows · 10 sampled · Output revision 1
Published: 2026-12-15T16:06:40.145744Z · Producing pipeline version: 1

[CSV sample](outputs/480d2cc2e656/property-examples-112ddd26a63d/sample.csv) · [JSON sample](outputs/480d2cc2e656/property-examples-112ddd26a63d/sample.json) · [Schema](outputs/480d2cc2e656/property-examples-112ddd26a63d/schema.json)

| title | facts | source\_url | source\_slug | original\_dataset\_version | original\_dataset\_id |
| --- | --- | --- | --- | --- | --- |
| Berlin room in a shared apartment | \{"city": "Berlin", "country": "DE", "category": "room\_rental", "currency": "EUR", "rent\_max": 590, "rent\_min": 590, "rent\_period": "month", "floor\_area\_m2": 16\.0} | [https://www\.wg\-gesucht\.de/wg\-zimmer\-in\-Berlin\-Mitte\.13045783\.html](<https://www.wg-gesucht.de/wg-zimmer-in-Berlin-Mitte.13045783.html>) | wg\_gesucht | 1 | b38fd714f861 |
| Orlando apartment community | \{"city": "Orlando", "units": 308, "country": "US", "category": "rental\_community", "pets\_allowed": true, "fitness\_center": true} | [https://www\.rent\.com/apartment/pointe\-parc\-at\-avalon\-orlando\-fl\-lc5920670](<https://www.rent.com/apartment/pointe-parc-at-avalon-orlando-fl-lc5920670>) | rent | 1 | b38fd714f861 |
| Milan apartment sale example | \{"city": "Milan", "price": 750000, "rooms": 5, "area\_m2": 143\.0, "country": "Italy", "currency": "EUR", "bathrooms": 2, "area\_basis": "Listed area", "price\_basis": "Asking price", "example\_type": "Sale listing", "property\_type": "Apartment"} | [https://www\.casa\.it/immobili/53374054/](<https://www.casa.it/immobili/53374054/>) | casa\_it | 1 | b697dd1bc602 |
| Auckland apartment for sale | \{"city": "Auckland", "country": "NZ", "bedrooms": 2, "category": "apartment\_sale", "currency": "NZD", "bathrooms": 1, "price\_type": "enquiries\_over", "sale\_price": 300000, "floor\_area\_m2": 40\.0} | [https://www\.trademe\.co\.nz/a/property/residential/sale/auckland/auckland\-city/city\-centre/listing/6156050490](<https://www.trademe.co.nz/a/property/residential/sale/auckland/auckland-city/city-centre/listing/6156050490>) | trade\_me\_property | 1 | b38fd714f861 |
| Warsaw apartment sale example | \{"city": "Warsaw", "price": 1059000, "rooms": 2, "area\_m2": 41\.53, "country": "Poland", "currency": "PLN", "area\_basis": "Listed area", "price\_basis": "Asking price", "example\_type": "Sale listing", "property\_type": "Apartment"} | [https://gratka\.pl/nieruchomosci/mieszkanie\-warszawa/ob/49502031](<https://gratka.pl/nieruchomosci/mieszkanie-warszawa/ob/49502031>) | gratka | 1 | b697dd1bc602 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| facts | jsonb |
| source\_url | text |
| source\_slug | text |
| original\_dataset\_version | integer |
| original\_dataset\_id | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["snapshot#95;3"]
  n1["snapshot#95;2"]
  n2["snapshot#95;1"]
  n3["select#95;examples"]
  n4["property#95;examples"]
  n3 --> n4
  n0 --> n3
  n1 --> n3
  n2 --> n3
```

- **snapshot\_3**: Approved public property snapshot 3
- **snapshot\_2**: Approved public property snapshot 2
- **snapshot\_1**: Approved public property snapshot 1
- **select\_examples**: Select one checked example per approved source and keep its public facts and snapshot provenance\.
- **property\_examples**: One verified example per approved housing or property source\.

## Version history

- 2026-12-15T16:06:21.241562Z: v1: Adds one verified public example per approved source, with useful property facts and snapshot provenance\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-housing-market-and-property-records-4687436cb628?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
