# Hacker News AI Story Tags

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

A Hacker News stories dataset with story details and AI or Not AI tags based on each story’s title, URL, and post text\. The published dataset contains 30 rows\.

[Get the full dataset for free](https://www.jsonify.com/datasets/hacker-news-ai-067aaaf184ae?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 5
- Last published: 2026-11-09T09:11:23.908539Z

## The brief

> make a pipeline that reads hackernews and tags each story whether it's ai or not\.

Original request to Jason.

## Hacker News AI Story Tags / stories

30 total rows · 10 sampled · Output revision 211
Published: 2026-11-09T09:11:23.908539Z · Producing pipeline version: 5

[CSV sample](outputs/e4bf8da6eaee/stories-ccc5ed3d0215/sample.csv) · [JSON sample](outputs/e4bf8da6eaee/stories-ccc5ed3d0215/sample.json) · [Schema](outputs/e4bf8da6eaee/stories-ccc5ed3d0215/schema.json)

| title | score | rank | author | url | collected\_at | comment\_count | feed |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Quasi\-Logarithmic Kitchen Timer | 20 | 12 | surprisetalk | [https://blog\.coredump\.cx/p/quasi\-logarithmic\-kitchen\-timer](<https://blog.coredump.cx/p/quasi-logarithmic-kitchen-timer>) | 2026\-11\-09T09:08:51\.263608\+00:00 | 3 | top |
| The Qlobe: Rotating Quine \(2010\) | 25 | 19 | niceguitars | [http://mamememo\.blogspot\.com/2010/09/qlobe\.html](<http://mamememo.blogspot.com/2010/09/qlobe.html>) | 2026\-11\-09T09:09:42\.294040\+00:00 | 0 | top |
| Outlook\.com is rejecting email from domains without DMARC | 391 | 7 | xmddmx | [https://mailroute\.net/blog/outlook\-rejecting\-email\-without\-dmarc](<https://mailroute.net/blog/outlook-rejecting-email-without-dmarc>) | 2026\-11\-09T09:08:18\.642752\+00:00 | 278 | top |
| Ur\-Nammu Founder of the Sumerian Renaissance | 23 | 13 | Bluestein | [https://www\.worldhistory\.org/Ur\-Nammu/](<https://www.worldhistory.org/Ur-Nammu/>) | 2026\-11\-09T09:09:22\.237786\+00:00 | 0 | top |
| The Web Is More Than Enough, by Paul Ford | 135 | 27 | edward | [https://ftrain\.com/aboard\-the\-web\-is\-more\-than\-enough](<https://ftrain.com/aboard-the-web-is-more-than-enough>) | 2026\-11\-09T09:10:55\.889881\+00:00 | 80 | top |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| score | integer |
| rank | integer |
| author | text |
| url | text |
| collected\_at | text |
| comment\_count | integer |
| feed | text |
| hn\_url | text |
| is\_ai | boolean |
| published\_at | text |
| story\_id | jsonb |

## How the pipeline works

```mermaid
flowchart LR
  n0["read#95;feed"]
  n1["read#95;story"]
  n2["tag#95;ai"]
  n3["validate"]
  n4["stories"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
  n3 --> n4
```

- **read\_feed**: Read a fresh ranked snapshot of the selected Hacker News feed\.
- **read\_story**: Read each story's title, URL, post text, score, author and comment count from Hacker News\.
- **tag\_ai**: Tag each story AI or not AI using its Hacker News title, URL and post text\.
- **validate**: Check story identities and tags, then preserve the source feed ranking in the saved snapshot\.
- **stories**: Latest Hacker News stories with AI tags and source links\.

## Version history

- 2026-10-12T18:17:39.593635Z: v1: Added Hacker News story collection with AI/Not AI tags, uncertainty flags, story links and live engagement details\.
- 2026-10-13T11:39:47.049116Z: v2: Removed ai\_tag, text, classification\_basis and needs\_review\. is\_ai is now the first column and title the second\.
- 2026-10-16T20:05:12.946828Z: v3: Correct AI tagging for discoveries made using AI models, including Claude research in non\-AI disciplines\. Keep the existing metadata\-only scope and saved columns\.
- 2026-10-16T22:06:11.875731Z: v4: Improved AI tagging for agent harnesses and token\-efficiency infrastructure while distinguishing unrelated uses such as Token Ring networking\.
- 2026-10-17T10:08:11.370834Z: v5: Correct Ultramarine 1 Flash's AI tag when its model name appears with its maker's product or technical\-report URL\. Keep the metadata\-only classification scope and other behavior unchanged\.

## Recorded repairs

- 2026-10-17T03:07:22.757514Z: repair failed

[Get the full dataset for free](https://www.jsonify.com/datasets/hacker-news-ai-067aaaf184ae?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
