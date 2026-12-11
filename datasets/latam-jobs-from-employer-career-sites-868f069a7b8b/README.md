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

| company | countries | country | description | employer\_source\_url | employment\_type | job\_id | job\_url |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Amazon | \["Mexico"\] | Mexico | Program Manager interns receive training on implementing, maintaining, and growing strategic programs \(such as Subscribe &amp; Save, Deals, Prime\)\. You will collaborate with various internal stakeholders to | [https://www\.amazon\.jobs/en/search?country=MEX](<https://www.amazon.jobs/en/search?country=MEX>) | part\-time | amazon:10410587 | [https://www\.amazon\.jobs/en/jobs/10410587/program\-manager\-intern](<https://www.amazon.jobs/en/jobs/10410587/program-manager-intern>) |
| Mercado Libre | \["Brazil"\] | Brazil | None | [https://careers\-meli\.mercadolibre\.com/es/positions](<https://careers-meli.mercadolibre.com/es/positions>) | None | mercado\_libre:45845634 | [https://careers\-meli\.mercadolibre\.com/es/positions?id=45845634](<https://careers-meli.mercadolibre.com/es/positions?id=45845634>) |
| Amazon | \["Brazil"\] | Brazil | Our Reliability Maintenance Engineering \(RME\) team is central to Amazon's commitment to innovation\. As Amazon evolves and adapts, this team makes sure that the tools and technologies we use do as well\. | [https://www\.amazon\.jobs/en/search?country=BRA](<https://www.amazon.jobs/en/search?country=BRA>) | full\-time | amazon:10608864 | [https://www\.amazon\.jobs/en/jobs/10608864/senior\-maintenance\-technician\-night\-shift\-amazon\-reliability\-maintenance\-engineering\-intlrme](<https://www.amazon.jobs/en/jobs/10608864/senior-maintenance-technician-night-shift-amazon-reliability-maintenance-engineering-intlrme>) |
| Amazon | \["Costa Rica"\] | Costa Rica | Amazon\.com’s Buyer Risk Prevention \(BRP\) mission is to make Amazon the safest and most trusted place worldwide to transact online\. Amazon runs one of the most dynamic e\-commerce marketplaces in the world, | [https://www\.amazon\.jobs/en/search?country=CRI](<https://www.amazon.jobs/en/search?country=CRI>) | full\-time | amazon:10614182 | [https://www\.amazon\.jobs/en/jobs/10614182/business\-analyst\-buyer\-abuse\-data\-science](<https://www.amazon.jobs/en/jobs/10614182/business-analyst-buyer-abuse-data-science>) |
| Amazon | \["Brazil"\] | Brazil | A Amazon Transportation Services \(ATS\) busca um\(a\) Especialista de Pagamentos de Transportadores para atuar como responsável direto pela execução e controle do ciclo completo de pagamentos aos transportadores | [https://www\.amazon\.jobs/en/search?country=BRA](<https://www.amazon.jobs/en/search?country=BRA>) | full\-time | amazon:10537292 | [https://www\.amazon\.jobs/en/jobs/10537292/especialista\-em\-auditoria\-de\-fretes\-contas\-a\-pagar\-ats\-amazon\-transp\-services](<https://www.amazon.jobs/en/jobs/10537292/especialista-em-auditoria-de-fretes-contas-a-pagar-ats-amazon-transp-services>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| company | text |
| countries | jsonb |
| country | text |
| description | text |
| employer\_source\_url | text |
| employment\_type | text |
| job\_id | text |
| job\_url | text |
| location | text |
| locations | jsonb |
| posted\_date | text |
| source\_job\_id | text |
| team | text |
| title | text |
| workplace | text |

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
