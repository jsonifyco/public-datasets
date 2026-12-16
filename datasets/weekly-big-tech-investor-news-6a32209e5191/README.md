# Big Tech Investor News

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Investor news for Apple, Microsoft, NVIDIA, Alphabet, Amazon and Meta, with headlines, publication dates, summaries and article links\.

[Get the full dataset for free](https://www.jsonify.com/datasets/weekly-big-tech-investor-news-6a32209e5191?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 3
- Last published: 2026-12-14T10:19:18.444025Z

## The brief

> I need this data: Investor news for Apple, Microsoft, NVIDIA, Alphabet, Amazon and Meta, with headlines, publication dates, summaries and article links\.

Summary from the public dataset description.

## Big Tech Investor News / news

34 total rows · 10 sampled · Output revision 5
Published: 2026-12-14T10:19:18.444025Z · Producing pipeline version: 3

[CSV sample](outputs/aa9794431783/news-19fba0e995b9/sample.csv) · [JSON sample](outputs/aa9794431783/news-19fba0e995b9/sample.json) · [Schema](outputs/aa9794431783/news-19fba0e995b9/schema.json)

| headline | company | publication\_date | ticker | article\_url | source\_url | summary |
| --- | --- | --- | --- | --- | --- | --- |
| Alphabet Announces Dividend on Series A and Series B Mandatory Convertible Preferred Stock | Alphabet | 2026\-10\-22 | GOOGL | [https://abc\.xyz/investor/news/news\-details/2026/Alphabet\-Announces\-Dividend\-on\-Series\-A\-and\-Series\-B\-Mandatory\-Convertible\-Preferred\-Stock\-2026\-FUVJcWKE7H/default\.aspx](<https://abc.xyz/investor/news/news-details/2026/Alphabet-Announces-Dividend-on-Series-A-and-Series-B-Mandatory-Convertible-Preferred-Stock-2026-FUVJcWKE7H/default.aspx>) | [https://abc\.xyz/investor/news/default\.aspx](<https://abc.xyz/investor/news/default.aspx>) | Alphabet's Board of Directors declared a quarterly cash dividend of $15\.63 per share on each Series A and Series B mandatory convertible preferred stock, equivalent to approximately $0\.78 per Depositary Share\. The dividend is payable November 15, 2026 to holders of record as of November 1, 2026\. |
| The platform approach to becoming Frontier | Microsoft | 2026\-10\-27 | MSFT | [https://aka\.ms/FY27Q1Blog](<https://aka.ms/FY27Q1Blog>) | [https://www\.microsoft\.com/en\-us/investor/default](<https://www.microsoft.com/en-us/investor/default>) | Judson Althoff, CEO of Microsoft's commercial business, outlines Microsoft's platform approach to Frontier Transformation, built on Copilot, the Microsoft IQ platform, and Agent 365\. The post shares customer examples, including Volkswagen, Fujitsu, NASA, BNY, and KPMG, showing AI adoption and measured business outcomes\. |
| Meta Announces Quarterly Cash Dividend | Meta | 2026\-09\-10 | META | [https://investor\.atmeta\.com/investor\-news/press\-release\-details/2026/Meta\-Announces\-Quarterly\-Cash\-Dividend\-bf2dec2b8/default\.aspx](<https://investor.atmeta.com/investor-news/press-release-details/2026/Meta-Announces-Quarterly-Cash-Dividend-bf2dec2b8/default.aspx>) | [https://investor\.atmeta\.com/investor\-news/default\.aspx](<https://investor.atmeta.com/investor-news/default.aspx>) | Meta Platforms' board of directors declared a quarterly cash dividend of $0\.525 per share on its Class A and Class B common stock\. The dividend is payable on September 28, 2026 to stockholders of record as of the close of business on September 21, 2026\. |
| NVIDIA and Partners Expand US Manufacturing, Create Jobs and Invest in American Workers | NVIDIA | 2026\-12\-01 | NVDA | [https://nvidianews\.nvidia\.com/news/nvidia\-and\-partners\-expand\-us\-manufacturing\-create\-jobs\-and\-invest\-in\-american\-workers](<https://nvidianews.nvidia.com/news/nvidia-and-partners-expand-us-manufacturing-create-jobs-and-invest-in-american-workers>) | [https://nvidianews\.nvidia\.com/](<https://nvidianews.nvidia.com/>) | News Summary: GTC Washington, D\.C\. —NVIDIA today announced it is working with supply chain partners to expand U\.S\. production of computing systems and components, creating new manufacturing jobs \. To prepare more Americans for careers building and operating computing infrastructure, NVIDIA also announced new training program initiatives with industry and university partners\. |
| NVIDIA Launches Vera Rubin NVL72 Space Computing Platform in Partnership With SpaceX | NVIDIA | 2026\-12\-01 | NVDA | [https://nvidianews\.nvidia\.com/news/nvidia\-launches\-vera\-rubin\-nvl72\-space\-computing\-platform\-in\-partnership\-with\-spacex](<https://nvidianews.nvidia.com/news/nvidia-launches-vera-rubin-nvl72-space-computing-platform-in-partnership-with-spacex>) | [https://nvidianews\.nvidia\.com/](<https://nvidianews.nvidia.com/>) | GTC Washington, D\.C\. —NVIDIA today announced NVIDIA Space Computing , a full\-stack accelerated computing platform featuring NVIDIA Kyber Galaxy AI infrastructure for orbital data centers\. The platform helps expand computing capacity to orbit and turn satellite data into insights about Earth that support disaster response, climate monitoring and geospatial research\. “Space is the next frontier for accelerated computing, opening new possibilities for how we build computing infrastructure and understand our planet,” said Ian Buck, vice president of hyperscale and high\-performance computing at NVIDIA\. “Designed in partnership with SpaceX, Kyber Galaxy will bring Vera Rubin accelerated computing into orbit — giving a growing ecosystem of space companies, researchers and startups a foundation to expand computing beyond Earth and turn satellite data into intelligence about our planet\.” |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| headline | text |
| company | text |
| publication\_date | text |
| ticker | text |
| article\_url | text |
| source\_url | text |
| summary | text |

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
