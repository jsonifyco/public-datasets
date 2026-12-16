# EU and National Legal Acts

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

EU and national legal acts: a published dataset of 300 records with act dates, identifiers and links to official sources\.

[Get the full dataset for free](https://www.jsonify.com/datasets/eu-and-national-legal-acts-a0597b835d9f?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-11-16T10:32:46.914250Z

## The brief

> I need this data: EU and national legal acts: a published dataset of 300 records with act dates, identifiers and links to official sources\.

Summary from the public dataset description.

## EU and national legal acts / main

300 total rows · 50 sampled · Output revision 1
Published: 2026-11-16T10:32:46.914250Z · Producing pipeline version: 1

[CSV sample](outputs/0f4423c42df2/main-0d6e4079e367/sample.csv) · [JSON sample](outputs/0f4423c42df2/main-0d6e4079e367/sample.json) · [Schema](outputs/0f4423c42df2/main-0d6e4079e367/schema.json)

| title | document\_date | act\_type | act\_number | url | eli | celex | nor |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Commission Implementing Regulation \(EU\) 2026/2466 of 28 October 2026 amending Annexes V and XIV to Implementing Regulation \(EU\) 2021/404 as regards the entries for Canada, the United Kingdom and the United States in the lists of third countries, territories, or zones thereof authorised for the entry into the Union of consignments of poultry and germinal products of poultry, and of fresh meat of poultry and game birds | 2026\-10\-28 | Implementing regulation | 2026/2466 | [https://eur\-lex\.europa\.eu/legal\-content/EN/TXT/?uri=CELEX:32026R2466](<https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32026R2466>) | [http://data\.europa\.eu/eli/reg\_impl/2026/2466/oj](<http://data.europa.eu/eli/reg_impl/2026/2466/oj>) | 32026R2466 |  |
| Commission Implementing Decision \(EU\) 2026/2395 of 22 October 2026 amending the Annex to Implementing Decision \(EU\) 2023/2447 concerning emergency measures in relation to outbreaks of highly pathogenic avian influenza in certain Member States \(notified under document C\(2026\) 7673\) | 2026\-10\-22 | Implementing decision | 2026/2395 | [https://eur\-lex\.europa\.eu/legal\-content/EN/TXT/?uri=CELEX:32026D2395](<https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32026D2395>) | [http://data\.europa\.eu/eli/dec\_impl/2026/2395/oj](<http://data.europa.eu/eli/dec_impl/2026/2395/oj>) | 32026D2395 |  |
| Arrêté du 3 novembre 2026 autorisant l'ouverture au titre de l'année 2027 de l'examen professionnel pour l'accès au grade d'éducateur principal de la protection judiciaire de la jeunesse | 2026\-11\-03 | Arrêté |  | [https://www\.legifrance\.gouv\.fr/jorf/id/JORFTEXT000055063855](<https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000055063855>) | [https://www\.legifrance\.gouv\.fr/eli/arrete/2026/11/3/JUSF2629462A/jo/texte](<https://www.legifrance.gouv.fr/eli/arrete/2026/11/3/JUSF2629462A/jo/texte>) |  | JUSF2629462A |
| Commission Implementing Decision \(EU\) 2026/2370 of 28 October 2026 on harmonised standards for household tumble dryers drafted in support of Regulation \(EU\) 2023/2533 and Delegated Regulation \(EU\) 2023/2534 | 2026\-10\-28 | Implementing decision | 2026/2370 | [https://eur\-lex\.europa\.eu/legal\-content/EN/TXT/?uri=CELEX:32026D2370](<https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32026D2370>) | [http://data\.europa\.eu/eli/dec\_impl/2026/2370/oj](<http://data.europa.eu/eli/dec_impl/2026/2370/oj>) | 32026D2370 |  |
| Arrêté du 3 novembre 2026 modifiant l'arrêté du 9 juillet 2025 fixant le montant annuel de la composante indemnitaire créée par le 1° de l'article 2 du décret n° 2023\-715 du 2 août 2023 portant création du régime indemnitaire des personnels enseignants\-chercheurs des écoles nationales supérieures d'architecture | 2026\-11\-03 | Arrêté | 2023\-715 | [https://www\.legifrance\.gouv\.fr/jorf/id/JORFTEXT000055064142](<https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000055064142>) | [https://www\.legifrance\.gouv\.fr/eli/arrete/2026/11/3/MICB2624362A/jo/texte](<https://www.legifrance.gouv.fr/eli/arrete/2026/11/3/MICB2624362A/jo/texte>) |  | MICB2624362A |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| document\_date | text |
| act\_type | text |
| act\_number | text |
| url | text |
| eli | text |
| celex | text |
| nor | text |
| jurisdiction | text |
| issuing\_body | text |
| publication\_date | text |
| gazette\_reference | text |
| document\_date\_basis | text |
| language | text |
| source | text |
| metadata\_url | text |
| missing\_fields | text |
| source\_id | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["saved"]
  n1["prepare"]
  n2["main"]
  n1 --> n2
  n0 --> n1
  n0 --> n1
```

- **saved**: Read the existing saved snapshot without contacting sources\.
- **prepare**: Preserve the saved fields, correct documented QA issues where applicable, and sort for public reading\.
- **main**: Saved sample records with original observation dates\.

## Version history

- 2026-11-16T10:32:14.134054Z: v1: Publish the existing saved sample with a neutral title and overview\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/eu-and-national-legal-acts-a0597b835d9f?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
