# Public Company Property and News Snapshots

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

A published table of public company property and news snapshots, with source references and titles\.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-company-property-and-news-snapshots-82e4674c2920?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-12-15T17:23:34.644652Z

## The brief

> I need this data: A published table of public company property and news snapshots, with source references and titles\.

Summary from the public dataset description.

## Public company property and news snapshots / snapshots

34 total rows · 10 sampled · Output revision 1
Published: 2026-12-15T17:23:34.644652Z · Producing pipeline version: 1

[CSV sample](outputs/88376614cc83/snapshots-2b36a6e66315/sample.csv) · [JSON sample](outputs/88376614cc83/snapshots-2b36a6e66315/sample.json) · [Schema](outputs/88376614cc83/snapshots-2b36a6e66315/schema.json)

| title | source\_url | facts | source\_slug | source\_dataset\_version | source\_dataset\_id |
| --- | --- | --- | --- | --- | --- |
| Medium fries | [https://www\.mcdonalds\.fr/nos\-produits/nos\-frites\-et\-sauces/frite](<https://www.mcdonalds.fr/nos-produits/nos-frites-et-sauces/frite>) | \{"country": "France", "language": "fr", "record\_type": "menu\_item", "fat\_g\_per\_portion": 16, "carbs\_g\_per\_portion": 41, "energy\_kcal\_per\_portion": 328} | mcdonalds\_fr | 1 | e9f7f574253e |
| GoElectric overnight tariff | [https://www\.edfenergy\.com/electric\-cars/ev\-tariffs](<https://www.edfenergy.com/electric-cars/ev-tariffs>) | \{"tariff": "GoElectric", "country\_code": "GB", "off\_peak\_end\_local": "06:00", "off\_peak\_start\_local": "23:00", "price\_fixed\_for\_term": true, "off\_peak\_hours\_nightly": 7, "off\_peak\_pence\_per\_kwh": 6\.66} | edf\_energy | 1 | b9ccf6e82b19 |
| Webb telescope mirror image | [https://x\.com/i/status/1492166471769808916](<https://x.com/i/status/1492166471769808916>) | \{"has\_image": true, "example\_type": "Public post", "published\_date": "2022\-02\-11T00:00:00"} | x | 1 | aad7a75f12ef |
| Wood\-pulp tissues, 6 packs | [https://pangduoduo\.yangkeduo\.com/](<https://pangduoduo.yangkeduo.com/>) | \{"price": 3\.01, "category": "Featured product", "currency": "CNY", "pack\_count": 6, "price\_basis": "After coupon", "source\_item\_id": "1034785676223"} | pinduoduo | 1 | d37f789e2932 |
| Residential electricity — Tier 1 | [https://longmontcolorado\.gov/longmont\-power\-communications/rates\-and\-fees/residential\-rates/](<https://longmontcolorado.gov/longmont-power-communications/rates-and-fees/residential-rates/>) | \{"city": "Longmont", "price": 17\.5, "currency": "USD", "price\_basis": "service\_charge", "record\_type": "electricity\_rate", "country\_code": "US", "evidence\_type": "rate\_table", "max\_usage\_kwh": 750, "billing\_period": "month", "summer\_cents\_per\_kwh": 11\.64, "non\_summer\_cents\_per\_kwh": 10\.57} | longmont | 1 | c33ff72c0c47 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| source\_url | text |
| facts | jsonb |
| source\_slug | text |
| source\_dataset\_version | integer |
| source\_dataset\_id | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["snapshots#95;6"]
  n1["snapshots#95;5"]
  n2["snapshots#95;4"]
  n3["snapshots#95;3"]
  n4["snapshots#95;2"]
  n5["snapshots#95;1"]
  n6["select#95;snapshots"]
  n7["snapshots"]
  n6 --> n7
  n0 --> n6
  n1 --> n6
  n2 --> n6
  n3 --> n6
  n4 --> n6
  n5 --> n6
```

- **snapshots\_6**: Saved public snapshots: Social examples, group 6\.
- **snapshots\_5**: Saved public snapshots: Snapshots, group 5\.
- **snapshots\_4**: Saved public snapshots: Snapshots, group 4\.
- **snapshots\_3**: Saved public snapshots: Snapshots, group 3\.
- **snapshots\_2**: Saved public snapshots: Catalogue snapshots, group 2\.
- **snapshots\_1**: Saved public snapshots: Snapshots, group 1\.
- **select\_snapshots**: Select the approved public examples from the saved worksheets and keep only their reviewed fields and provenance\.
- **snapshots**: One verified example per approved source, with structured facts and original dataset provenance\.

## Version history

- 2026-12-15T17:23:13.884443Z: v1: Create one table of 34 verified public examples from saved snapshots, with source facts and original dataset provenance\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-company-property-and-news-snapshots-82e4674c2920?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
