# Boutique Coaching and Training AI Prospects

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

A prospect directory of boutique coaching and training firms, with service details, public AI hiring checks, and suggested AI augmentation pilots\.

[Get the full dataset for free](https://www.jsonify.com/datasets/boutique-coaching-training-ai-prospects-0a537d4f4470?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-12-01T15:06:27.088407Z

## The brief

> I need this data: A prospect directory of boutique coaching and training firms, with service details, public AI hiring checks, and suggested AI augmentation pilots\.

Summary from the public dataset description.

## Coaching and Training Prospects / prospects

121 total rows · 50 sampled · Output revision 1
Published: 2026-12-01T15:06:27.088407Z · Producing pipeline version: 1

[CSV sample](outputs/654d0c5faaaa/prospects-ece0055f6ad1/sample.csv) · [JSON sample](outputs/654d0c5faaaa/prospects-ece0055f6ad1/sample.json) · [Schema](outputs/654d0c5faaaa/prospects-ece0055f6ad1/schema.json)

| company | country | city | size\_band | website | size\_source | directory\_source | coaching\_share |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Leaderia | France | Paris, France | 10\-49 | [https://www\.leaderia\.com/](<https://www.leaderia.com/>) | [https://clutch\.co/profile/leaderia](<https://clutch.co/profile/leaderia>) | [https://clutch\.co/fr/corporate\-training](<https://clutch.co/fr/corporate-training>) | 50 |
| NEW ANGLES | France | Paris, France | 10\-49 | [https://newangles\.eu/](<https://newangles.eu/>) | [https://clutch\.co/profile/new\-angles](<https://clutch.co/profile/new-angles>) | [https://clutch\.co/fr/corporate\-training](<https://clutch.co/fr/corporate-training>) | 50 |
| Computerland | Mexico | Guadalajara, Mexico | 10\-49 | [https://computerland\.com\.mx/](<https://computerland.com.mx/>) | [https://clutch\.co/profile/computerland](<https://clutch.co/profile/computerland>) | [https://clutch\.co/mx/corporate\-training](<https://clutch.co/mx/corporate-training>) | 25 |
| Why training FZE | United Arab Emirates | Dubai, United Arab Emirates | 10\-49 | [https://why\-training\.com/](<https://why-training.com/>) | [https://clutch\.co/profile/why\-training\-fze](<https://clutch.co/profile/why-training-fze>) | [https://clutch\.co/ae/corporate\-training](<https://clutch.co/ae/corporate-training>) | 100 |
| Tricycle Europe | Netherlands | Amsterdam, Netherlands | 10\-49 | [https://www\.tricycle\-europe\.com/](<https://www.tricycle-europe.com/>) | [https://clutch\.co/profile/tricycle\-europe](<https://clutch.co/profile/tricycle-europe>) | [https://clutch\.co/nl/corporate\-training](<https://clutch.co/nl/corporate-training>) | 40 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| company | text |
| country | text |
| city | text |
| size\_band | text |
| website | text |
| size\_source | text |
| directory\_source | text |
| coaching\_share | integer |
| focus | jsonb |
| services | text |
| readiness\_signal | text |
| suggested\_pilot | text |
| company\_key | text |
| service\_source | text |
| ai\_hiring\_check | text |
| ai\_offer\_status | text |
| ai\_offer\_source | text |
| hiring\_query | text |
| hiring\_results\_reviewed | integer |
| checked\_on | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["plan"]
  n1["directory"]
  n2["select#95;firms"]
  n3["screen#95;firm"]
  n4["finalize"]
  n5["prospects"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
```

- **plan**: Select the country directories and scope for this collection\.
- **directory**: Read public directory pages and retain listings with matching reported size and training services\.
- **select\_firms**: Merge repeat listings and give each market a turn before filling the screening budget\.
- **screen\_firm**: Assess services and hiring evidence and suggest an AI pilot tied to a published workflow\.
- **finalize**: Keep one record per verified company website, including firms found in multiple countries\.
- **prospects**: Boutique coaching and training firms with a documented case for AI augmentation\.

## Version history

- 2026-12-01T14:22:42.516783Z: v1: Finds boutique coaching and training firms across global directories and suggests a first AI project, with separate public checks for specialist vacancies and existing AI offerings\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/boutique-coaching-training-ai-prospects-0a537d4f4470?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
