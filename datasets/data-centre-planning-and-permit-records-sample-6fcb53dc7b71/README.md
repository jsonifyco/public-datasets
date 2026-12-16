# Data Centre Planning and Permit Records

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Data centre planning and permit records sample with project, authority, status, dates, site and capacity fields\.

[Get the full dataset for free](https://www.jsonify.com/datasets/data-centre-planning-and-permit-records-sample-6fcb53dc7b71?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-11-13T15:57:56.750866Z

## The brief

> I need this data: Data centre planning and permit records sample with project, authority, status, dates, site and capacity fields\.

Summary from the public dataset description.

## Data centre planning and permit records sample / main

264 total rows · 50 sampled · Output revision 1
Published: 2026-11-13T15:57:56.750866Z · Producing pipeline version: 1

[CSV sample](outputs/6a65152a76de/main-0d6e4079e367/sample.csv) · [JSON sample](outputs/6a65152a76de/main-0d6e4079e367/sample.json) · [Schema](outputs/6a65152a76de/main-0d6e4079e367/schema.json)

| site\_address | applicant | authority | application\_reference | description | country | record\_type | status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Flevoweg, Middenmeer | None | Hoogheemraadschap Hollands Noorderkwartier | 2026071322101 | Permit application to extract groundwater and discharge to surface water for construction of data centres\. | Netherlands | environmental permit | submitted |
| Eerste Bokslootweg 17, Emmen | None | Provincial Executive of Drenthe | prb\-2025\-16423 \(notice reference\) | Permit granted for the technical building activity of constructing two data centres\. | Netherlands | Environmental permit | approved |
| Land To The West Of Pinewood Road Iver Heath Buckinghamshire | Mr Matthew Wright | Buckinghamshire Council | PL/25/2076/OA | Outline planning application with all matters reserved, except for the principal points of access from Pinewood Road and Uxbridge Road, to comprise data centre \(Use Class B8\) of up to 55,030 sq m \(592,338 sq ft\) GIA of data hall building floorspace, with additional power sub stations, associated plant, emergency back\-up generators and associated fuel storage, vehicular and pedestrian access, car and cycle parking, landscaping, sustainable drainage system, other associated works, community garden \(including growing space, orchard, informal recreation, learning space and multi\-use site hub building of up to 500 sq m GIA\) all to be delivered in phases \(each phase being a separate and severable part of the development\)\. | United Kingdom | Outline planning application | approved |
| Koolhovenlaan 1, Schiphol\-Rijk, gemeente Haarlemmermeer | None | Hoogheemraadschap van Rijnland | 362935 | Water\-activity permit for excavation, temporary construction pits and trenches, and horizontal drains, for installation of stormwater and wastewater sewers associated with data centre AMS11\. | Netherlands | water permit | approved |
| Flevoweg–Tussenweg, Agriport A7, Middenmeer | None | Municipality of Hollands Kroon | Z\-578805 | Application to construct a data centre \(phase 1\); the application was withdrawn\. | Netherlands | Planning application | withdrawn |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| site\_address | text |
| applicant | text |
| authority | text |
| application\_reference | text |
| description | text |
| country | text |
| record\_type | text |
| status | text |
| status\_detail | text |
| submitted\_date | text |
| decision\_date | text |
| key\_dates | text |
| qualifying\_date | text |
| recency\_basis | text |
| floor\_area | text |
| mw\_it\_load | text |
| url | text |
| supporting\_url | text |
| notes | text |
| collected\_at | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["saved0"]
  n1["prepare"]
  n2["tables"]
  n3["main"]
  n1 --> n2
  n2 --> n3
  n0 --> n1
  n0 --> n1
```

- **saved0**: Read the existing saved worksheet without contacting any sources\.
- **prepare**: Copy the saved sample and sort it for public reading without refreshing sources\.
- **tables**: Keep the saved worksheets separate in the public workbook\.
- **main**: Existing saved sample records\.

## Version history

- 2026-11-13T15:57:43.085349Z: v1: Make the saved sample available for a neutral public page without new collection\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/data-centre-planning-and-permit-records-sample-6fcb53dc7b71?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
