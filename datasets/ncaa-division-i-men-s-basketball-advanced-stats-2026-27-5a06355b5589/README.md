# Bart Torvik data: NCAA D1 men's basketball team stats dataset

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

NCAA Division I men's basketball team stats from Bart Torvik, including T\-Rank ratings, adjusted efficiency, tempo, four factors and three\-point rates\. Export to CSV, Excel or Google Sheets\.

[Get the full dataset for free](https://www.jsonify.com/datasets/ncaa-division-i-men-s-basketball-advanced-stats-2026-27-5a06355b5589?action=get) — CSV or JSON · Email required

- Refresh: daily
- Active pipeline version: 1
- Last published: 2026-12-14T10:10:14.432783Z

## The brief

> I need this data: NCAA Division I men's basketball team stats from Bart Torvik, including T\-Rank ratings, adjusted efficiency, tempo, four factors and three\-point rates\. Export to CSV, Excel or Google Sheets\.

Summary from the public dataset description.

## NCAA Division I Men's Basketball Advanced Stats 2026–27 / team\_captures

10,950 total rows · 50 sampled · Output revision 30
Published: 2026-12-14T10:10:14.432783Z · Producing pipeline version: 1

[CSV sample](outputs/3c02706620bf/team-captures-b62e049933b3/sample.csv) · [JSON sample](outputs/3c02706620bf/team-captures-b62e049933b3/sample.json) · [Schema](outputs/3c02706620bf/team-captures-b62e049933b3/schema.json)

| capture\_date | captured\_at | team | conference | record | source\_url | statistics\_status | games\_played |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2026\-12\-07 | 2026\-12\-07T10:00:58\.757539\+00:00 | Syracuse | ACC | 6\-2 | [https://barttorvik\.com/2027\_team\_results\.csv](<https://barttorvik.com/2027_team_results.csv>) | Available | 8 |
| 2026\-11\-21 | 2026\-11\-21T10:00:11\.249744\+00:00 | Central Arkansas | UAC | 2\-3 | [https://barttorvik\.com/2027\_team\_results\.csv](<https://barttorvik.com/2027_team_results.csv>) | Available | 5 |
| 2026\-11\-27 | 2026\-11\-27T10:01:02\.627765\+00:00 | Albany | AE | 4\-5 | [https://barttorvik\.com/2027\_team\_results\.csv](<https://barttorvik.com/2027_team_results.csv>) | Available | 9 |
| 2026\-12\-09 | 2026\-12\-09T10:00:31\.854753\+00:00 | Miami FL | ACC | 9\-2 | [https://barttorvik\.com/2027\_team\_results\.csv](<https://barttorvik.com/2027_team_results.csv>) | Available | 11 |
| 2026\-11\-30 | 2026\-11\-30T10:01:07\.520637\+00:00 | Mississippi | SEC | 6\-1 | [https://barttorvik\.com/2027\_team\_results\.csv](<https://barttorvik.com/2027_team_results.csv>) | Available | 7 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| capture\_date | text |
| captured\_at | text |
| team | text |
| conference | text |
| record | text |
| source\_url | text |
| statistics\_status | text |
| games\_played | integer |
| rank | integer |
| adjusted\_offensive\_efficiency | double precision |
| adjusted\_defensive\_efficiency | double precision |
| adjusted\_tempo | double precision |
| barthag | double precision |
| efg\_pct | double precision |
| def\_efg\_pct | double precision |
| turnover\_pct | double precision |
| def\_turnover\_pct | double precision |
| offensive\_rebound\_pct | double precision |
| def\_offensive\_rebound\_pct | double precision |
| free\_throw\_rate | double precision |
| def\_free\_throw\_rate | double precision |
| three\_point\_rate | double precision |
| def\_three\_point\_rate | double precision |
| three\_point\_pct | double precision |
| def\_three\_point\_pct | double precision |

## How the pipeline works

```mermaid
flowchart LR
  n0["ratings"]
  n1["factors"]
  n2["team#95;captures"]
  n0 --> n1
  n1 --> n2
```

- **ratings**: Read the complete 2026–27 T\-Rank ratings export, including records and adjusted efficiencies\.
- **factors**: Join the complete four\-factor and three\-point export by exact team name, preserving every team and flagging unavailable source statistics\.
- **team\_captures**: One row per Division I team per capture, with Lisbon capture date and source statistics\.

## Version history

- 2026-11-16T09:15:02.301564Z: v1: Added daily historical captures of all 365 teams’ T\-Rank ratings, four factors and three\-point statistics\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/ncaa-division-i-men-s-basketball-advanced-stats-2026-27-5a06355b5589?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
