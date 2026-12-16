# INTELLIAAI YouTube Search Placement Discovery

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

INTELLIAAI YouTube search placement discovery contains 1,703 published observation rows, with fields for promoted placement, search results, and associated video details\.

[Get the full dataset for free](https://www.jsonify.com/datasets/intelliaai-youtube-search-placement-discovery-3611412d36d3?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-11-07T20:17:07.106600Z

## The brief

> I need this data: INTELLIAAI YouTube search placement discovery contains 1,703 published observation rows, with fields for promoted placement, search results, and associated video details\.

Summary from the public dataset description.

## INTELLIAAI search placement history / observations

1,703 total rows · 50 sampled · Output revision 1
Published: 2026-11-07T20:17:07.106600Z · Producing pipeline version: 1

[CSV sample](outputs/d913ae856656/observations-bfc5a6b45b6a/sample.csv) · [JSON sample](outputs/d913ae856656/observations-bfc5a6b45b6a/sample.json) · [Schema](outputs/d913ae856656/observations-bfc5a6b45b6a/schema.json)

| title | channel\_title | keyword | ad\_label | ad\_text | video\_url | search\_url | market |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Index Funds vs Stocks | Financial Skills | index funds explained | None | None | [https://www\.youtube\.com/watch?v=upKtWnAoqbY](<https://www.youtube.com/watch?v=upKtWnAoqbY>) | [https://www\.youtube\.com/results?search\_query=index\+funds\+explained&amp;gl=US&amp;hl=en&amp;persist\_hl=1&amp;persist\_gl=1](<https://www.youtube.com/results?search_query=index+funds+explained&amp;gl=US&amp;hl=en&amp;persist_hl=1&amp;persist_gl=1>) | US |
| My Complete Guide To Running Shoes\! \(Everything You Need To Know\) | Ben Parkes | running shoes review | None | None | [https://www\.youtube\.com/watch?v=GDL5GVlpuko](<https://www.youtube.com/watch?v=GDL5GVlpuko>) | [https://www\.youtube\.com/results?search\_query=running\+shoes\+review&amp;gl=PT&amp;hl=en&amp;persist\_hl=1&amp;persist\_gl=1](<https://www.youtube.com/results?search_query=running+shoes+review&amp;gl=PT&amp;hl=en&amp;persist_hl=1&amp;persist_gl=1>) | PT |
| The Best Home Gym Equipment for 2025 According to Coop\! | Garage Gym Reviews | home gym equipment | None | None | [https://www\.youtube\.com/watch?v=V0rAMlsAeQI](<https://www.youtube.com/watch?v=V0rAMlsAeQI>) | [https://www\.youtube\.com/results?search\_query=home\+gym\+equipment&amp;gl=US&amp;hl=en&amp;persist\_hl=1&amp;persist\_gl=1](<https://www.youtube.com/results?search_query=home+gym+equipment&amp;gl=US&amp;hl=en&amp;persist_hl=1&amp;persist_gl=1>) | US |
| What Does Travel Insurance Actually Cover? ✈️ Complete International Travel Insurance Guide | airportzo | travel insurance explained | None | None | [https://www\.youtube\.com/watch?v=H1c8ZYc1LpQ](<https://www.youtube.com/watch?v=H1c8ZYc1LpQ>) | [https://www\.youtube\.com/results?search\_query=travel\+insurance\+explained&amp;gl=US&amp;hl=en&amp;persist\_hl=1&amp;persist\_gl=1](<https://www.youtube.com/results?search_query=travel+insurance+explained&amp;gl=US&amp;hl=en&amp;persist_hl=1&amp;persist_gl=1>) | US |
| Meal Prep for Kids &amp; Teens \| Easy Breakfasts &amp; Lunches for the Week | Christine's Notebook | meal prep | None | None | [https://www\.youtube\.com/watch?v=VegTVfu8pbE](<https://www.youtube.com/watch?v=VegTVfu8pbE>) | [https://www\.youtube\.com/results?search\_query=meal\+prep&amp;gl=US&amp;hl=en&amp;persist\_hl=1&amp;persist\_gl=1](<https://www.youtube.com/results?search_query=meal+prep&amp;gl=US&amp;hl=en&amp;persist_hl=1&amp;persist_gl=1>) | US |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| channel\_title | text |
| keyword | text |
| ad\_label | text |
| ad\_text | text |
| video\_url | text |
| search\_url | text |
| market | text |
| language | text |
| observed\_market | text |
| observed\_language | text |
| rank | integer |
| page\_position | integer |
| is\_promoted | boolean |
| promoted\_slots | integer |
| result\_type | text |
| record\_type | text |
| status | text |
| coverage\_pct | double precision |
| video\_results | integer |
| target\_results | integer |
| view\_count | integer |
| view\_count\_text | text |
| published\_at | text |
| published\_text | text |
| observed\_at | text |
| duration | text |
| duration\_seconds | integer |
| is\_short | boolean |
| is\_live | boolean |
| failure\_note | text |
| session\_conditions | text |
| metadata\_observed\_at | text |
| metadata\_complete\_pct | double precision |
| channel\_id | text |
| video\_id | text |
| observation\_id | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["searches"]
  n1["plan"]
  n2["search"]
  n3["details"]
  n4["coverage"]
  n5["observations"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n0 --> n1
  n0 --> n1
```

- **searches**: Advertiser keyword, market and interface language combinations\. Defaults cover forty keywords, three markets each\.
- **plan**: Read the saved keyword and market combinations for this daily observation\.
- **search**: Observe signed\-out YouTube search pages in each requested country, preserving video order and sponsored cards\.
- **details**: Read public video pages to fill exact channel, publication date, view count and duration without changing observed search ranks\.
- **coverage**: Calculate top\-twenty coverage and metadata completeness for every attempted keyword and market, retaining failure notes and daily history\.
- **observations**: Daily search placements and one coverage record per keyword\-market\.

## Version history

- 2026-11-07T14:23:43.516329Z: v1: Added a daily search placement feed with observed sponsored slots, public video metadata, ranking history and coverage notes\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/intelliaai-youtube-search-placement-discovery-3611412d36d3?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
