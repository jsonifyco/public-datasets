# Public Market Events, Travel and Business Listings

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Public market events, travel and business listings with direct links and selected details for each example\.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-market-events-travel-and-business-listings-5d7baf518f6b?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-12-15T13:53:31.977037Z

## The brief

> I need this data: Public market events, travel and business listings with direct links and selected details for each example\.

Summary from the public dataset description.

## Public market events, travel and business listings / examples

11 total rows · 10 sampled · Output revision 1
Published: 2026-12-15T13:53:31.977037Z · Producing pipeline version: 1

[CSV sample](outputs/74bf4e590f24/examples-c590b3c924c3/sample.csv) · [JSON sample](outputs/74bf4e590f24/examples-c590b3c924c3/sample.json) · [Schema](outputs/74bf4e590f24/examples-c590b3c924c3/schema.json)

| title | source\_url | category | city | event\_date | stars | guest\_rating | market\_count |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Chicago daily high temperature | [https://api\.elections\.kalshi\.com/trade\-api/v2/events/KXHIGHCHI\-26DEC10](<https://api.elections.kalshi.com/trade-api/v2/events/KXHIGHCHI-26DEC10>) | Weather event | Chicago | 2026\-12\-10 | None | None | 6 |
| Dominos directory listing | [https://www\.yellowpages\.com/springboro\-oh/mip/dominos\-pizza\-467290941](<https://www.yellowpages.com/springboro-oh/mip/dominos-pizza-467290941>) | Business directory | Springboro | None | None | None | None |
| The Langham London | [https://www\.kayak\.com/London\-Hotels\-The\-Langham\-London\.12856\.ksp](<https://www.kayak.com/London-Hotels-The-Langham-London.12856.ksp>) | Hotel | London | None | 5 | 9\.2 | None |
| New York daily high temperature | [https://api\.elections\.kalshi\.com/trade\-api/v2/events/KXHIGHNY\-26DEC10](<https://api.elections.kalshi.com/trade-api/v2/events/KXHIGHNY-26DEC10>) | Weather event | New York | 2026\-12\-10 | None | None | 6 |
| Prediction event 16183 | [https://gamma\-api\.polymarket\.com/events/16183](<https://gamma-api.polymarket.com/events/16183>) | Prediction event | None | None | None | None | 7 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| source\_url | text |
| category | text |
| city | text |
| event\_date | text |
| stars | double precision |
| guest\_rating | double precision |
| market\_count | integer |
| category\_count | integer |
| has\_bicycles | boolean |
| public\_link\_count | integer |
| amenity\_count | integer |
| hours\_group\_count | integer |
| event\_active | boolean |
| event\_closed | boolean |
| mutually\_exclusive | boolean |
| source\_slug | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["selections"]
  n1["collect"]
  n2["select#95;pairs"]
  n3["examples"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

- **selections**: Select public city directories, profiles, job posts, venues and prediction events\.
- **collect**: Read only the eight requested libraries and keep selected counts, dates, ratings and city\-level facts\.
- **select\_pairs**: Remove duplicate links and keep the first two available examples per source\.
- **examples**: sink

## Version history

- 2026-12-15T13:41:04.251267Z: v1: Collect up to two safe public examples per requested library in one table\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-market-events-travel-and-business-listings-5d7baf518f6b?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
