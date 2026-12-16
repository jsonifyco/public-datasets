# Latin American Jobs from Employer Career Sites

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Latin American job vacancies from the career sites of Amazon, SAP, Mercado Libre and Globant\.

[Get the full dataset for free](https://www.jsonify.com/datasets/latam-jobs-from-employer-career-sites-868f069a7b8b?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-12-07T21:50:30.973376Z

## The brief

> I need this data: Latin American job vacancies from the career sites of Amazon, SAP, Mercado Libre and Globant\.

Summary from the public dataset description.

## LATAM jobs from employer career sites / openings

1,628 total rows · 50 sampled · Output revision 1
Published: 2026-12-07T21:50:30.973376Z · Producing pipeline version: 1

[CSV sample](outputs/0e39eb7d010c/openings-add875e192ed/sample.csv) · [JSON sample](outputs/0e39eb7d010c/openings-add875e192ed/sample.json) · [Schema](outputs/0e39eb7d010c/openings-add875e192ed/schema.json)

| title | company | location | country | countries | description | employer\_source\_url | employment\_type |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Program Manager Intern | Amazon | MX, DIF, Mexico City | Mexico | \["Mexico"\] | Program Manager interns receive training on implementing, maintaining, and growing strategic programs \(such as Subscribe &amp; Save, Deals, Prime\)\. You will collaborate with various internal stakeholders to | [https://www\.amazon\.jobs/en/search?country=MEX](<https://www.amazon.jobs/en/search?country=MEX>) | part\-time |
| Especialista de Riscos de Transportes | Mercado Libre | Sudeste,Brazil | Brazil | \["Brazil"\] | None | [https://careers\-meli\.mercadolibre\.com/es/positions](<https://careers-meli.mercadolibre.com/es/positions>) | None |
| Senior Maintenance Technician \(NIGHT SHIFT\), Amazon Reliability Maintenance Engineering \- IntlRME | Amazon | BR, RS, Nova Santa Rita | Brazil | \["Brazil"\] | Our Reliability Maintenance Engineering \(RME\) team is central to Amazon's commitment to innovation\. As Amazon evolves and adapts, this team makes sure that the tools and technologies we use do as well\. | [https://www\.amazon\.jobs/en/search?country=BRA](<https://www.amazon.jobs/en/search?country=BRA>) | full\-time |
| Business Analyst, Buyer Abuse Data Science | Amazon | CR, H, Heredia | Costa Rica | \["Costa Rica"\] | Amazon\.com’s Buyer Risk Prevention \(BRP\) mission is to make Amazon the safest and most trusted place worldwide to transact online\. Amazon runs one of the most dynamic e\-commerce marketplaces in the world, | [https://www\.amazon\.jobs/en/search?country=CRI](<https://www.amazon.jobs/en/search?country=CRI>) | full\-time |
| Especialista em Auditoria de Fretes \- Contas à Pagar, ATS \(Amazon Transp\. Services\) | Amazon | BR, SP, Sao Paulo | Brazil | \["Brazil"\] | A Amazon Transportation Services \(ATS\) busca um\(a\) Especialista de Pagamentos de Transportadores para atuar como responsável direto pela execução e controle do ciclo completo de pagamentos aos transportadores | [https://www\.amazon\.jobs/en/search?country=BRA](<https://www.amazon.jobs/en/search?country=BRA>) | full\-time |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| company | text |
| location | text |
| country | text |
| countries | jsonb |
| description | text |
| employer\_source\_url | text |
| employment\_type | text |
| job\_url | text |
| locations | jsonb |
| posted\_date | text |
| team | text |
| workplace | text |
| job\_id | text |
| source\_job\_id | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["plan#95;sources"]
  n1["collect"]
  n2["unique#95;jobs"]
  n3["openings"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

- **plan\_sources**: Identify employer country searches and discover job pages from Globant's career sitemap\.
- **collect**: Collect independently from each employer search or job page\.
- **unique\_jobs**: Keep one row per employer posting and retain all confirmed countries and locations\.
- **openings**: Current LATAM job postings from employer career sites\.

## Version history

- 2026-12-07T21:49:31.972267Z: v1: Added a refreshable list of Latin American openings from Amazon, SAP, Mercado Libre and Globant career sites, with direct job links\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/latam-jobs-from-employer-career-sites-868f069a7b8b?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
