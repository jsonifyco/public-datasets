# Mexico Hiring by Employer

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Browse job postings from public employer career sites and their application portals in Mexico\.

[Get the full dataset for free](https://www.jsonify.com/datasets/mexico-hiring-direct-employer-jobs-17c6a883dd27?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 3
- Last published: 2026-12-09T18:56:34.843441Z

## The brief

> I need this data: Browse job postings from public employer career sites and their application portals in Mexico\.

Summary from the public dataset description.

## Mexico Hiring by Employer / Open jobs

3,889 total rows · 50 sampled · Output revision 2
Published: 2026-12-09T18:56:34.843441Z · Producing pipeline version: 3

[CSV sample](outputs/9798a34d229e/open-jobs-c07b65a7ed7e/sample.csv) · [JSON sample](outputs/9798a34d229e/open-jobs-c07b65a7ed7e/sample.json) · [Schema](outputs/9798a34d229e/open-jobs-c07b65a7ed7e/schema.json)

| job\_title | city | employer | job\_url | employer\_type | job\_function | posted\_date | salary\_stated |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ASESOR DE VENTAS | Ramos Arizpe | Coppel | [https://fa\-eqwz\-saasfaprod1\.fa\.ocs\.oraclecloud\.com/hcmUI/CandidateExperience/es/sites/CX\_1/job/379235](<https://fa-eqwz-saasfaprod1.fa.ocs.oraclecloud.com/hcmUI/CandidateExperience/es/sites/CX_1/job/379235>) | retail | Sales | 2026\-12\-08 | None |
| GERENTE DE SERVICIOS FINANCIEROS | None | Coppel | [https://fa\-eqwz\-saasfaprod1\.fa\.ocs\.oraclecloud\.com/hcmUI/CandidateExperience/es/sites/CX\_1/job/378304](<https://fa-eqwz-saasfaprod1.fa.ocs.oraclecloud.com/hcmUI/CandidateExperience/es/sites/CX_1/job/378304>) | retail | Finance &amp; Accounting | 2026\-12\-04 | None |
| LM162: Security Operations Agent | Villahermosa | FedEx | [https://fedex\.wd1\.myworkdayjobs\.com/FXE\-LAC\_External\_Career\_Site/job/FXE\-LACMXVSAAVSAA\-VILLAHERMOSA/LM162\-\-Security\-Operations\-Agent\_RC789502\-1](<https://fedex.wd1.myworkdayjobs.com/FXE-LAC_External_Career_Site/job/FXE-LACMXVSAAVSAA-VILLAHERMOSA/LM162--Security-Operations-Agent_RC789502-1>) | logistics | Operations | 2026\-11\-26 | None |
| ASESOR DE VENTAS | General Escobedo | Coppel | [https://fa\-eqwz\-saasfaprod1\.fa\.ocs\.oraclecloud\.com/hcmUI/CandidateExperience/es/sites/CX\_1/job/378630](<https://fa-eqwz-saasfaprod1.fa.ocs.oraclecloud.com/hcmUI/CandidateExperience/es/sites/CX_1/job/378630>) | retail | Sales | 2026\-12\-07 | None |
| ASESOR DE VENTAS | Saltillo | Coppel | [https://fa\-eqwz\-saasfaprod1\.fa\.ocs\.oraclecloud\.com/hcmUI/CandidateExperience/es/sites/CX\_1/job/379670](<https://fa-eqwz-saasfaprod1.fa.ocs.oraclecloud.com/hcmUI/CandidateExperience/es/sites/CX_1/job/379670>) | retail | Sales | 2026\-12\-09 | None |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| job\_title | text |
| city | text |
| employer | text |
| job\_url | text |
| employer\_type | text |
| job\_function | text |
| posted\_date | text |
| salary\_stated | text |
| scraped\_at | text |
| seniority | text |
| state | text |
| work\_mode | text |

## Mexico Hiring by Employer / Employer summary

40 total rows · 10 sampled · Output revision 2
Published: 2026-12-09T18:56:34.843441Z · Producing pipeline version: 3

[CSV sample](outputs/9798a34d229e/employer-summary-33b1dbbe6b34/sample.csv) · [JSON sample](outputs/9798a34d229e/employer-summary-33b1dbbe6b34/sample.json) · [Schema](outputs/9798a34d229e/employer-summary-33b1dbbe6b34/schema.json)

| coverage\_status | employer | employer\_type | open\_roles\_count | top\_cities | top\_functions |
| --- | --- | --- | --- | --- | --- |
| Checked | Capgemini | IT services | 97 | Aguascalientes \(93\); Guadalajara \(4\) | IT &amp; Software \(29\); Manufacturing \(3\); Operations \(3\); Quality \(3\); Sales \(2\) |
| Checked | Mercado Libre | retail | 73 | Ciudad de México \(56\); Guadalajara \(9\); Monterrey \(3\); Cancún \(1\); Mérida \(1\) | Shipping \(25\); Facilities &amp; Maintenance \(12\); Sales \(8\); Operations \(6\); Engineering \(4\) |
| Checked | HSBC México | bank | 25 | Tijuana \(4\); Guadalajara \(3\); Monterrey \(3\); Reynosa \(3\); Zapopan \(3\) | Sales \(7\); Customer Service \(1\) |
| Partial | Nestlé México | manufacturing | 47 | Ciudad de México \(19\); Silao \(9\); Cuautitlán \(7\); Toluca \(4\); Guadalajara JAL \(3\) | Sales \(5\); Facilities &amp; Maintenance \(4\); Engineering \(3\); Marketing \(3\); Administration \(1\) |
| Partial | DHL | logistics | 116 | Ciudad de México \(21\); Cuautitlán Izcalli \(21\); Monterrey \(9\); Tlaquepaque \(8\); Guadalajara \(6\) | Operations \(53\); Logistics &amp; Supply Chain \(29\); Sales \(5\); Facilities &amp; Maintenance \(4\); Human Resources \(4\) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| coverage\_status | text |
| employer | text |
| employer\_type | text |
| open\_roles\_count | integer |
| top\_cities | text |
| top\_functions | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["employer#95;panel"]
  n1["enumerate#95;postings"]
  n2["balance#95;sources"]
  n3["verify#95;postings"]
  n4["summarize"]
  n5["select#95;worksheet"]
  n6["Open jobs"]
  n7["Employer summary"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n5 --> n7
```

- **employer\_panel**: Set the target employer panel and its publicly accessible career routes\.
- **enumerate\_postings**: Read public employer career listings and track where their coverage could not be verified\.
- **balance\_sources**: Interleave employers before opening eligible job details\.
- **verify\_postings**: Confirm publication dates and Mexico locations, then normalize useful job fields from the employer posting\.
- **summarize**: Deduplicate verified postings and compute each employer’s counts, top cities and functions\.
- **select\_worksheet**: Send posting records and employer counts to their respective worksheets\.
- **Open jobs**: Current Mexico postings with verifiable dates and direct employer links\.
- **Employer summary**: Volume, top functions and cities, and coverage status for each target employer\.

## Version history

- 2026-12-09T16:03:44.483890Z: v1: Use the approved 28\-employer sample and label the other 12 employers as not checked\. Flag partial searches so missing coverage is clear\.
- 2026-12-09T18:24:20.356097Z: v2: Added verified Mexico job postings from more employer career sites, including Konecta and Estafeta\. The employer summary keeps the existing fields and flags when a count is incomplete\.
- 2026-12-09T18:44:26.154000Z: v3: Distinguished missing dated listings from verified empty employer results in the summary\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/mexico-hiring-direct-employer-jobs-17c6a883dd27?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
