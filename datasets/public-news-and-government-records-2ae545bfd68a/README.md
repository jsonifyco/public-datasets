# Public News and Government Records

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Public news and government records with source links, snapshot titles, recorded facts, and original dataset provenance\.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-news-and-government-records-2ae545bfd68a?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-12-15T16:12:03.326562Z

## The brief

> I need this data: Public news and government records with source links, snapshot titles, recorded facts, and original dataset provenance\.

Summary from the public dataset description.

## Public news and government records / records

37 total rows · 10 sampled · Output revision 1
Published: 2026-12-15T16:12:03.326562Z · Producing pipeline version: 1

[CSV sample](outputs/09d2fb639218/records-a94e7bcfcbed/sample.csv) · [JSON sample](outputs/09d2fb639218/records-a94e7bcfcbed/sample.json) · [Schema](outputs/09d2fb639218/records-a94e7bcfcbed/schema.json)

| title | source\_url | facts | source\_slug | source\_dataset\_version | source\_dataset\_id |
| --- | --- | --- | --- | --- | --- |
| EU circular economy and resource independence | [https://commission\.europa\.eu/news\-and\-media/news/stronger\-circular\-economy\-more\-resource\-independent\-europe\-2026\-12\-15\_en](<https://commission.europa.eu/news-and-media/news/stronger-circular-economy-more-resource-independent-europe-2026-12-15_en>) | \{"category": "Circular economy", "record\_type": "News article", "published\_on": "2026\-12\-15"} | european\_commission | 1 | a4bc794418ac |
| Durham City Council work session | [https://www\.durhamnc\.gov/AgendaCenter/ViewFile/Agenda/\_12102026\-3658?html=true](<https://www.durhamnc.gov/AgendaCenter/ViewFile/Agenda/_12102026-3658?html=true>) | \{"city": "Durham", "event\_date": "2026\-12\-10", "record\_type": "Meeting agenda", "country\_code": "US", "agenda\_available": true} | durham | 1 | a4bc794418ac |
| Nvidia and Amazon chip purchasing deal | [https://www\.ft\.com/content/a825f06a\-ebb9\-42d8\-9cae\-433dc71b181d](<https://www.ft.com/content/a825f06a-ebb9-42d8-9cae-433dc71b181d>) | \{"record\_type": "RSS headline", "organization": "Financial Times", "published\_date": "2026\-12\-15T00:00:00"} | financial\_times | 1 | c7416476bec7 |
| State motor vehicle purchasing contract | [https://fgcu\.edu/adminservices/officeofthecontroller/procurementservices/purchasing/contracts](<https://fgcu.edu/adminservices/officeofthecontroller/procurementservices/purchasing/contracts>) | \{"end\_date": "2026\-05\-16T00:00:00", "start\_date": "2023\-05\-17T00:00:00", "record\_type": "Purchasing contract", "organization": "Florida Gulf Coast University", "record\_identifier": "25100000\-23\-STC"} | fgcu | 1 | c7416476bec7 |
| Corporate law modernization seminar | [https://www\.garrigues\.com/es\_ES/eventos/catedra\-garrigues\-modernizacion\-derecho\-sociedades\-icade\-6](<https://www.garrigues.com/es_ES/eventos/catedra-garrigues-modernizacion-derecho-sociedades-icade-6>) | \{"region": "Madrid", "event\_date": "2026\-12\-15T00:00:00", "record\_type": "Event", "organization": "Garrigues"} | garrigues | 1 | c7416476bec7 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| source\_url | text |
| facts | jsonb |
| source\_slug | text |
| source\_dataset\_version | integer |
| source\_dataset\_id | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["snapshot#95;3"]
  n1["snapshot#95;2"]
  n2["snapshot#95;1"]
  n3["select#95;examples"]
  n4["records"]
  n3 --> n4
  n0 --> n3
  n1 --> n3
  n2 --> n3
```

- **snapshot\_3**: Existing verified public examples\.
- **snapshot\_2**: Existing verified public examples\.
- **snapshot\_1**: Existing verified public examples\.
- **select\_examples**: Select one verified public record per approved source and keep its safe facts and snapshot provenance\.
- **records**: One verified example per approved public source, with facts and original snapshot provenance\.

## Version history

- 2026-12-15T16:11:43.155532Z: v1: Added a one\-time table of verified public news and government records with original snapshot facts\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-news-and-government-records-2ae545bfd68a?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
