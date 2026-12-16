# Job Postings and Stated Salaries

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Job postings and stated salaries with source links, salary periods, and annualised pay fields\.

[Get the full dataset for free](https://www.jsonify.com/datasets/job-postings-and-stated-salaries-09031248db8e?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 2
- Last published: 2026-11-10T23:01:24.664973Z

## The brief

> I need this data: Job postings and stated salaries with source links, salary periods, and annualised pay fields\.

Summary from the public dataset description.

## ValuMe stated\-salary job benchmarks / Jobs

454 total rows · 50 sampled · Output revision 3
Published: 2026-11-10T23:01:24.664973Z · Producing pipeline version: Unknown

[CSV sample](outputs/2bc6358e576d/jobs-2f17a0f8d518/sample.csv) · [JSON sample](outputs/2bc6358e576d/jobs-2f17a0f8d518/sample.json) · [Schema](outputs/2bc6358e576d/jobs-2f17a0f8d518/schema.json)

| title | company | country | annualised\_salary\_min | annualised\_salary\_max | salary\_min | currency | salary\_max |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Data Analyst | Orizon GmbH | DE | 60000 | 85000 | 60000 | EUR | 85000 |
| Senior Data Analyst \(m/w/d\) | Vereinigte Hagelversicherung VVaG | DE | 45000 | 70000 | 45000 | EUR | 70000 |
| Senior Frontend Engineering Expert \(w/m/d\) | ING Deutschland | DE | 70000 | 90000 | 70000 | EUR | 90000 |
| Senior Marketing Manager:in B2B\-Software \(m/w/d\) | KontextWork | DE | 50000 | 68000 | 50000 | EUR | 68000 |
| Full‑Stack Product Engineer \(m/w/d\) | GermanTechJobs Talents | DE | 70000 | 100000 | 70000 | EUR | 100000 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| company | text |
| country | text |
| annualised\_salary\_min | double precision |
| annualised\_salary\_max | double precision |
| salary\_min | double precision |
| currency | text |
| salary\_max | double precision |
| seniority | text |
| work\_arrangement | text |
| posted\_date | text |
| source | text |
| salary\_basis | text |
| salary\_evidence | text |
| annualisation\_basis | text |
| collected\_at | text |
| compensation\_notes | text |
| employer\_job\_url | text |
| location | text |
| period | text |
| role\_family | text |
| salary\_evidence\_url | text |
| salary\_payments\_per\_year | numeric |
| salary\_period\_evidence | text |
| skills | jsonb |
| source\_urls | jsonb |
| url | text |
| canonical\_job\_id | text |
| job\_id | text |
| requisition\_id | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["seed#95;jobs"]
  n1["plan"]
  n2["discover"]
  n3["candidates"]
  n4["details"]
  n5["deduplicate"]
  n6["assess#95;duplicates"]
  n7["select#95;jobs"]
  n8["Jobs"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n6 --> n7
  n7 --> n8
  n0 --> n1
  n0 --> n1
```

- **seed\_jobs**: The original sample supplies all source domains and seed links\. Every job is recollected; old salary values are never reused\.
- **plan**: Build discovery tasks for every source in the saved sample and five UK role searches\.
- **discover**: Read live salary\-board inventories, Reed search pages, and public search results for the remaining sample sources\.
- **candidates**: Combine freshly discovered links with the sample seeds, remove repeated URLs, and interleave sources for balanced checking\.
- **details**: Reopen each exact posting, reject estimated or undisclosed pay, and capture the advertised salary, skills and identity evidence\.
- **deduplicate**: Identify bounded duplicate candidates using employer, country, exact references, titles, locations and description overlap\.
- **assess\_duplicates**: Resolve each potential duplicate using matching distinctive source facts, preserving ambiguous or genuinely different vacancies\.
- **select\_jobs**: Merge verified reposts, retain their source links and compensation differences, and select the requested balanced sample\.
- **Jobs**: Distinct current jobs with stated salary, raw and annualised pay, and source evidence\.

## Version history

- 2026-11-10T18:57:24.094216Z: v1: Added a saved all\-source job collection with stated\-salary checks, raw and annualised pay, skills and cross\-board duplicate handling\.
- 2026-11-10T23:00:38.963775Z: v2: Excludes paid training programmes, corrects salary and location conflicts, and merges corroborated reposts while preserving distinct jobs and source links\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/job-postings-and-stated-salaries-09031248db8e?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
