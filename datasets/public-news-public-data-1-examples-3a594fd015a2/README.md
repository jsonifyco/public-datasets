# Public News Data Examples

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Public news data examples from the requested source libraries, with source\-specific fields\.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-news-public-data-1-examples-3a594fd015a2?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-12-15T14:31:10.305906Z

## The brief

> I need this data: Public news data examples from the requested source libraries, with source\-specific fields\.

Summary from the public dataset description.

## Public news public data 1 examples / Examples

22 total rows · 10 sampled · Output revision 1
Published: 2026-12-15T14:31:10.305906Z · Producing pipeline version: 1

[CSV sample](outputs/a7c1417fee9a/examples-e68ee04dff59/sample.csv) · [JSON sample](outputs/a7c1417fee9a/examples-e68ee04dff59/sample.json) · [Schema](outputs/a7c1417fee9a/examples-e68ee04dff59/schema.json)

| title | date | source\_url | record\_type | category | source\_slug | facts |
| --- | --- | --- | --- | --- | --- | --- |
| AI Score research report | 2026\-10\-22 | [https://aiscore\.ai/flying\-blind/](<https://aiscore.ai/flying-blind/>) | Publisher item | Report | aiscore | \{"date\_basis": "Publisher archive"} |
| Philippines development project 53172\-002 | None | [https://www\.adb\.org/projects/53172\-002/main](<https://www.adb.org/projects/53172-002/main>) | Development project | Proposed | adb | \{"country": "Philippines", "sector\_count": 1, "project\_number": "53172\-002"} |
| North American solar eclipse preview | 2023\-04\-07 | [https://apnews\.com/article/where\-to\-see\-2024\-total\-solar\-eclipse\-113061a08d63e579c698017312f7eea0](<https://apnews.com/article/where-to-see-2024-total-solar-eclipse-113061a08d63e579c698017312f7eea0>) | Article | Astronomy | apnews | \{"updated\_at": "2023\-04\-07T15:21:59\+00:00", "published\_at": "2023\-04\-07T15:21:59\+00:00"} |
| Product launch 1 | None | [https://www\.producthunt\.com/](<https://www.producthunt.com/>) | Product launch | Homepage launches | producthunt | \{"upvotes": 242, "displayed\_position": 1} |
| Product launch 2 | None | [https://www\.producthunt\.com/](<https://www.producthunt.com/>) | Product launch | Homepage launches | producthunt | \{"upvotes": 203, "displayed\_position": 2} |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| date | text |
| source\_url | text |
| record\_type | text |
| category | text |
| source\_slug | text |
| facts | jsonb |

## How the pipeline works

```mermaid
flowchart LR
  n0["select#95;sources"]
  n1["collect#95;examples"]
  n2["finish#95;table"]
  n3["Examples"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

- **select\_sources**: Select the listed publishers and the small set of public records to check\.
- **collect\_examples**: Read public source records and keep only neutral labels and allowed facts\.
- **finish\_table**: Keep distinct source examples and cap each source at two rows\.
- **Examples**: sink

## Version history

- 2026-12-15T13:56:34.029741Z: v1: Collect neutral public examples directly from each requested library and save them in one table\.

## Recorded repairs

- 2026-12-15T14:49:40.309818Z: no change

[Get the full dataset for free](https://www.jsonify.com/datasets/public-news-public-data-1-examples-3a594fd015a2?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
