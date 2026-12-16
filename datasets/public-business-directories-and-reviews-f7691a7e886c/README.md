# Public Business Directories and Reviews

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Examples from public business directories and review sources, with source links, titles, ratings, and other source\-specific fields\.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-business-directories-and-reviews-f7691a7e886c?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-12-15T15:33:21.582223Z

## The brief

> I need this data: Examples from public business directories and review sources, with source links, titles, ratings, and other source\-specific fields\.

Summary from the public dataset description.

## Public business directories and reviews / Examples

38 total rows · 10 sampled · Output revision 1
Published: 2026-12-15T15:33:21.582223Z · Producing pipeline version: 1

[CSV sample](outputs/e25fbbd3c5b9/examples-e68ee04dff59/sample.csv) · [JSON sample](outputs/e25fbbd3c5b9/examples-e68ee04dff59/sample.json) · [Schema](outputs/e25fbbd3c5b9/examples-e68ee04dff59/schema.json)

| title | film\_name | source\_url | source\_slug | category | topic | example\_type | record\_type |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Coach finder credential filters | None | [https://apps\.coachingfederation\.org/eweb/CCFDynamicPage\.aspx?webcode=ccfsearch](<https://apps.coachingfederation.org/eweb/CCFDynamicPage.aspx?webcode=ccfsearch>) | icf\_coaches | None | None | Directory filters | None |
| Pet Pictures forum section | None | [https://www\.evolutionary\.org/forums/forums/pet\-pictures\.251/](<https://www.evolutionary.org/forums/forums/pet-pictures.251/>) | evolutionary | Pets | None | None | None |
| IKEA — ZoomInfo company summary | None | [https://www\.zoominfo\.com/c/inter\-ikea\-systems\-bv/18776735](<https://www.zoominfo.com/c/inter-ikea-systems-bv/18776735>) | zoominfo | Furniture retail | None | None | Company profile |
| To Kill a Mockingbird paperback edition | None | [https://www\.goodreads\.com/book/show/56916837\-to\-kill\-a\-mockingbird](<https://www.goodreads.com/book/show/56916837-to-kill-a-mockingbird>) | goodreads | None | None | None | None |
| National Audubon Society | None | [https://projects\.propublica\.org/nonprofits/api/v2/organizations/131624102\.json](<https://projects.propublica.org/nonprofits/api/v2/organizations/131624102.json>) | propublica\_nonprofits | None | Nonprofit filing | None | None |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| film\_name | text |
| source\_url | text |
| source\_slug | text |
| category | text |
| topic | text |
| example\_type | text |
| record\_type | text |
| rating | double precision |
| rating\_scale | integer |
| rating\_kind | text |
| rating\_count | integer |
| review\_count | integer |
| starting\_price | double precision |
| currency | text |
| pricing\_unit | text |
| free\_trial\_available | boolean |
| free\_version | boolean |
| trial\_days | integer |
| plan\_count | integer |
| first\_listed\_alternative | text |
| first\_alternative\_is\_open\_source | boolean |
| city | text |
| country | text |
| country\_code | text |
| jurisdiction | text |
| residency | text |
| founded\_year | integer |
| company\_status | text |
| record\_status | text |
| registry\_status | text |
| legal\_form | text |
| legal\_form\_code | text |
| registry\_number | text |
| registration\_number | text |
| registry\_identifier | text |
| registered\_on | text |
| registration\_date | text |
| creation\_date | text |
| registry\_modified\_date | text |
| publication\_date | text |
| published\_date | text |
| release\_year | integer |
| edition\_year | integer |
| bulletin\_number | text |
| filing\_tax\_year | integer |
| filing\_revenue\_usd | integer |
| estimated\_employee\_min | integer |
| estimated\_employee\_max | integer |
| employee\_count | integer |
| company\_size\_class | text |
| industry\_code | text |
| bbb\_grade | text |
| bbb\_accredited | boolean |
| branch\_count | integer |
| list\_size | integer |
| filter\_group | text |
| filter\_option\_count | integer |
| filter\_options | text |
| itinerary\_days | integer |
| read\_minutes | integer |
| runtime\_minutes | integer |
| episode\_count | integer |
| thread\_count | integer |
| page\_count | integer |
| edition\_format | text |
| language | text |
| project\_license | text |
| source\_attribution | text |
| original\_dataset\_id | text |
| original\_dataset\_version | integer |

## How the pipeline works

```mermaid
flowchart LR
  n0["snapshot#95;4"]
  n1["snapshot#95;3"]
  n2["snapshot#95;2"]
  n3["snapshot#95;1"]
  n4["select#95;examples"]
  n5["Examples"]
  n4 --> n5
  n0 --> n4
  n1 --> n4
  n2 --> n4
  n3 --> n4
```

- **snapshot\_4**: Existing verified public examples, snapshot 4\.
- **snapshot\_3**: Existing verified public examples, snapshot 3\.
- **snapshot\_2**: Existing verified public examples, snapshot 2\.
- **snapshot\_1**: Existing verified public examples, snapshot 1\.
- **select\_examples**: Keep one approved example per source and verify that the display fields match the four original snapshots\.
- **Examples**: sink

## Version history

- 2026-12-15T15:33:00.147913Z: v1: Added a one\-time pipeline that saves one approved public example per source with its original snapshot provenance\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-business-directories-and-reviews-f7691a7e886c?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
