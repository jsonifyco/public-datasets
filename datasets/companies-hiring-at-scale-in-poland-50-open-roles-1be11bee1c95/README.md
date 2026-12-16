# Companies Hiring at Scale in Poland \(50\+ Open Roles\)

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

A published dataset of 96 companies advertising at least 50 jobs on one public source, with counts from Pracuj\.pl, Indeed Poland, and accessible company careers pages\. The publication timestamp does not establish when the job listings were observed\.

[Get the full dataset for free](https://www.jsonify.com/datasets/companies-hiring-at-scale-in-poland-50-open-roles-1be11bee1c95?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-11-16T09:36:41.296141Z

## The brief

> I need this data: A published dataset of 96 companies advertising at least 50 jobs on one public source, with counts from Pracuj\.pl, Indeed Poland, and accessible company careers pages\. The publication timestamp does not establish when the job listings were observed\.

Summary from the public dataset description.

## Companies Hiring at Scale in Poland \(50\+ Open Roles\) / companies

96 total rows · 50 sampled · Output revision 3
Published: 2026-11-16T09:36:41.296141Z · Producing pipeline version: Unknown

[CSV sample](outputs/bf9089355748/companies-1701cfb023a1/sample.csv) · [JSON sample](outputs/bf9089355748/companies-1701cfb023a1/sample.json) · [Schema](outputs/bf9089355748/companies-1701cfb023a1/schema.json)

| company\_name | open\_roles\_total | website | pracuj\_count | most\_recent\_posting\_date | careers\_page\_url | pracuj\_source\_url | indeed\_source\_url |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Allianz | 168 | [https://allianz\.pl](<https://allianz.pl>) | 168 | 2026\-11\-13 | [https://allianz\.pl/kariera](<https://allianz.pl/kariera>) | [https://www\.pracuj\.pl/praca?eid=18801659%2C20001585%2C20005767%2C1074113895&amp;ct=1](<https://www.pracuj.pl/praca?eid=18801659%2C20001585%2C20005767%2C1074113895&amp;ct=1>) | [https://pl\.indeed\.com/jobs?q=company%3A%22Allianz%22&amp;l=Polska](<https://pl.indeed.com/jobs?q=company%3A%22Allianz%22&amp;l=Polska>) |
| Astek | 70 | [https://astek\.pl/](<https://astek.pl/>) | 70 | 2026\-11\-13 | [https://astek\.pl/kariera/](<https://astek.pl/kariera/>) | [https://www\.pracuj\.pl/praca?eid=20006857&amp;ct=1](<https://www.pracuj.pl/praca?eid=20006857&amp;ct=1>) | [https://pl\.indeed\.com/jobs?q=company%3A%22Astek%22&amp;l=Polska](<https://pl.indeed.com/jobs?q=company%3A%22Astek%22&amp;l=Polska>) |
| Audiofon | 64 | [https://audiofon\.com\.pl/](<https://audiofon.com.pl/>) | 64 | 2026\-11\-13 | [https://audiofon\.com\.pl/kariera\-oferty](<https://audiofon.com.pl/kariera-oferty>) | [https://www\.pracuj\.pl/praca?eid=20289239&amp;ct=1](<https://www.pracuj.pl/praca?eid=20289239&amp;ct=1>) | [https://pl\.indeed\.com/jobs?q=company%3A%22Audiofon%22&amp;l=Polska](<https://pl.indeed.com/jobs?q=company%3A%22Audiofon%22&amp;l=Polska>) |
| Budimex | 71 | [https://www\.budimex\.pl](<https://www.budimex.pl>) | 71 | 2026\-11\-13 | [https://budimex\.pl/kariera/oferty\-pracy/](<https://budimex.pl/kariera/oferty-pracy/>) | [https://www\.pracuj\.pl/praca?eid=15983330&amp;ct=1](<https://www.pracuj.pl/praca?eid=15983330&amp;ct=1>) | [https://pl\.indeed\.com/jobs?q=company%3A%22Budimex%22&amp;l=Polska](<https://pl.indeed.com/jobs?q=company%3A%22Budimex%22&amp;l=Polska>) |
| CALZ POLSKA | 77 | [https://calzpolska\.kariera\.pro/](<https://calzpolska.kariera.pro/>) | 77 | 2026\-11\-13 | [https://calzpolska\.kariera\.pro/](<https://calzpolska.kariera.pro/>) | [https://www\.pracuj\.pl/praca?eid=20013948&amp;ct=1](<https://www.pracuj.pl/praca?eid=20013948&amp;ct=1>) | [https://pl\.indeed\.com/jobs?q=company%3A%22CALZ\+POLSKA%22&amp;l=Polska](<https://pl.indeed.com/jobs?q=company%3A%22CALZ+POLSKA%22&amp;l=Polska>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| company\_name | text |
| open\_roles\_total | bigint |
| website | text |
| pracuj\_count | bigint |
| most\_recent\_posting\_date | text |
| careers\_page\_url | text |
| pracuj\_source\_url | text |
| indeed\_source\_url | text |
| profile\_url | text |
| company\_domain | text |
| industry | jsonb |
| example\_job\_titles | jsonb |
| top\_3\_job\_functions | jsonb |
| top\_locations | jsonb |
| pracuj\_distinct\_job\_groups | bigint |
| remote\_share | double precision |
| hybrid\_share | double precision |
| scraped\_at | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["employers"]
  n1["candidates"]
  n2["company"]
  n3["deduplicate"]
  n4["companies"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n0 --> n1
  n0 --> n1
```

- **employers**: Public employer\-profile candidates discovered from Pracuj, with observed directory counts\.
- **candidates**: Use the saved public employer directory candidates for this one\-off Poland sample\.
- **company**: Read each employer profile and every Poland\-filtered Pracuj results page, then check public Indeed and easy careers links\.
- **deduplicate**: Deduplicate exact normalized company names and official domains, then rank by highest source count\.
- **companies**: Companies with at least 50 Poland\-only public job postings on one available source\.

## Version history

- 2026-11-13T17:55:21.686527Z: v1: Build a one\-off Poland hiring snapshot with separate source counts, job examples and locations\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/companies-hiring-at-scale-in-poland-50-open-roles-1be11bee1c95?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
