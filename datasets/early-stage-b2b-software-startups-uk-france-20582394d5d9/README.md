# Early\-Stage B2B Software Startups in the UK and France

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

A directory of early\-stage B2B software startups in the UK and France, with company, founder, financing, product and sourcing fields\.

[Get the full dataset for free](https://www.jsonify.com/datasets/early-stage-b2b-software-startups-uk-france-20582394d5d9?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 2
- Last published: 2026-12-05T12:45:38.731737Z

## The brief

> I need this data: A directory of early\-stage B2B software startups in the UK and France, with company, founder, financing, product and sourcing fields\.

Summary from the public dataset description.

## UK and French startup sourcing / companies

208 total rows · 50 sampled · Output revision 2
Published: 2026-12-05T12:45:38.731737Z · Producing pipeline version: 2

[CSV sample](outputs/ef5d1d290f06/companies-1701cfb023a1/sample.csv) · [JSON sample](outputs/ef5d1d290f06/companies-1701cfb023a1/sample.json) · [Schema](outputs/ef5d1d290f06/companies-1701cfb023a1/schema.json)

| company\_name | website | hq\_country | domain | hq\_city | year\_founded | linkedin\_url | founder\_names |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2501 | [https://www\.2501\.ai/](<https://www.2501.ai/>) | France | 2501\.ai | Paris | 2024 | [https://www\.linkedin\.com/company/2501\-ai](<https://www.linkedin.com/company/2501-ai>) | \["Alexandre Pereira", "Alex Zhuk"\] |
| Achille\.ai | [https://www\.achille\.ai/](<https://www.achille.ai/>) | France | achille\.ai | Paris | 2024 | [https://www\.linkedin\.com/company/achilleai](<https://www.linkedin.com/company/achilleai>) | \["Florian Boret", "Jean\-Christophe Bos"\] |
| Actable AI | [https://actable\.ai](<https://actable.ai>) | United Kingdom | actable\.ai | London | 2020 | [https://www\.linkedin\.com/company/actable\-ai](<https://www.linkedin.com/company/actable-ai>) | \["Armen Poghosyan", "Trung Huynh"\] |
| AdvisoryAI | [https://advisoryai\.com](<https://advisoryai.com>) | United Kingdom | advisoryai\.com | London | 2023 | [https://www\.linkedin\.com/company/advisoryai](<https://www.linkedin.com/company/advisoryai>) | \["Alan Gurung", "Roshan Tamil Sellvan"\] |
| AEMS | [https://aems\.ai/](<https://aems.ai/>) | United Kingdom | aems\.ai | London | 2020 | [https://www\.linkedin\.com/company/aems\-ai](<https://www.linkedin.com/company/aems-ai>) | \["William Weam Aridi"\] |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| company\_name | text |
| website | text |
| hq\_country | text |
| domain | text |
| hq\_city | text |
| year\_founded | integer |
| linkedin\_url | text |
| founder\_names | jsonb |
| founder\_profile\_urls | jsonb |
| founder\_background | text |
| has\_technical\_founder | boolean |
| has\_experienced\_founder | boolean |
| headcount | jsonb |
| inferred\_stage | text |
| total\_raised | text |
| latest\_round\_type | text |
| latest\_round\_size | text |
| latest\_round\_date | text |
| known\_investors | jsonb |
| is\_spinout | boolean |
| parent\_organisation | text |
| one\_line\_description | text |
| extended\_description | text |
| category | text |
| target\_customer | text |
| industry | text |
| tech\_keywords | jsonb |
| future\_of\_compute\_relevance | text |
| patents | jsonb |
| notable\_customers | jsonb |
| arr\_band | text |
| customer\_count | jsonb |
| discovery\_sources | jsonb |
| evidence\_snippet | text |
| first\_seen | text |
| last\_updated | text |
| relevance\_score | double precision |
| fit\_status | text |
| fit\_rationale | text |
| public\_financing\_source\_passages | jsonb |
| direct\_profile\_lookup\_status | text |
| web\_financing\_observations | jsonb |
| provider\_financing\_observations | jsonb |
| founder\_assessment\_names | jsonb |
| founder\_provider\_profiles | jsonb |
| financing\_note | text |
| primary\_discovery\_source | text |
| founder\_evidence\_unknown | boolean |
| field\_sources | jsonb |
| provider\_fields | jsonb |
| source\_concentration\_status | text |
| relevance\_score\_absolute | integer |
| score\_basis | text |
| operating\_presence\_evidence | text |
| other\_reported\_financing | jsonb |
| registry\_id | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["paris"]
  n1["previous#95;enrichment"]
  n2["discovery#95;pages"]
  n3["cohorts"]
  n4["discover"]
  n5["merge"]
  n6["screen"]
  n7["allowance"]
  n8["provider"]
  n9["qualify"]
  n10["balance"]
  n11["companies"]
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n6 --> n7
  n7 --> n8
  n8 --> n9
  n9 --> n10
  n10 --> n11
  n0 --> n3
  n1 --> n3
  n2 --> n3
  n2 --> n3
  n0 --> n5
  n1 --> n5
```

- **paris**: Existing Paris startup directory
- **previous\_enrichment**: Prior domain\-keyed Data API observations
- **discovery\_pages**: Discovery pages and country searches
- **cohorts**: Select French and UK accelerator and spinout directories\.
- **discover**: Read each cohort and extract startup links with verbatim descriptions\.
- **merge**: Combine accelerator mentions by company website before paid enrichment\.
- **screen**: Verify the live product and research operations, legal status, founders and investment history\.
- **allowance**: Pass every screened domain to budget\-limited enrichment\.
- **provider**: Read firmographics and founder experience for independently screened domains\.
- **qualify**: Keep only evidence\-backed fit or borderline companies and label provider\-derived facts\.
- **balance**: Balance verified companies by country and primary discovery publisher\.
- **companies**: sink

## Version history

- 2026-12-04T15:35:21.222956Z: v1: Distinguish assessed founders from Aviato’s reported roster and preserve investor corroboration\.
- 2026-12-04T23:30:39.698022Z: v2: Expand UK and French sourcing and reconcile founder, funding and eligibility evidence before selecting up to 300 companies\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/early-stage-b2b-software-startups-uk-france-20582394d5d9?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
