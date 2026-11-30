# Marktplaats Car Dealers

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Marktplaats car dealer dataset with seller profiles, locations, membership tenure and active listing counts\.

[Get the full dataset for free](https://www.jsonify.com/datasets/marktplaats-car-dealers-16546ec450b2?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 2
- Last published: 2026-11-30T07:02:56.393907Z

## The brief

> I need this data: Marktplaats car dealer dataset with seller profiles, locations, membership tenure and active listing counts\.

Summary from the public dataset description.

## Marktplaats car dealers / sellers

50 total rows · 10 sampled · Output revision 4
Published: 2026-11-30T07:02:56.393907Z · Producing pipeline version: 2

[CSV sample](outputs/1aa6bc551c5b/sellers-02dc9cc87f93/sample.csv) · [JSON sample](outputs/1aa6bc551c5b/sellers-02dc9cc87f93/sample.json) · [Schema](outputs/1aa6bc551c5b/sellers-02dc9cc87f93/schema.json)

| active\_listing\_count | category | collected\_at | location | member\_since | seller\_name | seller\_profile\_url | seller\_type |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 33 | Auto's | 2026\-11\-30T07:02:07\.344550\+00:00 | Doesburg | 4 jaar | Experience Store Doesburg | [https://www\.marktplaats\.nl/u/experience\-store\-doesburg/45728236/](<https://www.marktplaats.nl/u/experience-store-doesburg/45728236/>) | business |
| 33 | Auto's | 2026\-11\-30T07:02:14\.508296\+00:00 | Rijswijk | 21 jaar | Korteland Auto's | [https://www\.marktplaats\.nl/u/korteland\-auto\-s/98846/](<https://www.marktplaats.nl/u/korteland-auto-s/98846/>) | business |
| 7 | Auto's | 2026\-11\-30T07:01:56\.433132\+00:00 | Etten\-Leur | 20 jaar | Vosdonk Occasions | [https://www\.marktplaats\.nl/u/vosdonk\-occasions/4749129/](<https://www.marktplaats.nl/u/vosdonk-occasions/4749129/>) | business |
| 7 | Auto's | 2026\-11\-30T07:01:55\.905170\+00:00 | Soesterberg | 6 jaar | AutoPalace Soesterberg | [https://www\.marktplaats\.nl/u/autopalace\-soesterberg/39935006/](<https://www.marktplaats.nl/u/autopalace-soesterberg/39935006/>) | business |
| 26 | Auto's | 2026\-11\-30T07:02:03\.993641\+00:00 | Tull en 't Waal | 1 jaar | Van Waal Cars | [https://www\.marktplaats\.nl/u/van\-waal\-cars/56290400/](<https://www.marktplaats.nl/u/van-waal-cars/56290400/>) | business |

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
