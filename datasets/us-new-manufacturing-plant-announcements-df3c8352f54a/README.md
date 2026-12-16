# New Manufacturing Plants: US Plant Announcements from 6 States

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Manufacturing plant announcements from state economic development agencies, with company, location, stated investment and new jobs\.

[Get the full dataset for free](https://www.jsonify.com/datasets/us-new-manufacturing-plant-announcements-df3c8352f54a?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 3
- Last published: 2026-12-09T10:10:15.242250Z

## The brief

> I need this data: Manufacturing plant announcements from state economic development agencies, with company, location, stated investment and new jobs\.

Summary from the public dataset description.

## US New Manufacturing Plant Announcements / Announcements

180 total rows · 50 sampled · Output revision 7
Published: 2026-12-09T10:10:15.242250Z · Producing pipeline version: 3

[CSV sample](outputs/ffa86e28bc70/announcements-fe02680f2479/sample.csv) · [JSON sample](outputs/ffa86e28bc70/announcements-fe02680f2479/sample.json) · [Schema](outputs/ffa86e28bc70/announcements-fe02680f2479/schema.json)

| company\_name | headline | investment\_usd | jobs\_new | city | state | announcement\_date | source\_url |
| --- | --- | --- | --- | --- | --- | --- | --- |
| C\-Wood Lumber | C\-Wood Lumber to Expand Wood Drying Presence in Wayne County | 21500000 | 25 | Collinwood | TN | 2026\-11\-24 | [https://tnecd\.com/news/c\-wood\-lumber\-to\-expand\-wood\-drying\-presence\-in\-wayne\-county/](<https://tnecd.com/news/c-wood-lumber-to-expand-wood-drying-presence-in-wayne-county/>) |
| Akston | Akston Chooses Louisiana for Major Life Sciences Manufacturing Expansion | 7000000 | 69 | Shreveport | LA | 2026\-02\-26 | [https://www\.opportunitylouisiana\.gov/news/akston\-chooses\-louisiana\-for\-major\-life\-sciences\-manufacturing\-expansion](<https://www.opportunitylouisiana.gov/news/akston-chooses-louisiana-for-major-life-sciences-manufacturing-expansion>) |
| Faith Technologies Incorporated™ | Faith Technologies Incorporated™ to Power Northeast Louisiana Growth With $80\.5 Million Investment | 80500000 | 200 | Monroe | LA | 2026\-06\-09 | [https://www\.opportunitylouisiana\.gov/news/faith\-technologies\-incorporated\-to\-power\-northeast\-louisiana\-growth\-with\-80\-5\-million\-investment](<https://www.opportunitylouisiana.gov/news/faith-technologies-incorporated-to-power-northeast-louisiana-growth-with-80-5-million-investment>) |
| James &amp; James LLC | James &amp; James Developing State\-of\-the\-Art Manufacturing Facility in Heber Springs, Arkansas | 9400000 | 47 | Heber Springs | AR | 2026\-07\-31 | [https://www\.arkansasedc\.com/news\-events/newsroom/detail/2026/07/31/james\-\-\-james\-developing\-state\-of\-the\-art\-manufacturing\-facility\-in\-heber\-springs\-\-arkansas](<https://www.arkansasedc.com/news-events/newsroom/detail/2026/07/31/james---james-developing-state-of-the-art-manufacturing-facility-in-heber-springs--arkansas>) |
| ITT Goulds Pumps | ITT Goulds Pumps Announces Establishment of Tennessee Manufacturing, Distribution Presence in Shelby County | 31000000 | 57 | Memphis | TN | 2026\-10\-19 | [https://tnecd\.com/news/itt\-goulds\-pumps\-announces\-establishment\-of\-tennessee\-manufacturing\-distribution\-presence\-in\-shelby\-county/](<https://tnecd.com/news/itt-goulds-pumps-announces-establishment-of-tennessee-manufacturing-distribution-presence-in-shelby-county/>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| company\_name | text |
| headline | text |
| investment\_usd | double precision |
| jobs\_new | double precision |
| city | text |
| state | text |
| announcement\_date | text |
| source\_url | text |
| county | text |
| industry | text |
| project\_type | text |
| agency | text |
| first\_seen\_at | text |
| row\_key | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["existing"]
  n1["agencies"]
  n2["lists"]
  n3["merge"]
  n4["Announcements"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n0 --> n1
  n0 --> n2
  n0 --> n3
```

- **existing**: Published announcements with original observation times
- **agencies**: Start with the six selected state newsrooms\.
- **lists**: Read and checkpoint qualifying links in six independent state archives\.
- **merge**: Keep the first observation time and limit monthly additions\.
- **Announcements**: sink

## Version history

- 2026-12-03T10:08:15.797601Z: v1: Refresh the corrected dataset over a rolling 30\-day window, reuse saved releases, and recognize abbreviated dollar figures and jobs stated in thousands\.
- 2026-12-05T07:53:23.899736Z: v2: Keep individual press releases and remove out\-of\-scope projects from the saved announcements\.
- 2026-12-05T08:31:00.582330Z: v3: Keep the earliest saved announcement when a release refers to the same company using legal suffix or punctuation variants\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/us-new-manufacturing-plant-announcements-df3c8352f54a?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
