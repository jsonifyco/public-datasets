# Trade Show Calendar: US Conference Database

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

A searchable calendar of US trade shows and conferences sourced from convention center event listings\. Find events, venues, dates, and source links\.

[Get the full dataset for free](https://www.jsonify.com/datasets/us-convention-center-b2b-events-c9c108704516?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 2
- Last published: 2026-12-14T09:11:57.794648Z

## The brief

> I need this data: A searchable calendar of US trade shows and conferences sourced from convention center event listings\. Find events, venues, dates, and source links\.

Summary from the public dataset description.

## Upcoming US convention center events / upcoming\_events

380 total rows · 50 sampled · Output revision 5
Published: 2026-12-14T09:11:57.794648Z · Producing pipeline version: 2

[CSV sample](outputs/3b2851726f69/upcoming-events-54b6d8b38960/sample.csv) · [JSON sample](outputs/3b2851726f69/upcoming-events-54b6d8b38960/sample.json) · [Schema](outputs/3b2851726f69/upcoming-events-54b6d8b38960/schema.json)

| event\_name | start\_date | end\_date | venue\_name | city | state | organizer | event\_website |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Texas Education Technology Leaders /2027 TETL Conference | 2027\-06\-22 | 2027\-06\-24 | Henry B\. González Convention Center | San Antonio | TX | None | None |
| INTERSOLAR &amp; ENERGY STORAGE NORTH AMERICA 2027 | 2027\-02\-08 | 2027\-02\-11 | San Diego Convention Center | San Diego | CA | None | [https://www\.iesna\.com/](<https://www.iesna.com/>) |
| AACR American Association for Cancer Research 2027 Annual Convention | 2027\-04\-04 | 2027\-04\-07 | Orange County Convention Center | Orlando | FL | None | None |
| American Association of Oral &amp; Maxillofacial Surgeons / Annual Meeting, Scientific Sessions and Exhibition | 2027\-09\-20 | 2027\-09\-25 | Henry B\. González Convention Center | San Antonio | TX | None | None |
| U\.S\. Coal Show | 2027\-06\-15 | 2027\-06\-17 | David L\. Lawrence Convention Center | Pittsburgh | PA | None | None |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| event\_name | text |
| start\_date | text |
| end\_date | text |
| venue\_name | text |
| city | text |
| state | text |
| organizer | text |
| event\_website | text |
| source\_url | text |
| event\_type | text |
| industry | text |
| open\_to | text |
| expected\_attendance | integer |
| source\_name | text |
| first\_seen\_date | text |
| last\_seen\_date | text |
| event\_key | text |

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
