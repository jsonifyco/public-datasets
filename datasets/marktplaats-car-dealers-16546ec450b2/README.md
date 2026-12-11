# Marktplaats Car Dealers

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Marktplaats car dealer dataset with seller profiles, locations, membership tenure and active listing counts\.

[Get the full dataset for free](https://www.jsonify.com/datasets/marktplaats-car-dealers-16546ec450b2?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 2
- Last published: 2026-12-07T07:02:31.432647Z

## The brief

> I need this data: Marktplaats car dealer dataset with seller profiles, locations, membership tenure and active listing counts\.

Summary from the public dataset description.

## Marktplaats car dealers / sellers

50 total rows · 10 sampled · Output revision 5
Published: 2026-12-07T07:02:31.432647Z · Producing pipeline version: 2

[CSV sample](outputs/1aa6bc551c5b/sellers-02dc9cc87f93/sample.csv) · [JSON sample](outputs/1aa6bc551c5b/sellers-02dc9cc87f93/sample.json) · [Schema](outputs/1aa6bc551c5b/sellers-02dc9cc87f93/schema.json)

| active\_listing\_count | category | collected\_at | location | member\_since | seller\_name | seller\_profile\_url | seller\_type |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 20 | Auto's | 2026\-12\-07T07:01:34\.625087\+00:00 | Halsteren | 2 jaar | Boz Customsz B\.V\. | [https://www\.marktplaats\.nl/u/boz\-customsz\-b\-v/51795951/](<https://www.marktplaats.nl/u/boz-customsz-b-v/51795951/>) | business |
| 25 | Auto's | 2026\-12\-07T07:01:32\.606146\+00:00 | Rhoon | 17 jaar | Bosch Car Service Palsgraaf | [https://www\.marktplaats\.nl/u/bosch\-car\-service\-palsgraaf/764764/](<https://www.marktplaats.nl/u/bosch-car-service-palsgraaf/764764/>) | business |
| 273 | Auto's | 2026\-12\-07T07:01:25\.838046\+00:00 | Leerdam | 19 jaar | Europe\-Vans B\.V\. | [https://www\.marktplaats\.nl/u/europe\-vans\-b\-v/6615185/](<https://www.marktplaats.nl/u/europe-vans-b-v/6615185/>) | business |
| 10 | Auto's | 2026\-12\-07T07:01:49\.264460\+00:00 | Almelo | 1 jaar | Cars of Twente | [https://www\.marktplaats\.nl/u/cars\-of\-twente/56662849/](<https://www.marktplaats.nl/u/cars-of-twente/56662849/>) | business |
| 5 | Auto's | 2026\-12\-07T07:01:37\.409327\+00:00 | Alphen aan den Rijn | 9 jaar | Voisin &amp; Co | [https://www\.marktplaats\.nl/u/voisin\-co/26124696/](<https://www.marktplaats.nl/u/voisin-co/26124696/>) | business |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| active\_listing\_count | integer |
| category | text |
| collected\_at | text |
| location | text |
| member\_since | text |
| seller\_name | text |
| seller\_profile\_url | text |
| seller\_type | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["discover"]
  n1["seller"]
  n2["sample"]
  n3["sellers"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

- **discover**: Find distinct sellers in the business\-filtered Auto's category, following category result pages\.
- **seller**: Verify professional dealer status on a car listing, then read the seller's unfiltered active stock total\.
- **sample**: Keep one row per seller, select the requested sample size, and sort by active listing total\.
- **sellers**: Professional car dealers discovered in Marktplaats Auto's, with each seller's total active listings\.

## Version history

- 2026-11-14T18:15:15.389950Z: v1: Add a weekly\-refresh sample of professional Marktplaats car dealers with current active listing totals\.
- 2026-11-14T18:16:54.245510Z: v2: Restrict the demo to professional dealerships, excluding personal accounts even if their advertisements are business\-labelled\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/marktplaats-car-dealers-16546ec450b2?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
