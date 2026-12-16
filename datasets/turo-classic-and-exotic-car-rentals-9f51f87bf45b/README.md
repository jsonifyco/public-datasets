# Turo Classic and Exotic Car Rentals

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Saved Turo listings for classic, exotic and sports cars, with daily prices and trip context\. Snapshot: 60 listings\.

[Get the full dataset for free](https://www.jsonify.com/datasets/turo-classic-and-exotic-car-rentals-9f51f87bf45b?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-11-13T15:58:41.083512Z

## The brief

> I need this data: Saved Turo listings for classic, exotic and sports cars, with daily prices and trip context\. Snapshot: 60 listings\.

Summary from the public dataset description.

## Turo classic and exotic car rentals / Listings

60 total rows · 10 sampled · Output revision 1
Published: 2026-11-13T15:58:41.083512Z · Producing pipeline version: 1

[CSV sample](outputs/4aeb93a90938/listings-5009238dba6b/sample.csv) · [JSON sample](outputs/4aeb93a90938/listings-5009238dba6b/sample.json) · [Schema](outputs/4aeb93a90938/listings-5009238dba6b/schema.json)

| make | model | daily\_price | currency | city | year | listing\_url | pickup\_location |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Porsche | 911 | 368 | USD | Miami | 2022 | [https://turo\.com/us/en/car\-rental/united\-states/miami\-fl/porsche/911/1840420](<https://turo.com/us/en/car-rental/united-states/miami-fl/porsche/911/1840420>) | Miami, FL |
| Porsche | 911 | 367 | USD | Miami | 2022 | [https://turo\.com/us/en/car\-rental/united\-states/miami\-fl/porsche/911/3258853](<https://turo.com/us/en/car-rental/united-states/miami-fl/porsche/911/3258853>) | Miami, FL |
| Porsche | 911 | 970 | USD | New York | 2022 | [https://turo\.com/us/en/car\-rental/united\-states/jersey\-city\-nj/porsche/911/3710855](<https://turo.com/us/en/car-rental/united-states/jersey-city-nj/porsche/911/3710855>) | Jersey City, NJ |
| Lamborghini | Huracan EVO | 1518 | USD | Los Angeles | 2023 | [https://turo\.com/us/en/car\-rental/united\-states/beverly\-hills\-ca/lamborghini/huracan\-evo/2016276](<https://turo.com/us/en/car-rental/united-states/beverly-hills-ca/lamborghini/huracan-evo/2016276>) | Beverly Hills, CA |
| Lamborghini | Huracan EVO | 1439 | USD | Los Angeles | 2021 | [https://turo\.com/us/en/car\-rental/united\-states/beverly\-hills\-ca/lamborghini/huracan\-evo/2888385](<https://turo.com/us/en/car-rental/united-states/beverly-hills-ca/lamborghini/huracan-evo/2888385>) | Beverly Hills, CA |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| make | text |
| model | text |
| daily\_price | double precision |
| currency | text |
| city | text |
| year | integer |
| listing\_url | text |
| pickup\_location | text |
| trip\_start | text |
| trip\_end | text |
| price\_basis | text |
| rating | double precision |
| trip\_count | integer |
| host\_name | text |
| host\_type | text |
| captured\_at | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["saved0"]
  n1["prepare"]
  n2["tables"]
  n3["Listings"]
  n1 --> n2
  n0 --> n1
  n2 --> n3
  n0 --> n1
```

- **saved0**: Read the existing saved worksheet without contacting any sources\.
- **prepare**: Copy the saved sample and sort it for public reading without refreshing sources\.
- **tables**: Keep the saved worksheets separate in the public workbook\.
- **Listings**: Existing saved sample records\.

## Version history

- 2026-11-13T15:58:27.529320Z: v1: Make the saved sample available for a neutral public page without new collection\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/turo-classic-and-exotic-car-rentals-9f51f87bf45b?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
