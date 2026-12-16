# Public Data and Publications

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

A dataset of public examples with source links, structured facts, and snapshot provenance\.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-public-data-and-publications-61fb1c3873fb?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-12-15T16:20:40.167634Z

## The brief

> I need this data: A dataset of public examples with source links, structured facts, and snapshot provenance\.

Summary from the public dataset description.

## Public public data and publications / Examples

33 total rows · 10 sampled · Output revision 1
Published: 2026-12-15T16:20:40.167634Z · Producing pipeline version: 1

[CSV sample](outputs/e8c21b005c22/examples-e68ee04dff59/sample.csv) · [JSON sample](outputs/e8c21b005c22/examples-e68ee04dff59/sample.json) · [Schema](outputs/e8c21b005c22/examples-e68ee04dff59/schema.json)

| title | source\_url | facts | source\_slug | original\_dataset\_id | original\_dataset\_version |
| --- | --- | --- | --- | --- | --- |
| GPT‑6\.3 Astra announcement | [https://openai\.com/index/introducing\-gpt\-6\-3\-astra](<https://openai.com/index/introducing-gpt-6-3-astra>) | \{"category": "Product", "publisher": "OpenAI", "example\_type": "News article", "published\_at\_utc": "2026\-12\-11T19:00:00Z"} | openai\_news | 50a967a69fc1 | 1 |
| Norway’s World Cup chant named word of the year | [https://www\.theguardian\.com/world/2026/dec/15/norway\-world\-cup\-chant\-ro\-word\-of\-the\-year](<https://www.theguardian.com/world/2026/dec/15/norway-world-cup-chant-ro-word-of-the-year>) | \{"record\_type": "RSS headline", "country\_code": "NO", "publication\_date": "2026\-12\-15T00:00:00"} | guardian | ac848a301b2d | 1 |
| U\.S\. Department of Transportation | [https://api\.usaspending\.gov/api/v2/agency/069/?fiscal\_year=2025](<https://api.usaspending.gov/api/v2/agency/069/?fiscal_year=2025>) | \{"record\_id": "069", "fiscal\_year": 2025, "record\_type": "Agency overview", "organization": "U\.S\. Department of Transportation", "subtier\_agency\_count": 13} | usaspending | d14ba99b5ec7 | 1 |
| NASA crowdsourcing contract awards | [https://www\.prnewswire\.com/news\-releases/nasa\-awards\-third\-crowdsourcing\-contract\-iteration\-302474760\.html](<https://www.prnewswire.com/news-releases/nasa-awards-third-crowdsourcing-contract-iteration-302474760.html>) | \{"publisher": "PR Newswire", "example\_type": "Press release", "published\_at\_utc": "2025\-06\-05T21:13:00Z", "base\_term\_end\_date": "2027\-05\-31T00:00:00", "base\_term\_start\_date": "2025\-06\-05T00:00:00", "issuing\_organization": "NASA", "announced\_award\_count": 25} | prnewswire | 50a967a69fc1 | 1 |
| The Holiday: 20th\-anniversary watch party | [https://www\.nytimes\.com/2026/12/11/movies/the\-holiday\-movie\-watch\-party\.html](<https://www.nytimes.com/2026/12/11/movies/the-holiday-movie-watch-party.html>) | \{"category": "Movies", "publisher": "The New York Times", "example\_type": "RSS headline", "published\_at\_utc": "2026\-12\-14T15:21:51Z"} | nytimes | 50a967a69fc1 | 1 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| source\_url | text |
| facts | jsonb |
| source\_slug | text |
| original\_dataset\_id | text |
| original\_dataset\_version | integer |

## How the pipeline works

```mermaid
flowchart LR
  n0["snapshot#95;3"]
  n1["snapshot#95;2"]
  n2["snapshot#95;1"]
  n3["select#95;examples"]
  n4["Examples"]
  n3 --> n4
  n0 --> n3
  n1 --> n3
  n2 --> n3
```

- **snapshot\_3**: Verified public examples from the saved snapshot\.
- **snapshot\_2**: Verified public examples from the saved snapshot\.
- **snapshot\_1**: Verified public examples from the saved snapshot\.
- **select\_examples**: Select one vetted example per approved source and retain its structured facts and snapshot provenance\.
- **Examples**: One verified example per approved source, with facts and snapshot provenance\.

## Version history

- 2026-12-15T16:20:19.535050Z: v1: Added a one\-time table with one verified public example for each approved source and a record of where each example came from\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-public-data-and-publications-61fb1c3873fb?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
