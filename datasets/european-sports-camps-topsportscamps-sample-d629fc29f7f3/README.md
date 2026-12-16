# European Sports Camps \| Topsportscamps

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Explore 196 listed European kids’ and teens’ sports camp sessions, with details on sports, locations, dates, ages, prices and booking\. The published table does not provide a snapshot date\.

[Get the full dataset for free](https://www.jsonify.com/datasets/european-sports-camps-topsportscamps-sample-d629fc29f7f3?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 3
- Last published: 2026-11-09T06:30:10.521922Z

## The brief

> I need this data: Explore 196 listed European kids’ and teens’ sports camp sessions, with details on sports, locations, dates, ages, prices and booking\. The published table does not provide a snapshot date\.

Summary from the public dataset description.

## European youth sports camp comparison / camps

196 total rows · 50 sampled · Output revision 3
Published: 2026-11-09T06:30:10.521922Z · Producing pipeline version: 3

[CSV sample](outputs/8330c18adb3f/camps-0791d7813900/sample.csv) · [JSON sample](outputs/8330c18adb3f/camps-0791d7813900/sample.json) · [Schema](outputs/8330c18adb3f/camps-0791d7813900/schema.json)

| camp\_name | city\_venue | price | currency | age\_min | age\_max | booking\_url | organiser |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Stunt The Kids – July session | Jelgava — Sporta un atpūtas komplekss “Ideju Pilna Sala”, Aku ceļš 2A | 850 | EUR | 7 | 14 | [https://www\.facebook\.com/stuntthekids](<https://www.facebook.com/stuntthekids>) | GDMoto Stunt The Kids |
| Road to Benfica Campus — Autumn Edition | Benfica Campus, Seixal; tournament in the Lisbon region | 1960 | EUR | None | None | [https://www\.slbenfica\.pt/en\-us/atividades/road\-to\-benfica\-campus](<https://www.slbenfica.pt/en-us/atividades/road-to-benfica-campus>) | Sport Lisboa e Benfica |
| Campus MAX Residential | Autónoma de Madrid and Universidad Europea de Madrid, Madrid | 1940 | EUR | 9 | 17 | [https://campusexperienceformbuilder\-20114335218\.catalystserverless\.eu/app/?utm\_source=direct&amp;utm\_medium=](<https://campusexperienceformbuilder-20114335218.catalystserverless.eu/app/?utm_source=direct&amp;utm_medium=>) | Campus Experience Real Madrid Foundation |
| Campus ONE Residential | Autónoma de Madrid and Universidad Europea de Madrid, Madrid | 1375 | EUR | 9 | 17 | [https://campusexperienceformbuilder\-20114335218\.catalystserverless\.eu/app/?utm\_source=direct&amp;utm\_medium=](<https://campusexperienceformbuilder-20114335218.catalystserverless.eu/app/?utm_source=direct&amp;utm_medium=>) | Campus Experience Real Madrid Foundation |
| Summer Skills Basketball Camp \- Wk 1 | William Ellis School, Highgate Road, London NW5 1RN | 250 | GBP | 7 | 16 | None | London School of Basketball |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| camp\_name | text |
| city\_venue | text |
| price | double precision |
| currency | text |
| age\_min | integer |
| age\_max | integer |
| booking\_url | text |
| organiser | text |
| organiser\_url | text |
| sport | text |
| country | text |
| start\_date | text |
| end\_date | text |
| duration\_days | integer |
| residential | boolean |
| availability\_status | text |
| whats\_included | jsonb |
| collected\_at | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["organiser#95;pages"]
  n1["organisers"]
  n2["collect"]
  n3["pages"]
  n4["assemble"]
  n5["sessions"]
  n6["comparison"]
  n7["camps"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n6 --> n7
  n0 --> n1
  n0 --> n1
```

- **organiser\_pages**: Official organiser sample across seven countries, including current calendars and flagged historical camp pages\.
- **organisers**: Read the expanded official organiser panel across seven countries\.
- **collect**: Discover current camp detail links and prepare each organiser's supporting pages\.
- **pages**: Read camp details, supporting terms and image\-based prices directly from organisers\.
- **assemble**: Combine each programme's calendar, eligibility and price evidence without mixing organisers\.
- **sessions**: Extract dated youth packages with native prices, eligibility and explicit booking limitations\.
- **comparison**: Deduplicate packages, keep ended flags, and report upcoming coverage separately by country and organiser\.
- **camps**: Official European youth camp session packages; ended and uncertain availability remain flagged\.

## Version history

- 2026-11-06T19:44:04.257067Z: v1: Created the six\-organiser comparison sample and preserved the official Estonia registration form in booking links\.
- 2026-11-06T20:56:34.048619Z: v2: Expanded the sports camp comparison to 28 organisers across seven countries, including Latvia, Lithuania and Estonia\. Weekly refreshes retain ended camps and flag conflicting source dates\.
- 2026-11-09T06:16:22.761640Z: v3: Fixed reading of Pro\-Coaching course dates and full\-package prices when the organiser’s page uses an inline layout\.

## Recorded repairs

- 2026-11-09T06:09:25.589975Z: no change
- 2026-11-09T06:10:00.662452Z: no change
- 2026-11-09T06:10:51.630645Z: repaired
- 2026-11-09T06:16:30.635847Z: repaired

[Get the full dataset for free](https://www.jsonify.com/datasets/european-sports-camps-topsportscamps-sample-d629fc29f7f3?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
