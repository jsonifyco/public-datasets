# Public Property, Product and Service Listings

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Public property, product and service listings with prices, property details, product attributes, job terms and source links where available\.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-property-products-and-services-21f9d3592c39?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-12-15T14:55:54.803787Z

## The brief

> I need this data: Public property, product and service listings with prices, property details, product attributes, job terms and source links where available\.

Summary from the public dataset description.

## Public property products and services / examples

27 total rows · 10 sampled · Output revision 1
Published: 2026-12-15T14:55:54.803787Z · Producing pipeline version: 1

[CSV sample](outputs/bab3102a717f/examples-c590b3c924c3/sample.csv) · [JSON sample](outputs/bab3102a717f/examples-c590b3c924c3/sample.json) · [Schema](outputs/bab3102a717f/examples-c590b3c924c3/schema.json)

| title | price | currency | asking\_price | monthly\_rent | annual\_salary\_min | annual\_salary\_max | face\_value |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Logitech M185 wireless optical mouse | 8\.99 | EUR | None | None | None | None | None |
| Gray wireless optical mouse | None | None | None | None | None | None | None |
| 1 L stainless steel water bottle | None | None | None | None | None | None | None |
| adidas Originals Samba OG trainers | 94\.99 | GBP | None | None | None | None | None |
| P &amp; B 260 cm kitchen unit | 1649 | EUR | None | None | None | None | None |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| price | double precision |
| currency | text |
| asking\_price | double precision |
| monthly\_rent | integer |
| annual\_salary\_min | integer |
| annual\_salary\_max | integer |
| face\_value | integer |
| face\_value\_currency | text |
| source\_url | text |
| source\_slug | text |
| brand | text |
| product\_category | text |
| category | text |
| property\_type | text |
| transaction\_type | text |
| bedrooms | integer |
| bathrooms | integer |
| floor\_area\_sqft | integer |
| floor\_area\_sqm | double precision |
| employment\_type | text |
| cuisine | text |
| condition | text |
| vehicle\_year | integer |
| mileage\_km | integer |
| in\_stock | boolean |
| output\_power\_w | integer |
| capacity\_ml | integer |
| original\_dataset\_id | text |
| original\_dataset\_version | integer |

## How the pipeline works

```mermaid
flowchart LR
  n0["marketplace#95;examples"]
  n1["retail#95;examples"]
  n2["public#95;snapshots"]
  n3["property#95;examples"]
  n4["select#95;snapshot#95;examples"]
  n5["examples"]
  n4 --> n5
  n0 --> n4
  n1 --> n4
  n2 --> n4
  n3 --> n4
```

- **marketplace\_examples**: Saved Marketplace examples worksheet, version one for this run\.
- **retail\_examples**: Saved Retail Examples worksheet, version one for this run\.
- **public\_snapshots**: Saved Snapshots worksheet, version one for this run\.
- **property\_examples**: Saved Examples worksheet, version one for this run\.
- **select\_snapshot\_examples**: Choose one checked example per approved source and keep only safe listing details and snapshot provenance\.
- **examples**: One representative public example per approved source\.

## Version history

- 2026-12-15T14:55:32.623943Z: v1: Create one table with 27 representative public examples from the four saved snapshots and retain their original dataset references\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-property-products-and-services-21f9d3592c39?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
