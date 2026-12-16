# Podcast Data: US Podcast Database \(Apple, Spotify, YouTube\)

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Podcast chart data from Apple Podcasts, Spotify and YouTube, with rankings, publishers, categories, latest episode dates and episode counts where available\.

[Get the full dataset for free](https://www.jsonify.com/datasets/us-podcast-chart-rankings-cb21e3d37859?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 1
- Last published: 2026-12-14T09:24:30.142260Z

## The brief

> I need this data: Podcast chart data from Apple Podcasts, Spotify and YouTube, with rankings, publishers, categories, latest episode dates and episode counts where available\.

Summary from the public dataset description.

## US Podcast Chart Ranking History / rankings

1,600 total rows · 50 sampled · Output revision 4
Published: 2026-12-14T09:24:30.142260Z · Producing pipeline version: 1

[CSV sample](outputs/38759da90c69/rankings-2b6d9737bd5e/sample.csv) · [JSON sample](outputs/38759da90c69/rankings-2b6d9737bd5e/sample.json) · [Schema](outputs/38759da90c69/rankings-2b6d9737bd5e/schema.json)

| show\_name | publisher | rank | chart\_name | platform | primary\_category | snapshot\_date | show\_url |
| --- | --- | --- | --- | --- | --- | --- | --- |
| True Crime Stories | None | 188 | Top Podcasts \(US\) | Spotify | None | 2026\-12\-14 | [https://open\.spotify\.com/show/48GaWhr2cdtOGjF3dF9rLy](<https://open.spotify.com/show/48GaWhr2cdtOGjF3dF9rLy>) |
| The Matt Walsh Show | None | 74 | Top Podcasts \(US\) | Spotify | None | 2026\-11\-30 | [https://open\.spotify\.com/show/1LeIhhawEPWj4uVLQV8Lkd](<https://open.spotify.com/show/1LeIhhawEPWj4uVLQV8Lkd>) |
| Two Hot Takes | None | 26 | Top Podcasts \(US\) | Spotify | None | 2026\-12\-07 | [https://open\.spotify\.com/show/6kCMPmQxqL1gO0DNtqeyQl](<https://open.spotify.com/show/6kCMPmQxqL1gO0DNtqeyQl>) |
| Distractible | None | 90 | Weekly Top Podcast Shows \(US\) | YouTube | Comedy | 2026\-11\-30 | [https://www\.youtube\.com/playlist?list=PL7YfWEKY1QVXBZphAEoyjJINL3PD62l1O](<https://www.youtube.com/playlist?list=PL7YfWEKY1QVXBZphAEoyjJINL3PD62l1O>) |
| Funky Friday Podcast | None | 82 | Weekly Top Podcast Shows \(US\) | YouTube | Society And Culture | 2026\-11\-30 | [https://www\.youtube\.com/playlist?list=PLl\-wWhrpf9oZK7V\_1VmyGZUqEEq6582SJ](<https://www.youtube.com/playlist?list=PLl-wWhrpf9oZK7V_1VmyGZUqEEq6582SJ>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| show\_name | text |
| publisher | text |
| rank | integer |
| chart\_name | text |
| platform | text |
| primary\_category | text |
| snapshot\_date | text |
| show\_url | text |
| source\_url | text |
| episode\_count | integer |
| latest\_episode\_date | text |
| first\_seen\_date | text |
| rss\_feed\_url | text |
| show\_id\_on\_platform | text |
| source\_name | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["snapshot"]
  n1["charts"]
  n2["prepare"]
  n3["rss"]
  n4["validate"]
  n5["rankings"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
```

- **snapshot**: Set the UTC snapshot date and reserve at most 400 rows against the monthly 50,000\-row ceiling\.
- **charts**: Read the Apple US top 100, Spotify US top 200 and YouTube US weekly top 100\. Block YouTube API paths and read the public chart page\.
- **prepare**: Count unreadable and duplicate chart items, keep required source identities, and remove personal publisher names\.
- **rss**: Find identity\-confirmed Apple show pages, read their public RSS links, and save only latest episode date and the count of episodes present in the feed\. Unreadable enrichment stays empty and is counted\.
- **validate**: Verify unique snapshot keys and required fields, count RSS successes and skipped enrichment, and emit the exact requested table\.
- **rankings**: US podcast platform chart positions by UTC observation date, retaining historical snapshots\.

## Version history

- 2026-11-26T11:56:53.103400Z: v1: Adds US podcast ranking history across Apple, Spotify and YouTube with optional public RSS details and duplicate\-safe snapshots\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/us-podcast-chart-rankings-cb21e3d37859?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
