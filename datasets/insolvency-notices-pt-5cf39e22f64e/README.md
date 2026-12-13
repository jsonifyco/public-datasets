# Portugal Insolvency Notices

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Public Citius insolvency notices with debtor, court, publication date and published deadline details\.

[Get the full dataset for free](https://www.jsonify.com/datasets/insolvency-notices-pt-5cf39e22f64e?action=get) — CSV or JSON · Email required

- Refresh: daily
- Active pipeline version: 13
- Last published: 2026-12-11T06:15:00.745443Z

## The brief

> I need this data: Public Citius insolvency notices with debtor, court, publication date and published deadline details\.

Summary from the public dataset description.

## Avisos de insolvência / avisos

182 total rows · 50 sampled · Output revision 40
Published: 2026-12-11T06:15:00.745443Z · Producing pipeline version: 12

[CSV sample](outputs/43cb4b753508/avisos-354cde498655/sample.csv) · [JSON sample](outputs/43cb4b753508/avisos-354cde498655/sample.json) · [Schema](outputs/43cb4b753508/avisos-354cde498655/schema.json)

| Distrito | Estado do prazo | NIF ou NIPC | Natureza do devedor | Prazo publicado | Processo | Publicado em | Tipo de anúncio |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Lisboa | Prazo identificado no documento | 271225149 | Pessoa singular | O prazo para a reclamação de créditos foi fixado em 30 dias, contados após finda a dilação de 5 dias, que se conta da data da publicação do anúncio eletrónico na Área de Serviços Digitais dos Tribunais \([https://tribunais\.org\.pt](<https://tribunais.org.pt>)\)\. | 19773/26\.4T8SNT | 2026\-12\-09 | declaração de insolvência |
| Porto | Prazo identificado no documento | 517579685 | Empresa | O prazo para a reclamação de créditos foi fixado em \_\_20\_\_ dias \(duração indicada como "\_\_20\_\_" no anúncio\)\. Os prazos para recurso, embargos e reclamação de créditos começam a correr finda a dilação, contada da data da publicação do anúncio eletrónico na Área de Serviços Digitais dos Tribunais \([https://tribunais\.org\.pt](<https://tribunais.org.pt>)\)\. | 3235/26\.2T8STS | 2026\-12\-07 | declaração de insolvência |
| Lisboa | Prazo não identificado no documento | 514074361 | Empresa | None | 3029/26\.5T8SNT | 2026\-12\-07 | encerramento |
| Porto | Prazo não identificado no documento | 510667082 | Empresa | None | 2410/26\.4T8STS | 2026\-12\-07 | Outro |
| Lisboa | Prazo não identificado no documento | 211023140 | Pessoa singular | None | 12907/26\.0T8LSB | 2026\-12\-10 | Outro |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| Distrito | text |
| Estado do prazo | text |
| NIF ou NIPC | text |
| Natureza do devedor | text |
| Prazo publicado | text |
| Processo | text |
| Publicado em | text |
| Tipo de anúncio | text |
| Tribunal | text |
| Ver anúncio no Citius | text |
| name | text |

## Avisos de insolvência / insolvency\_notices\_pt

182 total rows · 50 sampled · Output revision 40
Published: 2026-12-11T06:15:00.745443Z · Producing pipeline version: 12

[CSV sample](outputs/43cb4b753508/insolvency-notices-pt-0eb817203930/sample.csv) · [JSON sample](outputs/43cb4b753508/insolvency-notices-pt-0eb817203930/sample.json) · [Schema](outputs/43cb4b753508/insolvency-notices-pt-0eb817203930/schema.json)

| source | notice\_type | debtor\_name | debtor\_nif | debtor\_type | court | district | process\_number |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Citius | other | Nuno Filipe Soares Bastos | 262638916 | individual | Vila Nova de Gaia \- Tribunal Judicial da Comarca do Porto / Juízo de Comércio de Vila Nova de Gaia \- Juiz 3 | Porto | 1261/23\.2T8VNG |
| Citius | other | Irene Conceição Pinto Brito | 113497210 | individual | Comarca de Lisboa \- Lisboa / Juízo de Comércio de Lisboa \- Juiz 5 | Lisboa | 33938/15\.0T8LSB\-E |
| Citius | other | Patrícia Raquel Delgado Marques | 254186920 | individual | Comarca do Porto \- Santo Tirso / Juízo de Comércio de Santo Tirso \- Juiz 1 | Porto | 3053/26\.8T8STS |
| Citius | other | Ana Paula Pinto Pinheiro | 188599754 | individual | Santo Tirso \- Tribunal Judicial da Comarca do Porto / Juízo de Comércio de Santo Tirso \- Juiz 5 | Porto | 2500/26\.3T8STS |
| Citius | declaração de insolvência | Verónica Raquel Teixeira Lemos | 262646099 | individual | Comarca do Porto \- Vila Nova de Gaia / Juízo de Comércio de Vila Nova de Gaia \- Juiz 4 | Porto | 9600/26\.8T8VNG |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| source | text |
| notice\_type | text |
| debtor\_name | text |
| debtor\_nif | text |
| debtor\_type | text |
| court | text |
| district | text |
| process\_number | text |
| insolvency\_administrator | text |
| published\_date | text |
| claims\_deadline | text |
| url | text |
| summary | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["verified#95;notices"]
  n1["courts"]
  n2["search#95;notices"]
  n3["deduplicate"]
  n4["read#95;document"]
  n5["sort"]
  n6["insolvency#95;notices#95;pt"]
  n7["presentation"]
  n8["avisos"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n6 --> n7
  n7 --> n8
  n0 --> n1
  n0 --> n5
```

- **verified\_notices**: Optional saved notice snapshot for presentation\-only rebuilding; leave unset for live collection\.
- **courts**: Find all listed court locations serving the districts of Lisboa and Porto\.
- **search\_notices**: Search each district court for recent notices and follow every results page\.
- **deduplicate**: Keep the newest notice for each process and notice category, as requested\.
- **read\_document**: Read each public notice document for the published credit\-claim deadline and confirm debtor type\.
- **sort**: Sort the final notice dataset by publication date, newest first\.
- **insolvency\_notices\_pt**: Public Citius insolvency notices for Lisboa and Porto in the last seven days\.
- **presentation**: Present debtor\-first Portuguese fields and distinguish published deadlines from unavailable or unverified documents\.
- **avisos**: Vista de leitura dos anúncios, com prazos publicados e lacunas explícitas\.

## Version history

- 2026-11-03T20:18:40.030465Z: v1: Create a daily\-ready Citius collection of recent public insolvency notices for Lisboa and Porto, with debtor details and published claims deadlines\.
- 2026-11-03T20:30:12.769767Z: v2: Recover missing debtor details for ancillary notices from their exact main court process so those notices no longer stop publication\.
- 2026-11-03T21:28:29.970874Z: v3: Added a Portuguese notice reading worksheet with explicit deadline uncertainty and a debtor\-first, newest\-first download\. Preserved the complete original notice records separately\.
- 2026-11-03T22:29:41.581366Z: v4: Rows now use the exact debtor name as their native heading\. The dataset display name is Avisos de insolvência, with original notice data and Portuguese download preserved\.
- 2026-11-10T08:44:28.365557Z: v5: Retain the approved notice when its document is missing, keeping its deadline null and clearly marked unverified\. Read the document normally if Citius restores it\.
- 2026-11-13T06:10:20.221989Z: v6: Fixed updates stopping when Citius lists the same reference twice on one page\. Debtor lookups still stop if an entire results page repeats\.
- 2026-11-14T06:18:51.091945Z: v7: Fixed updates stopping on different name spellings in related court records\. Conflicting names are left unused while the exact notice document supplies missing details\.
- 2026-11-21T06:10:45.424652Z: v8: Recognize limited companies from their published legal names and validated corporate tax numbers when the court category omits debtor type\.
- 2026-11-24T06:06:38.483135Z: v9: Fixed updates stopping when a court search lists the same notice reference more than once\. Searches still check for repeated pages and reconcile every listing entry with the source total\.
- 2026-11-24T06:22:41.568152Z: v10: Confirm the debtor from the main case when a court notice separately lists the insolvent person and the estate\. Keep the deadline marked unverified when the notice has no document\.
- 2026-11-28T06:10:06.146289Z: v11: Recognizes the S\.A\. company designation with a validated corporate tax number\.
- 2026-12-04T13:09:10.972782Z: v12: The Sintra notice for case 17413/20\.4T8SNT stays in the dataset if Citius can’t find its document\. Its claims deadline is marked unverified\.
- 2026-12-13T15:20:49.478418Z: v13: Recheck the Santo Tirso document and use the earlier verified wording only if the exact notice returns not found\. Label that exception on both sheets and use a browser if the public search times out\.

## Recorded repairs

- 2026-11-10T06:19:09.875431Z: no change
- 2026-11-10T06:23:14.143851Z: temporary blocker
- 2026-11-13T06:04:29.364410Z: no change
- 2026-11-13T06:05:37.531429Z: no change
- 2026-11-13T06:10:27.344481Z: repaired
- 2026-11-14T06:11:47.627162Z: no change
- 2026-11-14T06:12:40.675800Z: no change
- 2026-11-14T06:19:00.669024Z: repaired
- 2026-11-14T06:35:50.871073Z: repaired
- 2026-11-21T06:03:01.889534Z: no change
- 2026-11-21T06:04:41.300276Z: no change
- 2026-11-21T06:14:02.803192Z: repaired
- 2026-11-21T06:27:52.258514Z: repaired
- 2026-11-24T06:01:36.845323Z: no change
- 2026-11-24T06:03:10.497833Z: no change
- 2026-11-24T06:13:23.531665Z: repaired
- 2026-11-24T06:16:56.333888Z: no change
- 2026-11-24T06:21:38.037688Z: no change
- 2026-11-24T06:22:50.200811Z: repaired
- 2026-11-24T06:39:00.893787Z: repaired
- 2026-11-28T06:03:18.458055Z: no change
- 2026-11-28T06:10:11.885976Z: repaired
- 2026-11-28T06:33:22.342436Z: no change
- 2026-11-28T06:33:47.827809Z: repaired
- 2026-11-28T06:39:22.571850Z: repaired
- 2026-12-04T06:02:26.614970Z: no change
- 2026-12-04T06:03:01.628155Z: repaired
- 2026-12-04T06:03:59.937295Z: no change
- 2026-12-04T06:05:59.223885Z: temporary blocker
- 2026-12-04T12:58:16.171667Z: no change
- 2026-12-04T13:09:20.184968Z: repaired
- 2026-12-04T13:22:39.541487Z: repaired
- 2026-12-08T07:24:42.020744Z: no change
- 2026-12-08T07:25:02.115507Z: repaired
- 2026-12-08T07:26:44.839297Z: repaired
- 2026-12-12T06:16:18.999038Z: no change
- 2026-12-12T06:16:33.421052Z: repaired
- 2026-12-12T06:17:16.841010Z: no change
- 2026-12-12T06:20:48.422980Z: temporary blocker
- 2026-12-13T00:43:34.881049Z: no change
- 2026-12-13T00:53:03.761898Z: temporary blocker
- 2026-12-13T14:59:10.652705Z: no change
- 2026-12-13T15:02:33.618130Z: no change
- 2026-12-13T15:21:04.286709Z: repaired

[Get the full dataset for free](https://www.jsonify.com/datasets/insolvency-notices-pt-5cf39e22f64e?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
