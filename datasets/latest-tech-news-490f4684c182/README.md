# Latest Tech News

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Latest Tech News lists stories attributed to The Verge and Ars Technica, with titles, publishers, publication times, ranks, and URLs\.

[Get the full dataset for free](https://www.jsonify.com/datasets/latest-tech-news-490f4684c182?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-12-13T18:12:12.489096Z

## The brief

> I need this data: Latest Tech News lists stories attributed to The Verge and Ars Technica, with titles, publishers, publication times, ranks, and URLs\.

Summary from the public dataset description.

## Latest Tech News / Stories

10 total rows · 10 sampled · Output revision 1
Published: 2026-12-13T18:12:12.489096Z · Producing pipeline version: 1

[CSV sample](outputs/c4d31f5aead1/stories-6d09cf574882/sample.csv) · [JSON sample](outputs/c4d31f5aead1/stories-6d09cf574882/sample.json) · [Schema](outputs/c4d31f5aead1/stories-6d09cf574882/schema.json)

| title | publisher | rank | published\_at | url |
| --- | --- | --- | --- | --- |
| Dune vs\. Avengers is a fight for the soul of blockbuster movies | The Verge | 6 | 2026\-12\-13T13:00:00\+00:00 | [https://www\.theverge\.com/column/1054706/dune\-iii\-avengers\-doomsday\-blockbuster\-opening\-weekend](<https://www.theverge.com/column/1054706/dune-iii-avengers-doomsday-blockbuster-opening-weekend>) |
| Why I’m returning the hottest cameras of the year | The Verge | 5 | 2026\-12\-13T14:00:00\+00:00 | [https://www\.theverge\.com/tech/1055366/dji\-osmo\-pocket\-4p\-vs\-insta360\-luna\-ultra\-neither\-wins](<https://www.theverge.com/tech/1055366/dji-osmo-pocket-4p-vs-insta360-luna-ultra-neither-wins>) |
| Boox’s Picco takes the tiny e\-reader crown | The Verge | 4 | 2026\-12\-13T15:00:00\+00:00 | [https://www\.theverge\.com/tech/1051683/boox\-picco\-e\-ink\-reader\-crosspoint\-reader\-epub\-ebook\-hands\-on](<https://www.theverge.com/tech/1051683/boox-picco-e-ink-reader-crosspoint-reader-epub-ebook-hands-on>) |
| I tested a bunch of Switch 2 screen protectors, and these are the best | The Verge | 9 | 2026\-12\-12T18:00:00\+00:00 | [https://www\.theverge\.com/reviews/694948/best\-switch\-2\-glass\-screen\-protector\-glossy\-matte](<https://www.theverge.com/reviews/694948/best-switch-2-glass-screen-protector-glossy-matte>) |
| Nintendo’s Switch 2 Sports Resort bundle is $30 off for the holidays | The Verge | 1 | 2026\-12\-13T15:34:23\+00:00 | [https://www\.theverge\.com/gadgets/1051710/nintendo\-switch\-2\-sports\-resort\-bundle\-holiday\-game\-sale\-2026](<https://www.theverge.com/gadgets/1051710/nintendo-switch-2-sports-resort-bundle-holiday-game-sale-2026>) |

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
  n0["publishers"]
  n1["read#95;feed"]
  n2["top#95;stories"]
  n3["Stories"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

- **publishers**: Select the official syndication feeds for The Verge and Ars Technica\.
- **read\_feed**: Read each publisher’s live feed and use original publication times, not update times\.
- **top\_stories**: Combine both feeds, remove duplicate story links, and rank the ten newest stories by publication time\.
- **Stories**: The latest ten distinct stories across both publishers’ feeds, ranked newest first\.

## Version history

- 2026-12-13T18:11:52.596359Z: v1: Added a combined list of the ten newest stories from The Verge and Ars Technica\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/latest-tech-news-490f4684c182?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
