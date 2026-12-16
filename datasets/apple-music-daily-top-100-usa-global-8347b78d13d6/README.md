# Apple Music data: Top 100 USA and Global chart dataset

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Apple Music Top 100 USA and Global chart dataset with chart position, song, artist and Apple Music song ID\. Export to CSV, Excel or Google Sheets\.

[Get the full dataset for free](https://www.jsonify.com/datasets/apple-music-daily-top-100-usa-global-8347b78d13d6?action=get) — CSV or JSON · Email required

- Refresh: daily
- Active pipeline version: 1
- Last published: 2026-12-15T10:01:01.628568Z

## The brief

> I need this data: Apple Music Top 100 USA and Global chart dataset with chart position, song, artist and Apple Music song ID\. Export to CSV, Excel or Google Sheets\.

Summary from the public dataset description.

## Apple Music Daily Top 100 / daily\_charts

5,800 total rows · 50 sampled · Output revision 30
Published: 2026-12-15T10:01:01.628568Z · Producing pipeline version: 1

[CSV sample](outputs/a7335034808b/daily-charts-f8952c615818/sample.csv) · [JSON sample](outputs/a7335034808b/daily-charts-f8952c615818/sample.json) · [Schema](outputs/a7335034808b/daily-charts-f8952c615818/schema.json)

| song\_title | artist | position | chart | chart\_date | apple\_music\_song\_url | apple\_music\_song\_id | snapshot\_key |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Nicole Kidman | ADÉLA | 9 | Global | 2026\-11\-27 | [https://music\.apple\.com/us/song/nicole\-kidman/6792884088](<https://music.apple.com/us/song/nicole-kidman/6792884088>) | 6792884088 | Global:2026\-11\-27:9 |
| Passionfruit | Drake | 75 | USA | 2026\-11\-17 | [https://music\.apple\.com/us/song/passionfruit/1440891494](<https://music.apple.com/us/song/passionfruit/1440891494>) | 1440891494 | USA:2026\-11\-17:75 |
| Shiwaawase | VAUNDY | 100 | Global | 2026\-12\-09 | [https://music\.apple\.com/us/song/shiwaawase/1714599822](<https://music.apple.com/us/song/shiwaawase/1714599822>) | 1714599822 | Global:2026\-12\-09:100 |
| CENTERSTAGE | Don Toliver | 34 | USA | 2026\-12\-15 | [https://music\.apple\.com/us/song/centerstage/6842594051](<https://music.apple.com/us/song/centerstage/6842594051>) | 6842594051 | USA:2026\-12\-15:34 |
| E85 | Don Toliver | 74 | Global | 2026\-11\-26 | [https://music\.apple\.com/us/song/e85/1871258330](<https://music.apple.com/us/song/e85/1871258330>) | 1871258330 | Global:2026\-11\-26:74 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| song\_title | text |
| artist | text |
| position | integer |
| chart | text |
| chart\_date | text |
| apple\_music\_song\_url | text |
| apple\_music\_song\_id | text |
| snapshot\_key | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["charts"]
  n1["collect"]
  n2["validate"]
  n3["daily#95;charts"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

- **charts**: Select Apple's official USA and Global daily Top 100 playlists\.
- **collect**: Read and validate all 100 positions, song titles, artists and song links from each official chart\.
- **validate**: Require both full charts before saving the daily history\.
- **daily\_charts**: Daily Top 100 chart history for USA and Global\. Chart date is the Lisbon observation date\.

## Version history

- 2026-11-17T08:13:56.624892Z: v1: Add daily USA and Global Apple Music Top 100 snapshots with retained chart history\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/apple-music-daily-top-100-usa-global-8347b78d13d6?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
