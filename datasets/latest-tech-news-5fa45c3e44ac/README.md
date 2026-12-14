# Latest Technology News

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Technology news dataset with story headlines, publication times, publisher names, and direct links\.

[Get the full dataset for free](https://www.jsonify.com/datasets/latest-tech-news-5fa45c3e44ac?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-12-13T19:20:26.866480Z

## The brief

> I need this data: Technology news dataset with story headlines, publication times, publisher names, and direct links\.

Summary from the public dataset description.

## Latest Tech News / stories

10 total rows · 10 sampled · Output revision 1
Published: 2026-12-13T19:20:26.866480Z · Producing pipeline version: 1

[CSV sample](outputs/2718590d241b/stories-ccc5ed3d0215/sample.csv) · [JSON sample](outputs/2718590d241b/stories-ccc5ed3d0215/sample.json) · [Schema](outputs/2718590d241b/stories-ccc5ed3d0215/schema.json)

| headline | publisher | published\_at | url |
| --- | --- | --- | --- |
| Nintendo’s Switch 2 Sports Resort bundle is $30 off for the holidays | The Verge | 2026\-12\-13T15:34:23\+00:00 | [https://www\.theverge\.com/gadgets/1051710/nintendo\-switch\-2\-sports\-resort\-bundle\-holiday\-game\-sale\-2026](<https://www.theverge.com/gadgets/1051710/nintendo-switch-2-sports-resort-bundle-holiday-game-sale-2026>) |
| Researchers derailed AI cyberattacks with video games | The Verge | 2026\-12\-12T19:13:02\+00:00 | [https://www\.theverge\.com/ai\-artificial\-intelligence/1055420/researchers\-derailed\-ai\-cyberattacks\-with\-video\-games](<https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games>) |
| OpenAI’s new water and power numbers are missing the big picture | The Verge | 2026\-12\-12T17:24:57\+00:00 | [https://www\.theverge\.com/report/1055225/openai\-chatgpt\-water\-electricity\-disclosures](<https://www.theverge.com/report/1055225/openai-chatgpt-water-electricity-disclosures>) |
| Ledger tells Taproot users to move funds | The Verge | 2026\-12\-12T17:20:14\+00:00 | [https://www\.theverge\.com/tech/1055404/ledger\-tells\-taproot\-users\-to\-move\-funds](<https://www.theverge.com/tech/1055404/ledger-tells-taproot-users-to-move-funds>) |
| Sega wants players to vote on what franchise to bring back in 2027 | The Verge | 2026\-12\-13T15:28:44\+00:00 | [https://www\.theverge\.com/games/1055481/sega\-wants\-players\-to\-vote\-on\-what\-franchise\-to\-bring\-back\-in\-2027](<https://www.theverge.com/games/1055481/sega-wants-players-to-vote-on-what-franchise-to-bring-back-in-2027>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| headline | text |
| publisher | text |
| published\_at | text |
| url | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["publishers"]
  n1["feed#95;stories"]
  n2["newest#95;stories"]
  n3["stories"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

- **publishers**: Use only the official feeds from The Verge and Ars Technica\.
- **feed\_stories**: Read each publisher’s feed and keep dated stories tagged with technology or related topics\.
- **newest\_stories**: Combine the feeds, remove repeated links, and keep the ten newest stories by publication time\.
- **stories**: The ten newest technology stories across the two publisher feeds\.

## Version history

- 2026-12-13T19:20:07.021383Z: v1: Added a combined view of the ten newest technology stories from The Verge and Ars Technica\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/latest-tech-news-5fa45c3e44ac?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
