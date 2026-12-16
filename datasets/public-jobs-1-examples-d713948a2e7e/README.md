# Public Job Board Examples

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

A one\-time sample of public job postings with neutral role titles, structured job facts and source links\.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-jobs-1-examples-d713948a2e7e?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-12-15T14:18:34.973917Z

## The brief

> I need this data: A one\-time sample of public job postings with neutral role titles, structured job facts and source links\.

Summary from the public dataset description.

## Public jobs 1 examples / jobs

15 total rows · 10 sampled · Output revision 1
Published: 2026-12-15T14:18:34.973917Z · Producing pipeline version: 1

[CSV sample](outputs/633ec77509a0/jobs-5d9a17cb70b9/sample.csv) · [JSON sample](outputs/633ec77509a0/jobs-5d9a17cb70b9/sample.json) · [Schema](outputs/633ec77509a0/jobs-5d9a17cb70b9/schema.json)

| title | source\_url | employment\_type | work\_arrangement | experience\_min\_years | experience\_max\_years | posted\_date | advertised\_expiry\_date |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Software Developer | [https://www\.jobbank\.gc\.ca/jobsearch/jobposting/50921564](<https://www.jobbank.gc.ca/jobsearch/jobposting/50921564>) | Full\-time | None | None | None | 2026\-12\-14 | 2026\-12\-28 |
| Data Analyst | [https://www\.stepstone\.de/stellenangebote\-\-Business\-Data\-Analyst\-m\-w\-d\-Berlin\-DKB\-Service\-GmbH\-\-14774018\-inline\.html](<https://www.stepstone.de/stellenangebote--Business-Data-Analyst-m-w-d-Berlin-DKB-Service-GmbH--14774018-inline.html>) | Full\-time | None | None | None | 2026\-12\-04 | 2026\-12\-19 |
| Customer Support Specialist | [https://www\.flexjobs\.com/remote\-jobs/part\-time](<https://www.flexjobs.com/remote-jobs/part-time>) | Part\-time | Remote | None | None | 2026\-12\-12 | 2026\-12\-23 |
| Designer | [https://career\.abilityjobs\.com/jobs/view/82350235/](<https://career.abilityjobs.com/jobs/view/82350235/>) | None | Hybrid | None | None | None | None |
| AI Platform Engineer | [https://builtin\.com/job/ai\-platform\-engineer\-ai\-platform/13366508](<https://builtin.com/job/ai-platform-engineer-ai-platform/13366508>) | Full\-time | None | None | None | 2026\-12\-15 | 2027\-01\-14 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| source\_url | text |
| employment\_type | text |
| work\_arrangement | text |
| experience\_min\_years | text |
| experience\_max\_years | text |
| posted\_date | text |
| advertised\_expiry\_date | text |
| source\_slug | text |
| source\_attribution | text |
| is\_featured | boolean |
| listing\_badge\_count | integer |

## How the pipeline works

```mermaid
flowchart LR
  n0["select#95;sources"]
  n1["collect#95;jobs"]
  n2["choose#95;examples"]
  n3["jobs"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

- **select\_sources**: Set the approved job boards and a bounded set of public role links or search pages\.
- **collect\_jobs**: Read approved public library operations and keep only neutral titles, safe links and structured job facts\.
- **choose\_examples**: Keep at most two different postings per board and report boards that have fewer safe examples\.
- **jobs**: A single table of up to two real public posting examples per requested board\.

## Version history

- 2026-12-15T14:11:17.343891Z: v1: Collect up to two public job examples per approved board, keeping neutral roles and selected structured job facts\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-jobs-1-examples-d713948a2e7e?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
