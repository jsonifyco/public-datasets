# NYC Creator Observations

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

A published dataset of 5 NYC creator observations\. Records capture mentions and include creator, place, evidence, and context fields; they are not a comprehensive directory or live availability service\.

[Get the full dataset for free](https://www.jsonify.com/datasets/nyc-creator-discovery-sample-2ac4e6a50952?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 2
- Last published: 2026-10-20T17:13:13.139377Z

## The brief

> I need this data: A published dataset of 5 NYC creator observations\. Records capture mentions and include creator, place, evidence, and context fields; they are not a comprehensive directory or live availability service\.

Summary from the public dataset description.

## NYC Creator Observations / options

5 total rows · 5 sampled · Output revision 2
Published: 2026-10-20T17:13:13.139377Z · Producing pipeline version: 2

[CSV sample](outputs/fe696f5fb895/options-a793ab8fcc2a/sample.csv) · [JSON sample](outputs/fe696f5fb895/options-a793ab8fcc2a/sample.json) · [Schema](outputs/fe696f5fb895/options-a793ab8fcc2a/schema.json)

| place\_name | area | category | creator\_take | checked\_at | context\_note | creator | creator\_handle |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Bar Ambra | New York | nightlife | The creator says Bar Ambra has a “sick cocktail menu\.” | 2026\-10\-20T17:13:04\.267723\+00:00 | Post date: 2026\-10\-15T03:35:47\+00:00\. This is a creator\-content observation, not a current venue\-status or trend check\. | Becca \| NYC Restaurants | @boujeebitesonly |
| Whitney Museum | None | art | The creator says they love art but do not understand it, and that it is meant to be felt, even if it leaves them confused\. | 2026\-10\-20T17:13:04\.348028\+00:00 | Post date: 2025\-08\-06T18:13:17\+00:00\. This is a creator\-content observation, not a current venue\-status or trend check\. The supporting speech text is auto\-generated\. | Faith Hill | @iamtoothlessandruthless |
| Slicehaus Pizzeria | West Village | food | The creator calls its pizza some of the best in NYC and says it is sneakily at Slicehaus\. | 2026\-10\-20T17:13:00\.962078\+00:00 | Post date: 2026\-09\-27T23:01:01\+00:00\. This is a creator\-content observation, not a current venue\-status or trend check\. | Becca \| NYC Restaurants | @boujeebitesonly |
| The Back Room | Lower East Side | nightlife | The creator presents it as a hidden speakeasy with cocktails served in teacups and paper bags, plus jazz\. | 2026\-10\-20T17:13:00\.903597\+00:00 | Post date: 2025\-05\-03T01:51:04\+00:00\. This is a creator\-content observation, not a current venue\-status or trend check\. | Paula \| NYC Travel &amp; Lifestyle | @xoxopaula620 |
| Elmhurst | Elmhurst, Queens | food | The creator presents Elmhurst as a source of authentic, underrated food spots and a diverse range of cuisines\. | 2026\-10\-20T17:13:02\.981211\+00:00 | Post date: 2025\-08\-31\. This is a creator\-content observation, not a current venue\-status or trend check\. | Food and Footprints\- Greg and Jumi | @foodandfootprints |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| place\_name | text |
| area | text |
| category | text |
| creator\_take | text |
| checked\_at | text |
| context\_note | text |
| creator | text |
| creator\_handle | text |
| creator\_url | text |
| evidence\_type | text |
| evidence\_url | text |
| fact\_status | text |
| location\_evidence\_type | text |
| location\_quote | text |
| platform | text |
| post\_comments | integer |
| post\_likes | integer |
| post\_saves | integer |
| post\_shares | integer |
| post\_title | text |
| post\_views | integer |
| published\_at | text |
| quote | text |
| quote\_timestamp | text |
| scope\_note | text |
| sentiment | text |
| source\_url | text |
| sponsorship\_disclosure | text |
| transcript\_status | text |
| why\_it\_matters | text |
| record\_id | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["posts"]
  n1["select#95;posts"]
  n2["read#95;posts"]
  n3["extract#95;mentions"]
  n4["validate#95;sample"]
  n5["options"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n0 --> n1
  n0 --> n1
```

- **posts**: Public TikTok and YouTube post URLs to read directly\. Add discovered posts here to grow the sample\.
- **select\_posts**: Select a small, deduplicated NYC social\-post sample, interleaving TikTok and YouTube without a family or weekend\-event filter\.
- **read\_posts**: Read the exact public post, creator text, observed engagement and available speech captions; reject search pages and wrong identities\.
- **extract\_mentions**: Extract concrete NYC place or neighborhood observations from creator language, retaining short exact quotations and speech timestamps where available\.
- **validate\_sample**: Require unique evidence\-backed place observations from both TikTok and YouTube, without claiming citywide or current\-trend coverage\.
- **options**: One NYC place or neighborhood observation attributed to an actual social post, with short caption, description or speech evidence\.

## Version history

- 2026-10-20T16:28:20.118152Z: v1: Added two source\-backed NYC weekend activity\-and\-food pairings, with practical details, source evidence and explicit unknowns\.
- 2026-10-20T17:12:48.355880Z: v2: Replaced the venue\-list sample with attributed TikTok and YouTube observations about NYC food, nightlife and art, including short source quotations and post dates\. Removed the family\-friendly and fixed\-weekend framing\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/nyc-creator-discovery-sample-2ac4e6a50952?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
