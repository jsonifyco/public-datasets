# Big Tech Investor News

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Big Tech investor news for Apple, Microsoft, NVIDIA, Alphabet, Amazon and Meta, with headlines, publication dates, summaries and article links\.

[Get the full dataset for free](https://www.jsonify.com/datasets/weekly-big-tech-investor-news-6a32209e5191?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 2
- Last published: 2026-11-30T09:02:12.234009Z

## The brief

> I need this data: Big Tech investor news for Apple, Microsoft, NVIDIA, Alphabet, Amazon and Meta, with headlines, publication dates, summaries and article links\.

Summary from the public dataset description.

## Big Tech Investor News / news

24 total rows · 10 sampled · Output revision 3
Published: 2026-11-30T09:02:12.234009Z · Producing pipeline version: 2

[CSV sample](outputs/aa9794431783/news-19fba0e995b9/sample.csv) · [JSON sample](outputs/aa9794431783/news-19fba0e995b9/sample.json) · [Schema](outputs/aa9794431783/news-19fba0e995b9/schema.json)

| article\_url | company | headline | publication\_date | source\_url | summary | ticker |
| --- | --- | --- | --- | --- | --- | --- |
| [https://investor\.atmeta\.com/investor\-news/press\-release\-details/2026/Meta\-to\-Announce\-Third\-Quarter\-2026\-Results/default\.aspx](<https://investor.atmeta.com/investor-news/press-release-details/2026/Meta-to-Announce-Third-Quarter-2026-Results/default.aspx>) | Meta | Meta to Announce Third Quarter 2026 Results | 2026\-10\-12 | [https://investor\.atmeta\.com/investor\-news/default\.aspx](<https://investor.atmeta.com/investor-news/default.aspx>) | Meta Platforms, Inc\. announced that its third quarter 2026 financial results will be released after market close on Wednesday, October 21, 2026\. The announcement was issued via PRNewswire on October 12, 2026\. | META |
| [https://abc\.xyz/investor/news/news\-details/2026/Alphabet\-Announces\-Date\-of\-Third\-Quarter\-2026\-Financial\-Results\-Conference\-Call\-2026\-8tpGZsLS6v/default\.aspx](<https://abc.xyz/investor/news/news-details/2026/Alphabet-Announces-Date-of-Third-Quarter-2026-Financial-Results-Conference-Call-2026-8tpGZsLS6v/default.aspx>) | Alphabet | Alphabet Announces Date of Third Quarter 2026 Financial Results Conference Call | 2026\-10\-06 | [https://abc\.xyz/investor/news/default\.aspx](<https://abc.xyz/investor/news/default.aspx>) | Alphabet Inc\. announced it will hold its third quarter 2026 financial results conference call on Wednesday, October 28, at 1:30pm Pacific Time \(4:30pm Eastern Time\)\. A live webcast and replay will be available via a link, and the earnings release will be posted on the Investor Relations website before the call\. | GOOGL |
| [https://abc\.xyz/investor/news/news\-details/2026/Alphabet\-Announces\-Third\-Quarter\-2026\-Results\-2026\-FCcqxfIfmh/default\.aspx](<https://abc.xyz/investor/news/news-details/2026/Alphabet-Announces-Third-Quarter-2026-Results-2026-FCcqxfIfmh/default.aspx>) | Alphabet | Alphabet Announces Third Quarter 2026 Results | 2026\-10\-28 | [https://abc\.xyz/investor/news/default\.aspx](<https://abc.xyz/investor/news/default.aspx>) | Alphabet reported Q3 2026 consolidated revenues up 25% to $127\.6 billion, with Google Cloud revenues up 103% to $30\.7 billion and operating margin of 31\.8%\. Net income available to common stockholders was $26\.2 billion, or $2\.12 per diluted share\. | GOOGL |
| [https://www\.apple\.com/newsroom/2026/11/apple\-tv\-becomes\-the\-new\-us\-home\-of\-f1\-academy\-the\-all\-female\-racing\-series](<https://www.apple.com/newsroom/2026/11/apple-tv-becomes-the-new-us-home-of-f1-academy-the-all-female-racing-series>) | Apple | Apple TV becomes the new U\.S\. home of F1 ACADEMY™, the all‑female racing series | 2026\-11\-19 | [https://investor\.apple\.com/investor\-relations/default\.aspx](<https://investor.apple.com/investor-relations/default.aspx>) | Apple and F1 ACADEMY announced that the all\-female racing series will stream exclusively on Apple TV in the United States beginning in 2027, with every qualifying session and race available to subscribers\. The deal expands Apple TV's Formula 1 coverage, which began with a five\-year U\.S\. broadcast partnership starting in 2026\. | AAPL |
| [https://investor\.atmeta\.com/investor\-news/press\-release\-details/2026/Meta\-Announces\-Pricing\-of\-Offering\-of\-Depositary\-Shares\-Representing\-Series\-A\-Mandatory\-Convertible\-Preferred\-Stock\-and\-Offering\-of\-Class\-A\-Common\-Stock\-in\-Connection\-with\-Forward\-Sale\-Agreements/default\.aspx](<https://investor.atmeta.com/investor-news/press-release-details/2026/Meta-Announces-Pricing-of-Offering-of-Depositary-Shares-Representing-Series-A-Mandatory-Convertible-Preferred-Stock-and-Offering-of-Class-A-Common-Stock-in-Connection-with-Forward-Sale-Agreements/default.aspx>) | Meta | Meta Announces Pricing of Offering of Depositary Shares Representing Series A Mandatory Convertible Preferred Stock and Offering of Class A Common Stock in Connection with Forward Sale Agreements | 2026\-10\-27 | [https://investor\.atmeta\.com/investor\-news/default\.aspx](<https://investor.atmeta.com/investor-news/default.aspx>) | Meta announced the pricing of two concurrent underwritten offerings: 250,000,000 depositary shares, each representing a 1/20th interest in a 6\.50% Series A Mandatory Convertible Preferred Stock at $50 per depositary share, and $25\.0 billion of Class A common stock at $625\.00 per share, with the common stock offering tied to forward sale agreements\. The depositary shares offering is expected to generate about $12\.5 billion in net proceeds for general corporate purposes, and both offerings are expected to close on October 29, 2026\. | META |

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

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/weekly-big-tech-investor-news-6a32209e5191?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
