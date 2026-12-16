# Brazil State Public Security Secretaries

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Brazil state public security secretaries dataset with department details, office contacts, source links, and verification fields\.

[Get the full dataset for free](https://www.jsonify.com/datasets/brazil-state-public-security-secretaries-a3af258992e0?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-11-13T16:00:08.719539Z

## The brief

> I need this data: Brazil state public security secretaries dataset with department details, office contacts, source links, and verification fields\.

Summary from the public dataset description.

## Brazil state public security secretaries / main

27 total rows · 10 sampled · Output revision 1
Published: 2026-11-13T16:00:08.719539Z · Producing pipeline version: 1

[CSV sample](outputs/1704a27f38e4/main-0d6e4079e367/sample.csv) · [JSON sample](outputs/1704a27f38e4/main-0d6e4079e367/sample.json) · [Schema](outputs/1704a27f38e4/main-0d6e4079e367/schema.json)

| secretary\_name | department | title | country | state | uf | office\_phone | office\_email |
| --- | --- | --- | --- | --- | --- | --- | --- |
| José Hélio Cysneiros Pachá | Secretaria de Estado da Segurança, Defesa e Cidadania \(SESDEC\) | Secretário de Estado da Segurança, Defesa e Cidadania | Brazil | Rondônia | RO | \(69\) 98484\-0685 | gabinete@sesdec\.ro\.gov\.br |
| Ed\-lin Anselmo de Lima | Secretaria de Estado de Segurança Pública e Defesa Social \(SEGUP\) | Secretário de Estado de Segurança Pública e Defesa Social | Brazil | Pará | PA | \(91\) 3265\-6000 / \(91\) 3265\-6067 | segup\.ascom@gmail\.com |
| Susane Tamanho | Secretaria de Estado de Segurança Pública \(SESP\-MT\) | Secretária de Estado de Segurança Pública | Brazil | Mato Grosso | MT | \(65\) 3613\-5542 | chefiadegabinete@sesp\.mt\.gov\.br |
| Marcus Vinícius Oliveira de Almeida | Secretaria de Estado de Segurança Pública do Amazonas \(SSP\-AM\) | Secretário de Estado de Segurança Pública | Brazil | Amazonas | AM | \(92\) 3612\-3139 | assessoriasspam@gmail\.com |
| João Eloy de Menezes | Secretaria de Estado da Segurança Pública de Sergipe \(SSP/SE\) | Secretário de Estado da Segurança Pública | Brazil | Sergipe | SE | \(79\) 3216\-9014 | ouvidoria@ssp\.se\.gov\.br |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| secretary\_name | text |
| department | text |
| title | text |
| country | text |
| state | text |
| uf | text |
| office\_phone | text |
| office\_email | text |
| office\_address | text |
| department\_website | text |
| leadership\_source\_url | text |
| contact\_source\_url | text |
| checked\_date | text |
| verification\_note | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["saved0"]
  n1["prepare"]
  n2["tables"]
  n3["main"]
  n1 --> n2
  n2 --> n3
  n0 --> n1
  n0 --> n1
```

- **saved0**: Read the existing saved worksheet without contacting any sources\.
- **prepare**: Copy the saved sample and sort it for public reading without refreshing sources\.
- **tables**: Keep the saved worksheets separate in the public workbook\.
- **main**: Existing saved sample records\.

## Version history

- 2026-11-13T15:59:55.513982Z: v1: Make the saved sample available for a neutral public page without new collection\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/brazil-state-public-security-secretaries-a3af258992e0?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
