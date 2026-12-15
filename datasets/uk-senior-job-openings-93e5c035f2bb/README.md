# UK Senior Job Openings

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

A sample of senior and leadership job openings in the UK, with links to original listings\.

[Get the full dataset for free](https://www.jsonify.com/datasets/uk-senior-job-openings-93e5c035f2bb?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 1
- Last published: 2026-12-14T10:43:00.683315Z

## The brief

> I need this data: A sample of senior and leadership job openings in the UK, with links to original listings\.

Summary from the public dataset description.

## UK Senior Job Openings / jobs

752 total rows · 50 sampled · Output revision 1
Published: 2026-12-14T10:43:00.683315Z · Producing pipeline version: 1

[CSV sample](outputs/667cce287945/jobs-5d9a17cb70b9/sample.csv) · [JSON sample](outputs/667cce287945/jobs-5d9a17cb70b9/sample.json) · [Schema](outputs/667cce287945/jobs-5d9a17cb70b9/schema.json)

| apply\_url | company\_name | company\_website | description\_snippet | employment\_type | first\_seen\_date | function | job\_title |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [https://job\-boards\.greenhouse\.io/hugeinc/jobs/8268862](<https://job-boards.greenhouse.io/hugeinc/jobs/8268862>) | HugeInc | [https://hugeinc\.com](<https://hugeinc.com>) | Location: This position is hybrid in London, United Kingdom\. This role requires travel across EMEA, including the client meetings, industry events, and relationship\-building activities that support enterprise growth\. The role\. Huge is accelerating its growth across EMEA and is looking for a growth l | None | 2026\-12\-14 | marketing | Director, Growth |
| [https://jobs\.ashbyhq\.com/multiverse/792a7c47\-0f41\-4f29\-97d2\-6912ab6b03de/application](<https://jobs.ashbyhq.com/multiverse/792a7c47-0f41-4f29-97d2-6912ab6b03de/application>) | Multiverse | [https://multiverse\.io](<https://multiverse.io>) | Every team has AI\. Few have mastered it\. Humans were built to adapt, but AI is now moving faster than most workforces can\. Multiverse is the AI adoption layer: the missing link between the AI tools that companies have invested in and the people expected to use them\. Our ambition is to put AI capabil | contract | 2026\-12\-14 | data | AI \- Workshop Lead |
| [https://job\-boards\.greenhouse\.io/tide/jobs/8229886003](<https://job-boards.greenhouse.io/tide/jobs/8229886003>) | Careers at Tide | [https://tide\.co](<https://tide.co>) | A BOUT TIDE At Tide, we help SMEs save time and money in the running of their businesses by not only offering business accounts and related finance and admin services, but also a comprehensive set of highly usable and connected administrative solutions, from invoicing to accounting\. Tide is transfor | None | 2026\-12\-14 | tech/software | Senior Staff Software Engineer, Agentic Platform |
| [https://job\-boards\.greenhouse\.io/graphcore/jobs/8605788002](<https://job-boards.greenhouse.io/graphcore/jobs/8605788002>) | Graphcore | [https://graphcore\.ai](<https://graphcore.ai>) | About Graphcore Graphcore is one of the world’s leading innovators in Artificial Intelligence compute\. It is developing hardware, software and systems infrastructure that will unlock the next generation of AI breakthroughs and power the widespread adoption of AI solutions across every industry\. As p | None | 2026\-12\-14 | tech/software | Principal Software Architect |
| [https://jobs\.ashbyhq\.com/airwallex/17fa30b4\-c813\-461a\-acff\-f2f2e23c31d6/application](<https://jobs.ashbyhq.com/airwallex/17fa30b4-c813-461a-acff-f2f2e23c31d6/application>) | Airwallex | [https://airwallex\.com](<https://airwallex.com>) | ABOUT AIRWALLEX Airwallex is the AI\-native financial operating system for a real\-time, intelligent economy\. More than 675,000 businesses, including McLaren Racing, Qantas, SHEIN, and TikTok, use us, directly or through our platform partners, to run their financial operations or build and monetize fi | None | 2026\-12\-14 | tech/software | Engineering Director, Payments Platform |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| apply\_url | text |
| company\_name | text |
| company\_website | text |
| description\_snippet | text |
| employment\_type | text |
| first\_seen\_date | text |
| function | text |
| job\_title | text |
| location | text |
| posted\_date | text |
| posting\_source\_kind | text |
| recruiter\_name | text |
| salary\_currency | text |
| salary\_max | double precision |
| salary\_min | double precision |
| salary\_period | text |
| seniority\_level | text |
| source\_type | text |
| source\_url | text |
| work\_mode | text |

## UK Senior Job Openings / coverage

21 total rows · 10 sampled · Output revision 1
Published: 2026-12-14T10:43:00.683315Z · Producing pipeline version: 1

[CSV sample](outputs/667cce287945/coverage-c3a3091b9d32/sample.csv) · [JSON sample](outputs/667cce287945/coverage-c3a3091b9d32/sample.json) · [Schema](outputs/667cce287945/coverage-c3a3091b9d32/schema.json)

| as\_of | category | measure | note | share\_percent | total |
| --- | --- | --- | --- | --- | --- |
| 2026\-12\-14 | seniority\_level | c\-level | None | 0\.27 | 2 |
| 2026\-12\-14 | Sample | Postings | None | 100 | 752 |
| 2026\-12\-14 | Sample | Employers represented directly | None | None | 104 |
| 2026\-12\-14 | seniority\_level | director | None | 14\.89 | 112 |
| 2026\-12\-14 | Sample | Employers checked | Employers checked counts successful direct board reads\. Recruitment and executive search pages may withhold the client; anonymous listings are distinct by URL\. City unavailable: United Kingdom\. Blank fields are unconfirmed\. Pay coverage counts identified GBP amounts as displayed, without annualisation, not benefits or estimates; other formats may be missed\. | None | 161 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| as\_of | text |
| category | text |
| measure | text |
| note | text |
| share\_percent | double precision |
| total | integer |

## How the pipeline works

```mermaid
flowchart LR
  n0["searches"]
  n1["adverts"]
  n2["boards"]
  n3["openings"]
  n4["snapshot"]
  n5["tables"]
  n6["jobs#95;rows"]
  n7["jobs"]
  n8["coverage#95;rows"]
  n9["coverage"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n6 --> n7
  n8 --> n9
  n5 --> n8
  n5 --> n6
```

- **searches**: Select public executive assignments and recruitment searches alongside company boards\.
- **adverts**: Select senior listings from each search’s first page for direct verification\.
- **boards**: Choose public company boards across finance, technology, media, retail and agencies\.
- **openings**: Read each public board, checking UK location, job title, department and stated pay\.
- **snapshot**: Remove duplicates, remember first observations and calculate coverage for the published sample\.
- **tables**: Separate current vacancies from the weekly coverage note\.
- **jobs\_rows**: Prepare one row per unique vacancy\.
- **jobs**: sink
- **coverage\_rows**: Prepare counts and shares for this snapshot\.
- **coverage**: sink

## Version history

- 2026-12-14T10:40:39.027986Z: v1: Combine UK senior jobs from direct employer boards and recruitment firms, with a coverage sheet\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/uk-senior-job-openings-93e5c035f2bb?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
