# SaaS pricing data: public plan prices for 15 tools

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

SaaS pricing data for public plans from Notion, Slack, Zoom, Canva, HubSpot, Asana, monday\.com, ClickUp, Airtable, Calendly, Loom, Miro, Figma, Linear and Zapier\. Includes monthly and annual\-billing prices in USD\. Export to CSV, Excel or Google Sheets\.

[Get the full dataset for free](https://www.jsonify.com/datasets/weekly-saas-pricing-tracker-8945b8ca58c0?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 2
- Last published: 2026-12-07T08:06:49.921465Z

## The brief

> I need this data: SaaS pricing data for public plans from Notion, Slack, Zoom, Canva, HubSpot, Asana, monday\.com, ClickUp, Airtable, Calendly, Loom, Miro, Figma, Linear and Zapier\. Includes monthly and annual\-billing prices in USD\. Export to CSV, Excel or Google Sheets\.

Summary from the public dataset description.

## SaaS Pricing History / prices

260 total rows · 50 sampled · Output revision 5
Published: 2026-12-07T08:06:49.921465Z · Producing pipeline version: 2

[CSV sample](outputs/e71016acd6f7/prices-fe81f9390ffe/sample.csv) · [JSON sample](outputs/e71016acd6f7/prices-fe81f9390ffe/sample.json) · [Schema](outputs/e71016acd6f7/prices-fe81f9390ffe/schema.json)

| billing\_unit | captured\_at | headline\_limit | is\_contact\_sales | plan\_name | price\_annual\_billing\_usd\_per\_month | price\_monthly\_billing\_usd | pricing\_page\_url |
| --- | --- | --- | --- | --- | --- | --- | --- |
| flat | 2026\-12\-07T08:00:58\.648505\+00:00 | Starts at 50 seats | False | Enterprise | 1250 | None | [https://calendly\.com/pricing](<https://calendly.com/pricing>) |
| per user | 2026\-12\-07T08:00:58\.648505\+00:00 | 10 GB cloud storage per user | False | Pro | 14\.16 | 16\.99 | [https://www\.zoom\.com/en/pricing/](<https://www.zoom.com/en/pricing/>) |
| seat | 2026\-11\-30T08:01:05\.036703\+00:00 | 3,000 AI credits / month | False | Pro | 19 | 24 | [https://monday\.com/pricing](<https://monday.com/pricing>) |
| Full seat | 2026\-11\-16T22:01:16\.418716\+00:00 | 3,000 AI credits/mo | False | Professional | 16 | 20 | [https://www\.figma\.com/pricing/](<https://www.figma.com/pricing/>) |
| None | 2026\-12\-07T08:00:58\.648505\+00:00 | 99\.95% uptime SLA | True | Enterprise | None | None | [https://www\.loom\.com/pricing](<https://www.loom.com/pricing>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| billing\_unit | text |
| captured\_at | text |
| headline\_limit | text |
| is\_contact\_sales | boolean |
| plan\_name | text |
| price\_annual\_billing\_usd\_per\_month | double precision |
| price\_monthly\_billing\_usd | double precision |
| pricing\_page\_url | text |
| product | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["sources"]
  n1["read#95;pricing"]
  n2["publish#95;prices"]
  n3["prices"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

- **sources**: Select the fifteen official public pricing pages and timestamp this weekly capture\.
- **read\_pricing**: Read US dollar plan cards and inspect both billing states; retain evidence and report unreadable pages\.
- **publish\_prices**: Publish only verified plan prices with the capture timestamp; keep skipped\-product reasons in the run record\.
- **prices**: Weekly history of public US dollar SaaS plan prices\.

## Version history

- 2026-11-16T20:51:16.324770Z: v1: Track weekly public SaaS plan prices in USD, preserving monthly and annual billing prices and capture history while reporting unreadable pages\.
- 2026-11-16T22:01:05.302546Z: v2: Expanded verified pricing collection to all fifteen products, with correct billing selections, official currency checks and core\-plan filtering\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/weekly-saas-pricing-tracker-8945b8ca58c0?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
