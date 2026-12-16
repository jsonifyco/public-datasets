# Bart Torvik data: NCAA D1 men's basketball team stats dataset

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

NCAA Division I men's basketball team stats from Bart Torvik, including T\-Rank ratings, adjusted efficiency, tempo, four factors and three\-point rates\. Export to CSV, Excel or Google Sheets\.

[Get the full dataset for free](https://www.jsonify.com/datasets/ncaa-division-i-men-s-basketball-advanced-stats-2026-27-5a06355b5589?action=get) — CSV or JSON · Email required

- Refresh: daily
- Active pipeline version: 1
- Last published: 2026-12-15T10:00:46.721877Z

## The brief

> I need this data: NCAA Division I men's basketball team stats from Bart Torvik, including T\-Rank ratings, adjusted efficiency, tempo, four factors and three\-point rates\. Export to CSV, Excel or Google Sheets\.

Summary from the public dataset description.

## NCAA Division I Men's Basketball Advanced Stats 2026–27 / team\_captures

11,315 total rows · 50 sampled · Output revision 31
Published: 2026-12-15T10:00:46.721877Z · Producing pipeline version: 1

[CSV sample](outputs/3c02706620bf/team-captures-b62e049933b3/sample.csv) · [JSON sample](outputs/3c02706620bf/team-captures-b62e049933b3/sample.json) · [Schema](outputs/3c02706620bf/team-captures-b62e049933b3/schema.json)

| team | rank | record | conference | capture\_date | adjusted\_offensive\_efficiency | adjusted\_defensive\_efficiency | source\_url |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Syracuse | 79 | 6\-2 | ACC | 2026\-12\-07 | 112\.68228199473694 | 101\.10515683966443 | [https://barttorvik\.com/2027\_team\_results\.csv](<https://barttorvik.com/2027_team_results.csv>) |
| Central Arkansas | 175 | 2\-3 | UAC | 2026\-11\-21 | 106\.2474821220303 | 107\.98036752839172 | [https://barttorvik\.com/2027\_team\_results\.csv](<https://barttorvik.com/2027_team_results.csv>) |
| Albany | 334 | 4\-5 | AE | 2026\-11\-27 | 98\.77963065652322 | 114\.49907015604342 | [https://barttorvik\.com/2027\_team\_results\.csv](<https://barttorvik.com/2027_team_results.csv>) |
| Miami FL | 7 | 9\-2 | ACC | 2026\-12\-09 | 120\.25131757986486 | 93\.23587995557884 | [https://barttorvik\.com/2027\_team\_results\.csv](<https://barttorvik.com/2027_team_results.csv>) |
| Mississippi | 17 | 6\-1 | SEC | 2026\-11\-30 | 115\.80079203651329 | 93\.90354429267866 | [https://barttorvik\.com/2027\_team\_results\.csv](<https://barttorvik.com/2027_team_results.csv>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| team | text |
| rank | integer |
| record | text |
| conference | text |
| capture\_date | text |
| adjusted\_offensive\_efficiency | double precision |
| adjusted\_defensive\_efficiency | double precision |
| source\_url | text |
| games\_played | integer |
| adjusted\_tempo | double precision |
| barthag | double precision |
| efg\_pct | double precision |
| free\_throw\_rate | double precision |
| three\_point\_pct | double precision |
| three\_point\_rate | double precision |
| offensive\_rebound\_pct | double precision |
| turnover\_pct | double precision |
| def\_efg\_pct | double precision |
| def\_free\_throw\_rate | double precision |
| def\_three\_point\_pct | double precision |
| def\_three\_point\_rate | double precision |
| def\_offensive\_rebound\_pct | double precision |
| def\_turnover\_pct | double precision |
| statistics\_status | text |
| captured\_at | text |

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
