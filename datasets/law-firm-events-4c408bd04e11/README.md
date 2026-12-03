# Law Firm Events

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Event records associated with Abreu Advogados, PLMJ, VdA, Morais Leitão, Cuatrecasas, Garrigues and Uría Menéndez, with event details and source links\.

[Get the full dataset for free](https://www.jsonify.com/datasets/law-firm-events-4c408bd04e11?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 6
- Last published: 2026-11-30T09:08:47.987479Z

## The brief

> I need this data: Event records associated with Abreu Advogados, PLMJ, VdA, Morais Leitão, Cuatrecasas, Garrigues and Uría Menéndez, with event details and source links\.

Summary from the public dataset description.

## Law firm events / events

22 total rows · 10 sampled · Output revision 20
Published: 2026-11-30T09:08:47.987479Z · Producing pipeline version: 5

[CSV sample](outputs/b08d9aab8e59/events-862417b9e7c3/sample.csv) · [JSON sample](outputs/b08d9aab8e59/events-862417b9e7c3/sample.json) · [Schema](outputs/b08d9aab8e59/events-862417b9e7c3/schema.json)

| date\_note | description | end\_date | event\_date | event\_name | event\_time | event\_url | firm |
| --- | --- | --- | --- | --- | --- | --- | --- |
| «Ontem» refere\-se a 4 de junho de 2025, véspera da publicação\. | Cerimónia em Madrid que assinalou os 40 anos da assinatura do Tratado de Adesão de Espanha e Portugal às Comunidades Europeias, com um colóquio sobre o impacto do Direito da União nos sistemas jurídicos nacionais\. | 2025\-06\-04 | 2025\-06\-04 | A Uría Menéndez assinala o 40\.º aniversário da assinatura do Tratado de Adesão de Espanha e Portugal à União Europeia | None | [https://www\.uria\.com/pt/prensa/1403\-uria\-menendez\-conmemora\-el\-40\-aniversario\-de\-la\-firma\-del\-tratado\-de\-adhesion\-de\-espana\-y\-portugal\-a\-la\-union\-europea](<https://www.uria.com/pt/prensa/1403-uria-menendez-conmemora-el-40-aniversario-de-la-firma-del-tratado-de-adhesion-de-espana-y-portugal-a-la-union-europea>) | Uría Menéndez |
| None | Encontro sobre a gestão do direito da concorrência pelas equipas jurídicas internas, com conversas sobre regulação, a relação com o regulador e decisões empresariais em matéria de concorrência\. | None | 2026\-11\-24 | Competition In\-house lawyering: off the record \(and label\!\) insights | 09:00 | [https://www\.plmj\.com/pt/conhecimento/eventos/Competition\-In\-house\-lawyering\-off\-the\-record\-and\-label\-insights/34800/](<https://www.plmj.com/pt/conhecimento/eventos/Competition-In-house-lawyering-off-the-record-and-label-insights/34800/>) | PLMJ |
| None | Sessão com intervenção inicial e mesa\-redonda sobre o impacto da revisão da Diretiva\-Quadro dos Resíduos e do novo Regulamento de Ecodesign no setor têxtil em Portugal\. | None | 2026\-11\-20 | Business Breakfast \| Sustentabilidade e Regulação no Setor Têxtil | 09:00 | [https://www\.plmj\.com/pt/conhecimento/eventos/Business\-Breakfast\-Sustentabilidade\-e\-Regulacao\-no\-Setor\-Textil/34719/](<https://www.plmj.com/pt/conhecimento/eventos/Business-Breakfast-Sustentabilidade-e-Regulacao-no-Setor-Textil/34719/>) | PLMJ |
| None | Congresso de um dia que reúne equipas jurídicas de bancos, académicos e advogados para discutir o enquadramento jurídico dos desafios do setor bancário e financeiro\. | 2026\-02\-25 | 2026\-02\-25 | I Congresso de Direito Bancário e Financeiro | 09:00 | [https://www\.plmj\.com/pt/conhecimento/eventos/I\-Congresso\-de\-Direito\-Bancario\-e\-Financeiro/34295/](<https://www.plmj.com/pt/conhecimento/eventos/I-Congresso-de-Direito-Bancario-e-Financeiro/34295/>) | PLMJ |
| O anúncio indica 3 de julho e a listagem oficial confirma o ano de 2026\. O programa decorre numa única manhã\. | Conferência sobre os desafios do Open Insurance para o setor segurador, com mesas\-redondas e testemunhos internacionais sobre a partilha e o controlo de dados, a proteção do consumidor e o impacto do quadro regulatório FIDA\. | 2026\-07\-03 | 2026\-07\-03 | Open Insurance, Primado do Cliente: Oportunidades, Desafios e Testemunhos Internacionais | 09:15 | [https://abreuadvogados\.com/conhecimento/eventos/abreu/open\-insurance\-primado\-do\-cliente\-oportunidades\-desafios\-e\-testemunhos\-internacionai/](<https://abreuadvogados.com/conhecimento/eventos/abreu/open-insurance-primado-do-cliente-oportunidades-desafios-e-testemunhos-internacionai/>) | Abreu Advogados |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| date\_note | text |
| description | text |
| end\_date | text |
| event\_date | text |
| event\_name | text |
| event\_time | text |
| event\_url | text |
| firm | text |
| format | text |
| last\_checked | text |
| legal\_evidence | text |
| listing\_url | text |
| location | text |
| organizer | text |
| organizer\_evidence | text |
| portugal\_evidence | text |
| publication\_date | text |
| registration\_url | text |
| timezone | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["event#95;pages"]
  n1["previous#95;events"]
  n2["historical#95;events"]
  n3["sources"]
  n4["discover"]
  n5["pages#95;ready"]
  n6["details"]
  n7["normalize"]
  n8["events"]
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n6 --> n7
  n7 --> n8
  n0 --> n3
  n1 --> n3
  n2 --> n3
  n0 --> n5
  n2 --> n5
  n1 --> n5
```

- **event\_pages**: Optional reusable discovered event\-page inventory\. Leave unbound to discover fresh listings\.
- **previous\_events**: Previously saved events to recheck against the current inclusion criteria\.
- **historical\_events**: Earlier published discoveries retained for requalification after a filtering correction\.
- **sources**: Choose the seven official event feeds and news sections that publish event announcements\.
- **discover**: Read the latest listing pages from each firm, following observed pagination and collecting official detail links\.
- **pages\_ready**: Combine discovered links, remove duplicate URLs and interleave firms for balanced bounded runs\.
- **details**: Read each official announcement, distinguish real events from general news, and extract event dates, venue and registration information\.
- **normalize**: Keep one event per official URL with consistent columns and preserve unknown event dates explicitly\.
- **events**: Portugal\-relevant events organized or co\-organized by the seven requested law firms, with source evidence\.

## Version history

- 2026-11-04T16:45:32.694375Z: v1: Creates a unified collection of published events from the seven law firms, with source links, dates, venues and registration details when available\.
- 2026-11-04T16:56:08.487940Z: v2: Prevents approximate or month\-only event dates from being presented as exact dates\.
- 2026-11-05T09:04:51.136151Z: v3: Recover a missing event title from the announcement headline when the official listing confirms it\.
- 2026-11-12T15:49:50.707785Z: v4: Limit results to Portugal\-relevant legal events organized or co\-organized by the firms\. Remove cultural events and external speaking appearances from earlier saved results, with source excerpts supporting inclusion\.
- 2026-11-12T16:03:16.761265Z: v5: Correct organizing\-role checks so genuine co\-organized legal events are retained and welcome remarks or venue provision alone do not qualify\. Recheck earlier discoveries affected by the filter\.
- 2026-12-03T09:29:35.761049Z: v6: Cuatrecasas discovery now reads the official monthly calendar and accepts explicitly empty months\.

## Recorded repairs

- 2026-11-05T09:02:34.293772Z: no change
- 2026-11-05T09:03:15.890052Z: no change
- 2026-11-05T09:05:05.108476Z: repaired

[Get the full dataset for free](https://www.jsonify.com/datasets/law-firm-events-4c408bd04e11?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
