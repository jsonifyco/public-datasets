# Boutique Coaching and Training AI Prospects

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

A prospect directory of boutique coaching and training firms, with service details, public AI hiring checks, and suggested AI augmentation pilots\.

[Get the full dataset for free](https://www.jsonify.com/datasets/boutique-coaching-training-ai-prospects-0a537d4f4470?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 2
- Last published: 2026-12-04T23:59:47.673139Z

## The brief

> I need this data: A prospect directory of boutique coaching and training firms, with service details, public AI hiring checks, and suggested AI augmentation pilots\.

Summary from the public dataset description.

## Coaching and Training Prospects / verification

1 total rows · 1 sampled · Output revision 2
Published: 2026-12-04T23:59:47.673139Z · Producing pipeline version: 2

[CSV sample](outputs/654d0c5faaaa/verification-4183b7793fd2/sample.csv) · [JSON sample](outputs/654d0c5faaaa/verification-4183b7793fd2/sample.json) · [Schema](outputs/654d0c5faaaa/verification-4183b7793fd2/schema.json)

| company | buyer\_name | buyer\_role | website | country | city | size\_band | size\_source |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Fitvision | Mark O’Reilly | Founder | [https://fitvision\.ie](<https://fitvision.ie>) | Ireland | None | 11\-20 | [https://prospeo\.io/c/fitvision](<https://prospeo.io/c/fitvision>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| company | text |
| buyer\_name | text |
| buyer\_role | text |
| website | text |
| country | text |
| city | text |
| size\_band | text |
| size\_source | text |
| directory\_source | text |
| coaching\_share | text |
| focus | jsonb |
| market\_tier | integer |
| services | text |
| readiness\_signal | text |
| suggested\_pilot | text |
| service\_source | text |
| ai\_readiness\_source | text |
| buyer\_source | text |
| delivery\_constraint | text |
| delivery\_evidence | text |
| delivery\_source | text |
| work\_ai\_could\_unlock | text |
| qualification\_status | text |
| verification\_note | text |
| headcount\_evidence | text |
| headcount\_source | text |
| ai\_coaching\_check | text |
| ai\_hiring\_check | text |
| ai\_offer\_status | text |
| ai\_offer\_source | text |
| hiring\_query | text |
| hiring\_results\_reviewed | integer |
| checked\_on | text |
| company\_key | text |

## Coaching and Training Prospects / prospects

0 total rows · 0 sampled · Output revision 2
Published: 2026-12-04T23:59:47.673139Z · Producing pipeline version: 2

[JSON sample](outputs/654d0c5faaaa/prospects-ece0055f6ad1/sample.json) · [Schema](outputs/654d0c5faaaa/prospects-ece0055f6ad1/schema.json)

This worksheet has no rows or public columns. No CSV sample is available.

## How the pipeline works

```mermaid
flowchart LR
  n0["plan"]
  n1["directory"]
  n2["select#95;firms"]
  n3["screen#95;firm"]
  n4["finalize"]
  n5["qualification"]
  n6["verification"]
  n7["prospects"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n7
  n5 --> n6
```

- **plan**: Select the country directories and scope for this collection\.
- **directory**: Read public directory pages and retain listings with matching reported size and training services\.
- **select\_firms**: Deduplicate discovered agencies and screen the US first, then EU, then other markets\.
- **screen\_firm**: Check company size, buyer and service fit, validate a public delivery bottleneck, and check for AI conflicts\.
- **finalize**: Keep one record per verified company website, including firms found in multiple countries\.
- **qualification**: Separate fully qualified prospects from leads with an unresolved eligibility check\.
- **verification**: Agencies with a documented delivery signal and a specific unresolved eligibility question\.
- **prospects**: Corporate coaching and training agencies with evidenced delivery constraints and an AI opportunity\.

## Version history

- 2026-12-01T14:22:42.516783Z: v1: Finds boutique coaching and training firms across global directories and suggests a first AI project, with separate public checks for specialist vacancies and existing AI offerings\.
- 2026-12-04T22:46:32.067896Z: v2: Re\-screen the verification register and freshly check corporate services, buyer, headcount and AI conflicts without treating a dated signal as strict evidence\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/boutique-coaching-training-ai-prospects-0a537d4f4470?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
