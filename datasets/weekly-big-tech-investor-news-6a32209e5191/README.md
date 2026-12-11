# Big Tech Investor News

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Big Tech investor news for Apple, Microsoft, NVIDIA, Alphabet, Amazon and Meta, with headlines, publication dates, summaries and article links\.

[Get the full dataset for free](https://www.jsonify.com/datasets/weekly-big-tech-investor-news-6a32209e5191?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 3
- Last published: 2026-12-07T09:17:39.648824Z

## The brief

> I need this data: Big Tech investor news for Apple, Microsoft, NVIDIA, Alphabet, Amazon and Meta, with headlines, publication dates, summaries and article links\.

Summary from the public dataset description.

## Big Tech Investor News / news

34 total rows · 10 sampled · Output revision 4
Published: 2026-12-07T09:17:39.648824Z · Producing pipeline version: 3

[CSV sample](outputs/aa9794431783/news-19fba0e995b9/sample.csv) · [JSON sample](outputs/aa9794431783/news-19fba0e995b9/sample.json) · [Schema](outputs/aa9794431783/news-19fba0e995b9/schema.json)

| article\_url | company | headline | publication\_date | source\_url | summary | ticker |
| --- | --- | --- | --- | --- | --- | --- |
| [https://nvidianews\.nvidia\.com/news/cerebras\-and\-nvidia\-collaborate\-to\-accelerate\-agentic\-inference](<https://nvidianews.nvidia.com/news/cerebras-and-nvidia-collaborate-to-accelerate-agentic-inference>) | NVIDIA | Cerebras and NVIDIA Collaborate to Accelerate Agentic Inference | 2026\-12\-01 | [https://nvidianews\.nvidia\.com/](<https://nvidianews.nvidia.com/>) | News Summary: GTC Washington, D\.C\.— Cerebras Systems \(NASDAQ: CBRS\) and NVIDIA \(NASDAQ: NVDA\) today announced a multiyear strategic collaboration to bring NVIDIA accelerated computing and Dynamo inference software together with Cerebras’ ultrafast Wafer Scale Engine to accelerate agents with disaggregated inference\. | NVDA |
| [https://investor\.atmeta\.com/investor\-news/press\-release\-details/2026/Meta\-to\-Announce\-Third\-Quarter\-2026\-Results/default\.aspx](<https://investor.atmeta.com/investor-news/press-release-details/2026/Meta-to-Announce-Third-Quarter-2026-Results/default.aspx>) | Meta | Meta to Announce Third Quarter 2026 Results | 2026\-10\-12 | [https://investor\.atmeta\.com/investor\-news/default\.aspx](<https://investor.atmeta.com/investor-news/default.aspx>) | Meta Platforms, Inc\. announced that its third quarter 2026 financial results will be released after market close on Wednesday, October 21, 2026\. The announcement was issued via PRNewswire from Menlo Park, California\. | META |
| [https://abc\.xyz/investor/news/news\-details/2026/Alphabet\-Announces\-Date\-of\-Third\-Quarter\-2026\-Financial\-Results\-Conference\-Call\-2026\-8tpGZsLS6v/default\.aspx](<https://abc.xyz/investor/news/news-details/2026/Alphabet-Announces-Date-of-Third-Quarter-2026-Financial-Results-Conference-Call-2026-8tpGZsLS6v/default.aspx>) | Alphabet | Alphabet Announces Date of Third Quarter 2026 Financial Results Conference Call | 2026\-10\-06 | [https://abc\.xyz/investor/news/default\.aspx](<https://abc.xyz/investor/news/default.aspx>) | Alphabet Inc\. announced it will hold its third quarter 2026 financial results conference call on Wednesday, October 28, at 1:30pm Pacific Time \(4:30pm Eastern Time\), with a live webcast and replay available via the same link\. The earnings release will be available on the Investor Relations website on October 28, 2026, before the call\. | GOOGL |
| [https://investor\.atmeta\.com/investor\-news/press\-release\-details/2026/Meta\-Announces\-Quarterly\-Cash\-Dividend\-bf2dec2b8/default\.aspx](<https://investor.atmeta.com/investor-news/press-release-details/2026/Meta-Announces-Quarterly-Cash-Dividend-bf2dec2b8/default.aspx>) | Meta | Meta Announces Quarterly Cash Dividend | 2026\-09\-10 | [https://investor\.atmeta\.com/investor\-news/default\.aspx](<https://investor.atmeta.com/investor-news/default.aspx>) | Meta Platforms' board of directors declared a quarterly cash dividend of $0\.525 per share on its Class A and Class B common stock\. The dividend is payable on September 28, 2026 to stockholders of record as of the close of business on September 21, 2026\. | META |
| [https://nvidianews\.nvidia\.com/news/nvidia\-and\-partners\-expand\-us\-manufacturing\-create\-jobs\-and\-invest\-in\-american\-workers](<https://nvidianews.nvidia.com/news/nvidia-and-partners-expand-us-manufacturing-create-jobs-and-invest-in-american-workers>) | NVIDIA | NVIDIA and Partners Expand US Manufacturing, Create Jobs and Invest in American Workers | 2026\-12\-01 | [https://nvidianews\.nvidia\.com/](<https://nvidianews.nvidia.com/>) | News Summary: GTC Washington, D\.C\. —NVIDIA today announced it is working with supply chain partners to expand U\.S\. production of computing systems and components, creating new manufacturing jobs \. To prepare more Americans for careers building and operating computing infrastructure, NVIDIA also announced new training program initiatives with industry and university partners\. | NVDA |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| article\_url | text |
| company | text |
| headline | text |
| publication\_date | text |
| source\_url | text |
| summary | text |
| ticker | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["companies"]
  n1["sources"]
  n2["discover"]
  n3["articles"]
  n4["normalize"]
  n5["news"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n0 --> n1
  n0 --> n1
```

- **companies**: Companies and their official investor\-news pages
- **sources**: Load Apple, Microsoft, NVIDIA, Alphabet, Amazon and Meta official investor\-news pages\.
- **discover**: Read the live news shown on each company's investor page or linked official newsroom, retaining official article links\.
- **articles**: Read each announcement to confirm its headline and publication date and produce a short source\-based summary\.
- **normalize**: Remove duplicate article links and order news by publication date for a readable saved history\.
- **news**: Official company investor\-news announcements with dates, summaries and source links\.

## Version history

- 2026-11-18T14:48:17.735459Z: v1: Added a six\-company investor\-news archive with publication dates, summaries and official article links, ready for weekly refreshes\.
- 2026-11-18T15:09:05.162869Z: v2: Improved article processing and preserved original NVIDIA introductions so the weekly collection saves useful, source\-based news\.
- 2026-12-07T09:07:29.749634Z: v3: Find NVIDIA releases on subsequent newsroom pages when the homepage has none\.

## Recorded repairs

- 2026-12-07T09:04:35.769181Z: no change
- 2026-12-07T09:07:41.650664Z: repaired
- 2026-12-07T09:18:24.344644Z: repaired

[Get the full dataset for free](https://www.jsonify.com/datasets/weekly-big-tech-investor-news-6a32209e5191?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
