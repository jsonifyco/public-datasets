# Irish Music Events for Web Summit

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Irish music events for Web Summit, with event details, listed prices, source observations and reported conflicts\. The published table contains 300 event rows\.

[Get the full dataset for free](https://www.jsonify.com/datasets/ceolx-web-summit-one-off-snapshot-bcb68c9e2f16?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-11-09T13:20:39.971583Z

## The brief

> I need this data: Irish music events for Web Summit, with event details, listed prices, source observations and reported conflicts\. The published table contains 300 event rows\.

Summary from the public dataset description.

## CeolX · Web Summit expanded snapshot / events

300 total rows · 50 sampled · Output revision 1
Published: 2026-11-09T13:20:39.971583Z · Producing pipeline version: 1

[CSV sample](outputs/68b15c6d11d1/events-862417b9e7c3/sample.csv) · [JSON sample](outputs/68b15c6d11d1/events-862417b9e7c3/sample.json) · [Schema](outputs/68b15c6d11d1/events-862417b9e7c3/schema.json)

| event\_name | artist/headliner | venue | date | city | price\_min\_eur | price\_max\_eur | event\_url |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Woah\! Mama\! | Woah\! Mama\! | Coughlan's Live Bar Cork | 2026\-11\-21 | Cork | 0 | 0 | [https://entertainment\.ie/events/event/show\-cork/coughlans\-live\-bar\-cork/woah\-mama/music\-44957](<https://entertainment.ie/events/event/show-cork/coughlans-live-bar-cork/woah-mama/music-44957>) |
| Pa Sheehy | Pa Sheehy | Dolans Warehouse | 2026\-11\-27 | Limerick | None | None | [https://www\.dolans\.ie/gigs\-events\-live\-music\-listings/2026/11/27/pa\-sheehy](<https://www.dolans.ie/gigs-events-live-music-listings/2026/11/27/pa-sheehy>) |
| Bounce | Bounce | Róisín Dubh | 2026\-11\-09 | Galway | None | None | [https://roisindubh\.net/listings/bounce\-2026\-11\-09\-200000\-81587](<https://roisindubh.net/listings/bounce-2026-11-09-200000-81587>) |
| Highstool Prophets | Highstool Prophets | Cyprus Avenue | 2026\-11\-20 | Cork | 30 | 30 | [https://www\.cyprusavenue\.ie/gigs/highstool\-prophets\-11195881](<https://www.cyprusavenue.ie/gigs/highstool-prophets-11195881>) |
| DJ Jean | DJ Jean | Cyprus Avenue | 2026\-11\-14 | Cork | 20 | 20 | [https://www\.cyprusavenue\.ie/gigs/dj\-jean\-11195791](<https://www.cyprusavenue.ie/gigs/dj-jean-11195791>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| event\_name | text |
| artist/headliner | text |
| venue | text |
| date | text |
| city | text |
| price\_min\_eur | double precision |
| price\_max\_eur | double precision |
| event\_url | text |
| source\_urls | jsonb |
| county | text |
| genre | text |
| ticket\_status | text |
| support\_acts | jsonb |
| doors\_time | text |
| start\_time | text |
| listed\_time | text |
| time\_note | text |
| price\_note | text |
| detail\_status | text |
| source | text |
| source\_count | integer |
| conflicts | jsonb |
| collected\_at | text |
| source\_observations | jsonb |
| event\_id | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["sources"]
  n1["seed#95;sources"]
  n2["listings"]
  n3["select#95;sample"]
  n4["details"]
  n5["deduplicate"]
  n6["events"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n0 --> n1
  n0 --> n1
```

- **sources**: The requested Irish ticketing sites, gig guide and seven venues\.
- **seed\_sources**: Open the ten requested sources for a balanced sample of upcoming Irish music events\.
- **listings**: Read each public calendar and identify a dated sample of music listings within the next 90 days\.
- **select\_sample**: Balance the demo across sources and dates, retaining overlapping listings so duplicate merging can be checked\.
- **details**: Read sampled event details for prices, supports, ticket status and explicitly labelled doors and stage times\.
- **deduplicate**: Merge corroborated repeats while retaining source\-specific prices, statuses and links, and keep different dates or venue rooms separate\.
- **events**: Deduplicated Irish music event sample with all source observations\.

## Version history

- 2026-11-09T12:57:21.510036Z: v1: Added a separate 300\-event Irish music snapshot with expanded venue and festival coverage, source comparisons and published prices\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/ceolx-web-summit-one-off-snapshot-bcb68c9e2f16?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
