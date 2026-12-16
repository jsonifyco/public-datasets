# Latest Tech News from The Verge and Ars Technica

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Latest Tech News lists headlines, publishers, publication times, and article links from The Verge and Ars Technica\.

[Get the full dataset for free](https://www.jsonify.com/datasets/latest-tech-news-424d1edfe39a?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-12-13T20:21:55.524993Z

## The brief

> I need this data: Latest Tech News lists headlines, publishers, publication times, and article links from The Verge and Ars Technica\.

Summary from the public dataset description.

## Latest Tech News / stories

10 total rows · 10 sampled · Output revision 1
Published: 2026-12-13T20:21:55.524993Z · Producing pipeline version: 1

[CSV sample](outputs/fb67733ab439/stories-ccc5ed3d0215/sample.csv) · [JSON sample](outputs/fb67733ab439/stories-ccc5ed3d0215/sample.json) · [Schema](outputs/fb67733ab439/stories-ccc5ed3d0215/schema.json)

| Headline | Publisher | URL | Published \(UTC\) |
| --- | --- | --- | --- |
| I tested a bunch of Switch 2 screen protectors, and these are the best | The Verge | [https://www\.theverge\.com/reviews/694948/best\-switch\-2\-glass\-screen\-protector\-glossy\-matte](<https://www.theverge.com/reviews/694948/best-switch-2-glass-screen-protector-glossy-matte>) | 2026\-12\-12T18:00:00\.000000Z |
| Researchers derailed AI cyberattacks with video games | The Verge | [https://www\.theverge\.com/ai\-artificial\-intelligence/1055420/researchers\-derailed\-ai\-cyberattacks\-with\-video\-games](<https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games>) | 2026\-12\-12T19:13:02\.000000Z |
| El Niños can trigger disease outbreaks\. Can surveillance get ahead of it? | Ars Technica | [https://arstechnica\.com/science/2026/12/el\-ninos\-can\-trigger\-disease\-outbreaks\-can\-surveillance\-get\-ahead\-of\-it/](<https://arstechnica.com/science/2026/12/el-ninos-can-trigger-disease-outbreaks-can-surveillance-get-ahead-of-it/>) | 2026\-12\-13T12:05:14\.000000Z |
| Dune vs\. Avengers is a fight for the soul of blockbuster movies | The Verge | [https://www\.theverge\.com/column/1054706/dune\-iii\-avengers\-doomsday\-blockbuster\-opening\-weekend](<https://www.theverge.com/column/1054706/dune-iii-avengers-doomsday-blockbuster-opening-weekend>) | 2026\-12\-13T13:00:00\.000000Z |
| Why I’m returning the hottest cameras of the year | The Verge | [https://www\.theverge\.com/tech/1055366/dji\-osmo\-pocket\-4p\-vs\-insta360\-luna\-ultra\-neither\-wins](<https://www.theverge.com/tech/1055366/dji-osmo-pocket-4p-vs-insta360-luna-ultra-neither-wins>) | 2026\-12\-13T14:00:00\.000000Z |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| Headline | text |
| Publisher | text |
| URL | text |
| Published \(UTC\) | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["publishers"]
  n1["read#95;feed"]
  n2["latest#95;ten"]
  n3["stories"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

- **publishers**: Select the official feeds from The Verge and Ars Technica\.
- **read\_feed**: Read each publisher’s feed and capture the headline, article link, and original publication time\.
- **latest\_ten**: Rank stories from both publishers by original publication time and keep the ten newest distinct articles\.
- **stories**: Ten stories across both publishers, newest first\.

## Version history

- 2026-12-13T20:21:34.795100Z: v1: Added a combined list of the ten newest stories from The Verge and Ars Technica\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/latest-tech-news-424d1edfe39a?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
