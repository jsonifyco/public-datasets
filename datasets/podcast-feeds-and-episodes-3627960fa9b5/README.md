# Podcast Feeds and Episodes

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Podcast feeds and episodes collected from directory charts, public search, and RSS feeds, with show and source coverage notes\.

[Get the full dataset for free](https://www.jsonify.com/datasets/podcast-feeds-and-episodes-3627960fa9b5?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-11-10T11:10:10.014193Z

## The brief

> I need this data: Podcast feeds and episodes collected from directory charts, public search, and RSS feeds, with show and source coverage notes\.

Summary from the public dataset description.

## Podseen · podcast &amp; episode sample · one\-off / Episodes

300 total rows · 50 sampled · Output revision 2
Published: 2026-11-10T11:10:10.014193Z · Producing pipeline version: 1

[CSV sample](outputs/62db63a69449/episodes-83f9722d9bb2/sample.csv) · [JSON sample](outputs/62db63a69449/episodes-83f9722d9bb2/sample.json) · [Schema](outputs/62db63a69449/episodes-83f9722d9bb2/schema.json)

| episode\_title | show\_title | chart\_rank | directory\_show\_title | publisher | episode\_publish\_date | episode\_publish\_date\_original | duration\_seconds |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Anthropic S\-1 Shocker, Greatest Business Ever? Google's $500B Wipeout, Midterm Predictions | All\-In with Chamath, Jason, Sacks &amp; Friedberg | 1 | All\-In with Chamath, Jason, Sacks &amp; Friedberg | All\-In Podcast, LLC | 2026\-10\-30T21:44:00\+00:00 | Fri, 30 Oct 2026 21:44:00 \+0000 | 5147 |
| „Don Vito, schick die Kühe\!“ | Baywatch Berlin | 1 | Baywatch Berlin | Klaas Heufer\-Umlauf, Thomas Schmitt, Jakob Lundt &amp; Studio Bummens | 2026\-10\-22T22:01:00\+00:00 | Thu, 22 Oct 2026 22:01:00 \+0000 | 3789 |
| Noah Wyle | Good Hang with Amy Poehler | 6 | Good Hang with Amy Poehler | The Ringer | 2026\-10\-27T10:00:00\+00:00 | Tue, 27 Oct 2026 10:00:00 \-0000 | 4572 |
| EP86 Uma máquina de turcos\. | Vamos Viajar na Maionese | 2 | Vamos Viajar na Maionese | De Hugo van der Ding com Tiago Ribeiro | 2026\-10\-24T23:00:49\+00:00 | Sat, 24 Oct 2026 23:00:49 \+0000 | 3242 |
| 562: Herbstleuchten | Apfelfunk | 4 | Apfelfunk | Malte Kirchner &amp; Jean\-Claude Frick | 2026\-10\-31T23:05:14\+00:00 | Sat, 31 Oct 2026 23:05:14 \+0000 | 9436 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| episode\_title | text |
| show\_title | text |
| chart\_rank | integer |
| directory\_show\_title | text |
| publisher | text |
| episode\_publish\_date | text |
| episode\_publish\_date\_original | text |
| duration\_seconds | integer |
| duration\_original | text |
| episode\_url | text |
| directory\_url | text |
| rss\_feed\_url | text |
| enclosure\_audio\_url | text |
| category | text |
| rss\_categories | text |
| chart\_country | text |
| chart\_appearances | text |
| source | text |
| captured\_at | text |
| episode\_guid | text |
| missing\_fields | text |
| quality\_flags | text |
| show\_id | text |
| episode\_id | text |

## Podseen · podcast &amp; episode sample · one\-off / Show coverage

125 total rows · 50 sampled · Output revision 2
Published: 2026-11-10T11:10:10.014193Z · Producing pipeline version: 1

[CSV sample](outputs/62db63a69449/show-coverage-2de3289619f3/sample.csv) · [JSON sample](outputs/62db63a69449/show-coverage-2de3289619f3/sample.json) · [Schema](outputs/62db63a69449/show-coverage-2de3289619f3/schema.json)

| show\_title | episode\_rows\_available | directory\_url | rss\_feed\_url | episode\_rows\_selected | status | source | captured\_at |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Baywatch Berlin | 3 | [https://podcasts\.apple\.com/de/podcast/baywatch\-berlin/id1488376434?uo=4](<https://podcasts.apple.com/de/podcast/baywatch-berlin/id1488376434?uo=4>) | [https://baywatch\-berlin\.podigee\.io/feed/mp3](<https://baywatch-berlin.podigee.io/feed/mp3>) | 3 | readable | Apple Podcasts | 2026\-11\-10T11:07:17\+00:00 |
| On with Kara Swisher | 3 | [https://podcasts\.apple\.com/us/podcast/on\-with\-kara\-swisher/id1643307527?uo=4](<https://podcasts.apple.com/us/podcast/on-with-kara-swisher/id1643307527?uo=4>) | [https://feeds\.megaphone\.fm/VMP1684715893](<https://feeds.megaphone.fm/VMP1684715893>) | 3 | readable | Apple Podcasts | 2026\-11\-10T11:08:52\+00:00 |
| Lex Fridman Podcast | 3 | [https://podcasts\.apple\.com/pt/podcast/lex\-fridman\-podcast/id1434243584?uo=4](<https://podcasts.apple.com/pt/podcast/lex-fridman-podcast/id1434243584?uo=4>) | [https://lexfridman\.com/feed/podcast/](<https://lexfridman.com/feed/podcast/>) | 3 | readable | Apple Podcasts | 2026\-11\-10T11:08:57\+00:00 |
| The Cal Newport Show | 3 | [https://podcasts\.apple\.com/us/podcast/the\-cal\-newport\-show/id1515786216?uo=4](<https://podcasts.apple.com/us/podcast/the-cal-newport-show/id1515786216?uo=4>) | [https://rss\.pdrl\.fm/2d4b16/feeds\.simplecast\.com/\_IjaDYAj](<https://rss.pdrl.fm/2d4b16/feeds.simplecast.com/_IjaDYAj>) | 0 | Readable; not selected after sample target reached | Apple Podcasts | 2026\-11\-10T11:09:44\+00:00 |
| Kaulitz Hills \- Senf aus Hollywood | 3 | [https://podcasts\.apple\.com/de/podcast/kaulitz\-hills\-senf\-aus\-hollywood/id1694338196?uo=4](<https://podcasts.apple.com/de/podcast/kaulitz-hills-senf-aus-hollywood/id1694338196?uo=4>) | [https://feeds\.megaphone\.fm/GLT9787442816](<https://feeds.megaphone.fm/GLT9787442816>) | 3 | readable | Apple Podcasts | 2026\-11\-10T11:07:52\+00:00 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| show\_title | text |
| episode\_rows\_available | integer |
| directory\_url | text |
| rss\_feed\_url | text |
| episode\_rows\_selected | integer |
| status | text |
| source | text |
| captured\_at | text |

## Podseen · podcast &amp; episode sample · one\-off / Source coverage

21 total rows · 10 sampled · Output revision 2
Published: 2026-11-10T11:10:10.014193Z · Producing pipeline version: 1

[CSV sample](outputs/62db63a69449/source-coverage-0b86491b4fd7/sample.csv) · [JSON sample](outputs/62db63a69449/source-coverage-0b86491b4fd7/sample.json) · [Schema](outputs/62db63a69449/source-coverage-0b86491b4fd7/schema.json)

| category | chart\_country | status | source | url | shows\_read | notes | captured\_at |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Top Podcasts | PT | Unavailable | Spotify Charts | [https://podcastcharts\.byspotify\.com/pt/top\-podcasts](<https://podcastcharts.byspotify.com/pt/top-podcasts>) | 0 | Public chart could not be read; no ranks supplied\. primitive\_http\_error | 2026\-11\-10T11:07:12\+00:00 |
| Comedy | US | Readable | Apple Podcasts | [https://itunes\.apple\.com/us/rss/toppodcasts/limit=12/genre=1303/json](<https://itunes.apple.com/us/rss/toppodcasts/limit=12/genre=1303/json>) | 12 | Category chart ranks refer to this chart snapshot, not overall chart rank\. | 2026\-11\-10T11:07:10\+00:00 |
| Society &amp; Culture | US | Readable | Apple Podcasts | [https://itunes\.apple\.com/us/rss/toppodcasts/limit=12/genre=1324/json](<https://itunes.apple.com/us/rss/toppodcasts/limit=12/genre=1324/json>) | 12 | Category chart ranks refer to this chart snapshot, not overall chart rank\. | 2026\-11\-10T11:07:10\+00:00 |
| Comedy | DE | Readable | Apple Podcasts | [https://itunes\.apple\.com/de/rss/toppodcasts/limit=12/genre=1303/json](<https://itunes.apple.com/de/rss/toppodcasts/limit=12/genre=1303/json>) | 12 | Category chart ranks refer to this chart snapshot, not overall chart rank\. | 2026\-11\-10T11:07:11\+00:00 |
| Comedy | PT | Readable | Apple Podcasts | [https://itunes\.apple\.com/pt/rss/toppodcasts/limit=12/genre=1303/json](<https://itunes.apple.com/pt/rss/toppodcasts/limit=12/genre=1303/json>) | 12 | Category chart ranks refer to this chart snapshot, not overall chart rank\. | 2026\-11\-10T11:07:11\+00:00 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| category | text |
| chart\_country | text |
| status | text |
| source | text |
| url | text |
| shows\_read | integer |
| notes | text |
| captured\_at | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["plan#95;directories"]
  n1["read#95;directories"]
  n2["plan#95;lookups"]
  n3["lookup#95;feeds"]
  n4["plan#95;feeds"]
  n5["read#95;rss"]
  n6["assemble#95;sample"]
  n7["table#95;routes"]
  n8["Episodes"]
  n9["Show coverage"]
  n10["Source coverage"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n6 --> n7
  n7 --> n8
  n7 --> n9
  n7 --> n10
```

- **plan\_directories**: Prepare Apple category charts in five countries, Spotify country charts, and Podcast Index public science search\.
- **read\_directories**: Read live directory results and preserve source\-specific chart ranks or explicit unavailable\-source status\.
- **plan\_lookups**: Keep chart evidence and choose a balanced set of unique shows for RSS address lookup\.
- **lookup\_feeds**: Resolve public Apple show identities to their RSS feeds in bounded lookup batches\.
- **plan\_feeds**: Merge exact feed identities and attach corroborated Spotify chart observations without duplicating episodes\.
- **read\_rss**: Read the latest three distinct RSS episodes per show, retaining missing\-field flags and unreadable\-feed coverage\.
- **assemble\_sample**: Select the bounded episode sample and publish it alongside complete show and source coverage notes\.
- **table\_routes**: Send episodes, show coverage and source coverage to their existing workbook worksheets\.
- **Episodes**: Latest podcast episode sample with all accepted fields\.
- **Show coverage**: Attempted shows, unreadable feeds and sample selection counts\.
- **Source coverage**: Attempted directory charts and public search coverage\.

## Version history

- 2026-11-10T11:06:58.431182Z: v1: Saved a private one\-off collector that re\-reads the podcast directories and RSS feeds and writes the existing episode and coverage worksheets\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/podcast-feeds-and-episodes-3627960fa9b5?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
