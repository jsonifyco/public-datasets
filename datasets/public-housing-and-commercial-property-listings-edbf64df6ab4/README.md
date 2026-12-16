# Public Housing and Commercial Property Listings

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Public housing and commercial property listings with titles, locations, listing types, prices, and property details\.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-housing-and-commercial-property-listings-edbf64df6ab4?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-12-15T13:53:37.686368Z

## The brief

> I need this data: Public housing and commercial property listings with titles, locations, listing types, prices, and property details\.

Summary from the public dataset description.

## Public housing and commercial property listings / listings

7 total rows · 7 sampled · Output revision 1
Published: 2026-12-15T13:53:37.686368Z · Producing pipeline version: 1

[CSV sample](outputs/de25e706cb63/listings-8a836f245cd6/sample.csv) · [JSON sample](outputs/de25e706cb63/listings-8a836f245cd6/sample.json) · [Schema](outputs/de25e706cb63/listings-8a836f245cd6/schema.json)

| title | price | currency | price\_basis | source\_url | city | country | listing\_type |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Home for sale | 727500 | GBP | asking price | [https://www\.zoopla\.co\.uk/new\-homes/details/74994065/](<https://www.zoopla.co.uk/new-homes/details/74994065/>) | London | GB | sale |
| Home for sale | 210000 | GBP | asking price | [https://www\.rightmove\.co\.uk/properties/90595842](<https://www.rightmove.co.uk/properties/90595842>) | Bristol | GB | sale |
| Home for sale | 710000 | None | asking price | [https://www\.leboncoin\.fr/ad/ventes\_immobilieres/3311946988](<https://www.leboncoin.fr/ad/ventes_immobilieres/3311946988>) | Lyon | FR | sale |
| Home for sale | 270000 | GBP | asking price | [https://www\.rightmove\.co\.uk/properties/89548434](<https://www.rightmove.co.uk/properties/89548434>) | Bristol | GB | sale |
| Home for sale | 600000 | GBP | asking price | [https://www\.zoopla\.co\.uk/new\-homes/details/74994022/](<https://www.zoopla.co.uk/new-homes/details/74994022/>) | London | GB | sale |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| price | double precision |
| currency | text |
| price\_basis | text |
| source\_url | text |
| city | text |
| country | text |
| listing\_type | text |
| bedrooms | double precision |
| bathrooms | double precision |
| area | double precision |
| area\_unit | text |
| price\_qualifier | text |
| displayed\_floorplan\_count | text |
| advertised\_space\_count | text |
| source\_slug | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["select#95;public#95;pages"]
  n1["read#95;listing#95;facts"]
  n2["choose#95;distinct#95;examples"]
  n3["listings"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

- **select\_public\_pages**: Select bounded public listing candidates and city\-level searches\.
- **read\_listing\_facts**: Read approved public sources and immediately keep only safe city\-level facts\.
- **choose\_distinct\_examples**: Keep up to two distinct verified examples per source\.
- **listings**: Verified public property examples with city\-level facts\.

## Version history

- 2026-12-15T13:40:57.566200Z: v1: Collect up to two distinct public examples per approved source, keeping neutral titles and city\-level listing facts only\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-housing-and-commercial-property-listings-edbf64df6ab4?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
