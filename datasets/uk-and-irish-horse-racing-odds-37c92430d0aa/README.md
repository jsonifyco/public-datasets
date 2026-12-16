# UK and Irish Horse Racing Odds

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

UK and Irish horse racing odds data\. The published dataset contains 41,272 rows across all published tables\. The odds table contains 41,272 rows, with fields for races, runners, bookmakers, prices and collection times\.

[Get the full dataset for free](https://www.jsonify.com/datasets/uk-and-irish-horse-racing-odds-37c92430d0aa?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 3
- Last published: 2026-11-09T13:21:36.157670Z

## The brief

> I need this data: UK and Irish horse racing odds data\. The published dataset contains 41,272 rows across all published tables\. The odds table contains 41,272 rows, with fields for races, runners, bookmakers, prices and collection times\.

Summary from the public dataset description.

## UK and Irish horse racing odds / odds

41,272 total rows · 50 sampled · Output revision 36
Published: 2026-11-09T13:21:36.157670Z · Producing pipeline version: 3

[CSV sample](outputs/eb5416d66779/odds-1fd5faa9b5cf/sample.csv) · [JSON sample](outputs/eb5416d66779/odds-1fd5faa9b5cf/sample.json) · [Schema](outputs/eb5416d66779/odds-1fd5faa9b5cf/schema.json)

| runner\_name | race\_name | course | race\_date | bookmaker | win\_odds\_decimal | win\_odds\_fractional | race\_time |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Ceinture DOrion | All\-Weather Championship Is Back Handicap | Southwell | 2026\-11\-07 | Coral | 9\.5 | 17/2 | 14:05 |
| Tigress Lilly | Graeme Todd Memorial Handicap Hurdle \(Div 1\) | Kelso | 2026\-11\-07 | Sky Bet | 5 | 4/1 | 12:55 |
| Jaminska | Oddschecker Free Bets Handicap Hurdle | Sandown | 2026\-11\-08 | Bet365 | 3\.75 | 11/4 | 14:15 |
| Sahm Naif | Midnite Built Different\. Handicap | Southwell | 2026\-11\-07 | Bet365 | 8 | 7/1 | 18:00 |
| Flash Harry | Virgin Bet Daily Extra Places Handicap | Doncaster | 2026\-11\-07 | William Hill | 6\.5 | 11/2 | 15:55 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| runner\_name | text |
| race\_name | text |
| course | text |
| race\_date | text |
| bookmaker | text |
| win\_odds\_decimal | text |
| win\_odds\_fractional | text |
| race\_time | text |
| country | text |
| runner\_number | text |
| each\_way\_terms | text |
| jockey | text |
| trainer | text |
| collected\_at | text |
| phase\_basis | text |
| price\_phase | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["discover#95;races"]
  n1["collect#95;odds"]
  n2["odds"]
  n0 --> n1
  n1 --> n2
```

- **discover\_races**: Find every UK and Irish race listed for today on Oddschecker\.
- **collect\_odds**: Read the eight named bookmakers' displayed win prices and match each runner to its racecard details\.
- **odds**: Displayed bookmaker win odds via Oddschecker\. Past races retain last displayed prices and are not live offers\. Blank odds mean no numeric price shown\.

## Version history

- 2026-11-06T18:44:18.991626Z: v1: Added daily UK and Irish runner odds across the eight requested sportsbooks using Oddschecker fallback, with jockey, trainer, each\-way terms and timestamped history\.
- 2026-11-06T20:20:21.089750Z: v2: Added explicit price\-phase flags and hourly collection within the racing day\. Manual after\-hours snapshots remain available without changing scheduled defaults\.
- 2026-11-07T09:18:49.254691Z: v3: Repeated links to the same race no longer stop the odds update\. Conflicting race details still stop collection for checking\.

## Recorded repairs

- 2026-11-07T09:16:28.327425Z: no change
- 2026-11-07T09:18:58.521830Z: repaired

[Get the full dataset for free](https://www.jsonify.com/datasets/uk-and-irish-horse-racing-odds-37c92430d0aa?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
