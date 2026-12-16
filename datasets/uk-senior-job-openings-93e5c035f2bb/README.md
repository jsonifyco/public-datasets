# UK Senior Job Openings

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

A sample of senior and leadership job openings in the UK, with links to original listings\.

[Get the full dataset for free](https://www.jsonify.com/datasets/uk-senior-job-openings-93e5c035f2bb?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 3
- Last published: 2026-12-15T14:53:24.943033Z

## The brief

> I need this data: A sample of senior and leadership job openings in the UK, with links to original listings\.

Summary from the public dataset description.

## UK Senior Job Openings / jobs

1,332 total rows · 50 sampled · Output revision 3
Published: 2026-12-15T14:53:24.943033Z · Producing pipeline version: 3

[CSV sample](outputs/667cce287945/jobs-5d9a17cb70b9/sample.csv) · [JSON sample](outputs/667cce287945/jobs-5d9a17cb70b9/sample.json) · [Schema](outputs/667cce287945/jobs-5d9a17cb70b9/schema.json)

| job\_title | company\_name | location | salary\_min | salary\_currency | salary\_max | salary\_period | apply\_url |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Employment Tax Senior Manager \- Tax Advisory | None | London | None | None | None | None | [https://www\.morganmckinley\.com/uk/jobs/london/employment\-tax\-senior\-manager\-tax\-advisory/1105742](<https://www.morganmckinley.com/uk/jobs/london/employment-tax-senior-manager-tax-advisory/1105742>) |
| PR Account Director | Ogilvy | London | None | None | None | None | [https://www\.ogilvy\.com/careers/4722560005?gh\_jid=4722560005](<https://www.ogilvy.com/careers/4722560005?gh_jid=4722560005>) |
| Senior Associate, Video, UK | WPP Media | London | None | None | None | None | [https://job\-boards\.greenhouse\.io/wppmedia/jobs/5489206008](<https://job-boards.greenhouse.io/wppmedia/jobs/5489206008>) |
| Lead Copywriter | Pinterest | London | None | None | None | None | [https://www\.pinterestcareers\.com/jobs/?gh\_jid=8268344](<https://www.pinterestcareers.com/jobs/?gh_jid=8268344>) |
| Associate Director, Strategic Debt Finance | Lloyds Banking Group | London | None | None | None | None | [https://lbg\.wd3\.myworkdayjobs\.com/LBG\_Careers/job/London/XMLNAME\-\-Associate\-Director\-\-Strategic\-Debt\-Finance\_167078](<https://lbg.wd3.myworkdayjobs.com/LBG_Careers/job/London/XMLNAME--Associate-Director--Strategic-Debt-Finance_167078>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| job\_title | text |
| company\_name | text |
| location | text |
| salary\_min | double precision |
| salary\_currency | text |
| salary\_max | double precision |
| salary\_period | text |
| apply\_url | text |
| source\_url | text |
| company\_website | text |
| function | text |
| seniority\_level | text |
| employment\_type | text |
| work\_mode | text |
| posted\_date | text |
| first\_seen\_date | text |
| recruiter\_name | text |
| description\_snippet | text |
| posting\_source\_kind | text |
| source\_type | text |

## UK Senior Job Openings / coverage

38 total rows · 10 sampled · Output revision 3
Published: 2026-12-15T14:53:24.943033Z · Producing pipeline version: 3

[CSV sample](outputs/667cce287945/coverage-c3a3091b9d32/sample.csv) · [JSON sample](outputs/667cce287945/coverage-c3a3091b9d32/sample.json) · [Schema](outputs/667cce287945/coverage-c3a3091b9d32/schema.json)

| category | measure | total | share\_percent | as\_of | note |
| --- | --- | --- | --- | --- | --- |
| source\_type | Greenhouse | 439 | 32\.96 | 2026\-12\-15 | None |
| function | tech/software | 338 | 25\.38 | 2026\-12\-15 | None |
| seniority\_level | head | 102 | 7\.66 | 2026\-12\-15 | None |
| seniority\_level | vp | 37 | 2\.78 | 2026\-12\-15 | None |
| function | data | 189 | 14\.19 | 2026\-12\-15 | None |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| category | text |
| measure | text |
| total | integer |
| share\_percent | double precision |
| as\_of | text |
| note | text |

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
- 2026-12-15T10:09:13.772824Z: v2: Add corporate career boards and five recruitment sources, normalize stated salary periods and expand the coverage sheet\.
- 2026-12-15T14:46:42.746827Z: v3: Added HR roles and HiringCafe listings to the weekly UK jobs sample and coverage report\. Removed repeated Michael Page referral links and corrected some engineering labels\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/uk-senior-job-openings-93e5c035f2bb?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
