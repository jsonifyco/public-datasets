# Latest Tech News from The Verge and Ars Technica

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Technology news stories from The Verge and Ars Technica, with titles, publishers, publication times, URLs, and ranks\.

[Get the full dataset for free](https://www.jsonify.com/datasets/latest-tech-news-c2b555550b58?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-12-13T19:51:27.375659Z

## The brief

> I need this data: Technology news stories from The Verge and Ars Technica, with titles, publishers, publication times, URLs, and ranks\.

Summary from the public dataset description.

## Latest Tech News / stories

10 total rows · 10 sampled · Output revision 1
Published: 2026-12-13T19:51:27.375659Z · Producing pipeline version: 1

[CSV sample](outputs/ac5bf3a14b0c/stories-ccc5ed3d0215/sample.csv) · [JSON sample](outputs/ac5bf3a14b0c/stories-ccc5ed3d0215/sample.json) · [Schema](outputs/ac5bf3a14b0c/stories-ccc5ed3d0215/schema.json)

| title | publisher | rank | published\_at | url |
| --- | --- | --- | --- | --- |
| Justice made more music for GTA VI than the rest of their albums combined | The Verge | 1 | 2026\-12\-13T19:43:13Z | [https://www\.theverge\.com/entertainment/1055558/justice\-gta\-vi\-bbc\-interview](<https://www.theverge.com/entertainment/1055558/justice-gta-vi-bbc-interview>) |
| Nintendo’s Switch 2 Sports Resort bundle is $30 off for the holidays | The Verge | 2 | 2026\-12\-13T15:34:23Z | [https://www\.theverge\.com/gadgets/1051710/nintendo\-switch\-2\-sports\-resort\-bundle\-holiday\-game\-sale\-2026](<https://www.theverge.com/gadgets/1051710/nintendo-switch-2-sports-resort-bundle-holiday-game-sale-2026>) |
| My favorite albums of 2026 | The Verge | 3 | 2026\-12\-13T15:30:00Z | [https://www\.theverge\.com/entertainment/1055235/best\-albums\-of\-2026](<https://www.theverge.com/entertainment/1055235/best-albums-of-2026>) |
| Sega wants players to vote on what franchise to bring back in 2027 | The Verge | 4 | 2026\-12\-13T15:28:44Z | [https://www\.theverge\.com/games/1055481/sega\-wants\-players\-to\-vote\-on\-what\-franchise\-to\-bring\-back\-in\-2027](<https://www.theverge.com/games/1055481/sega-wants-players-to-vote-on-what-franchise-to-bring-back-in-2027>) |
| Boox’s Picco takes the tiny e\-reader crown | The Verge | 5 | 2026\-12\-13T15:00:00Z | [https://www\.theverge\.com/tech/1051683/boox\-picco\-e\-ink\-reader\-crosspoint\-reader\-epub\-ebook\-hands\-on](<https://www.theverge.com/tech/1051683/boox-picco-e-ink-reader-crosspoint-reader-epub-ebook-hands-on>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| publisher | text |
| rank | integer |
| published\_at | text |
| url | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["read#95;feeds"]
  n1["rank#95;stories"]
  n2["stories"]
  n0 --> n1
  n1 --> n2
```

- **read\_feeds**: Read the official feeds from The Verge and Ars Technica and record each story's headline, link, and publication time\.
- **rank\_stories**: Combine both feeds, remove repeat links, and keep the ten stories with the newest publication times\.
- **stories**: The ten newest distinct stories across both feeds, in publication order from newest to oldest\.

## Version history

- 2026-12-13T19:51:03.134683Z: v1: Adds a pipeline that combines the two official feeds and saves the ten newest stories\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/latest-tech-news-c2b555550b58?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
