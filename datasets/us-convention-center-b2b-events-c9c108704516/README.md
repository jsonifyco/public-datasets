# Trade Show Calendar: US Conference Database

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

A searchable calendar of US trade shows and conferences sourced from convention center event listings\. Find events, venues, dates, and source links\.

[Get the full dataset for free](https://www.jsonify.com/datasets/us-convention-center-b2b-events-c9c108704516?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 2
- Last published: 2026-11-30T09:18:47.259984Z

## The brief

> I need this data: A searchable calendar of US trade shows and conferences sourced from convention center event listings\. Find events, venues, dates, and source links\.

Summary from the public dataset description.

## Upcoming US convention center events / upcoming\_events

353 total rows · 50 sampled · Output revision 3
Published: 2026-11-30T09:18:47.259984Z · Producing pipeline version: 2

[CSV sample](outputs/3b2851726f69/upcoming-events-54b6d8b38960/sample.csv) · [JSON sample](outputs/3b2851726f69/upcoming-events-54b6d8b38960/sample.json) · [Schema](outputs/3b2851726f69/upcoming-events-54b6d8b38960/schema.json)

| city | end\_date | event\_key | event\_name | event\_type | event\_website | expected\_attendance | first\_seen\_date |
| --- | --- | --- | --- | --- | --- | --- | --- |
| San Antonio | 2027\-10\-22 | 35:Henry B\. González Convention Center49:Prospanica Annual Conference and Career Expo 202710:2027\-10\-20 | Prospanica Annual Conference and Career Expo 2027 | Conference | None | None | 2026\-11\-26 |
| Hartford | 2027\-04\-01 | 29:Connecticut Convention Center22:EANE Leadership Summit10:2027\-04\-01 | EANE Leadership Summit | Summit | [https://www\.eane\.org/leadership\-summit\-2027/](<https://www.eane.org/leadership-summit-2027/>) | None | 2026\-11\-26 |
| Boston | 2027\-03\-20 | 47:Thomas M\. Menino Convention &amp; Exhibition Center60:National Science Teachers Association Annual Convention 202710:2027\-03\-18 | National Science Teachers Association Annual Convention 2027 | Convention | [http://www\.nsta\.org](<http://www.nsta.org>) | None | 2026\-11\-26 |
| Boston | 2027\-09\-24 | 47:Thomas M\. Menino Convention &amp; Exhibition Center48:North American Spine Society Annual Meeting 202710:2027\-09\-22 | North American Spine Society Annual Meeting 2027 | None | [http://www\.spine\.org](<http://www.spine.org>) | None | 2026\-11\-26 |
| Pittsburgh | 2027\-04\-15 | 35:David L\. Lawrence Convention Center72:The National Center for Employee Ownership \- NCEO Annual Conference 202710:2027\-04\-12 | The National Center for Employee Ownership \- NCEO Annual Conference 2027 | Conference | None | None | 2026\-11\-26 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| city | text |
| end\_date | text |
| event\_key | text |
| event\_name | text |
| event\_type | text |
| event\_website | text |
| expected\_attendance | integer |
| first\_seen\_date | text |
| industry | text |
| last\_seen\_date | text |
| open\_to | text |
| organizer | text |
| source\_name | text |
| source\_url | text |
| start\_date | text |
| state | text |
| venue\_name | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["published#95;events"]
  n1["calendar#95;requests"]
  n2["read#95;calendars"]
  n3["validate#95;listings"]
  n4["read#95;event#95;details"]
  n5["screen#95;events"]
  n6["review#95;unclear"]
  n7["confirm#95;unclear"]
  n8["prepare#95;table"]
  n9["upcoming#95;events"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n6 --> n7
  n7 --> n8
  n8 --> n9
  n0 --> n1
  n0 --> n8
```

- **published\_events**: Previously published convention center events\.
- **calendar\_requests**: Build bounded listing requests for the upcoming twelve months at the approved convention centers\.
- **read\_calendars**: Read official event calendars in independent venue or month batches and count unreadable pages\.
- **validate\_listings**: Keep dated, distinct listings within the next twelve months and tally unreadable records\.
- **read\_event\_details**: Read the venue’s own event detail where it can verify attendance, audience, website, and event purpose\.
- **screen\_events**: Classify small batches as qualifying professional events, excluded events, or events without enough evidence\.
- **review\_unclear**: Separate listings that need a second check from those already classified\.
- **confirm\_unclear**: Recheck ambiguous event formats and recover usable listings where the calendar provides clear professional evidence\.
- **prepare\_table**: Verify incoming events, preserve first\-seen dates, and select new or changed observations only\.
- **upcoming\_events**: Upcoming verified B2B convention center events, one row per venue, event name, and start date\.

## Version history

- 2026-11-26T13:06:25.694428Z: v1: Build the table and retain official event links published alongside the Tacoma listings\.
- 2026-11-26T20:18:51.327687Z: v2: Use a stable technical event key to save only new or changed observations while retaining past events and original first\-seen dates\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/us-convention-center-b2b-events-c9c108704516?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
