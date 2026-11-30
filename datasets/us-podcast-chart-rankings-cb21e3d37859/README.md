# Podcast Data: US Podcast Database \(Apple, Spotify, YouTube\)

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Podcast chart data from Apple Podcasts, Spotify and YouTube, with rankings, publishers, categories, latest episode dates and episode counts where available\.

[Get the full dataset for free](https://www.jsonify.com/datasets/us-podcast-chart-rankings-cb21e3d37859?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 1
- Last published: 2026-11-30T09:37:25.862509Z

## The brief

> I need this data: Podcast chart data from Apple Podcasts, Spotify and YouTube, with rankings, publishers, categories, latest episode dates and episode counts where available\.

Summary from the public dataset description.

## US Podcast Chart Ranking History / rankings

800 total rows · 50 sampled · Output revision 2
Published: 2026-11-30T09:37:25.862509Z · Producing pipeline version: 1

[CSV sample](outputs/38759da90c69/rankings-2b6d9737bd5e/sample.csv) · [JSON sample](outputs/38759da90c69/rankings-2b6d9737bd5e/sample.json) · [Schema](outputs/38759da90c69/rankings-2b6d9737bd5e/schema.json)

| chart\_name | episode\_count | first\_seen\_date | latest\_episode\_date | platform | primary\_category | publisher | rank |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Top Podcasts \(US\) | None | 2026\-11\-26 | None | Spotify | None | None | 74 |
| Weekly Top Podcast Shows \(US\) | None | 2026\-11\-26 | None | YouTube | Comedy | None | 90 |
| Weekly Top Podcast Shows \(US\) | None | 2026\-11\-26 | None | YouTube | Society And Culture | None | 82 |
| Top Shows \(US\) | 5 | 2026\-11\-26 | 2026\-11\-24 | Apple Podcasts | Society &amp; Culture | New York Times Opinion | 44 |
| Top Podcasts \(US\) | 303 | 2026\-11\-26 | 2026\-11\-28 | Spotify | None | None | 170 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| chart\_name | text |
| episode\_count | integer |
| first\_seen\_date | text |
| latest\_episode\_date | text |
| platform | text |
| primary\_category | text |
| publisher | text |
| rank | integer |
| rss\_feed\_url | text |
| show\_id\_on\_platform | text |
| show\_name | text |
| show\_url | text |
| snapshot\_date | text |
| source\_name | text |
| source\_url | text |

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
