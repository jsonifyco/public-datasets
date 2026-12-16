# Public Events Media and Reference Data

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Public events media and reference data from published source examples\.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-events-media-and-reference-data-6663831128df?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-12-15T16:50:53.964899Z

## The brief

> I need this data: Public events media and reference data from published source examples\.

Summary from the public dataset description.

## Public events media and reference data / Examples

22 total rows · 10 sampled · Output revision 1
Published: 2026-12-15T16:50:53.964899Z · Producing pipeline version: 1

[CSV sample](outputs/29b7ba072aa1/examples-e68ee04dff59/sample.csv) · [JSON sample](outputs/29b7ba072aa1/examples-e68ee04dff59/sample.json) · [Schema](outputs/29b7ba072aa1/examples-e68ee04dff59/schema.json)

| title | source\_url | facts | source\_slug | original\_dataset\_id | original\_dataset\_version |
| --- | --- | --- | --- | --- | --- |
| Pinball Universe VR: Retro Arcade Games | [https://queststoredb\.com/game/pinball\-universe\-vr\-retro\-arcade\-games\-1166548673213683/](<https://queststoredb.com/game/pinball-universe-vr-retro-arcade-games-1166548673213683/>) | \{"topic": "VR game", "game\_mode": "Singleplayer", "categories": "Action; Arcade; Simulation", "release\_date": "2026\-09\-24T00:00:00", "compatible\_headsets": "Quest 2/Pro; Quest 3/3S"} | queststoredb | a16ade383e49 | 1 |
| Alnylam clinical development pipeline | [https://www\.alnylam\.com/alnylam\-rnai\-pipeline](<https://www.alnylam.com/alnylam-rnai-pipeline>) | \{"example\_type": "Pipeline overview", "therapy\_modality": "RNA interference", "clinical\_phase\_count": 3} | alnylam | dfd958267fdf | 1 |
| Aerolase dermatology laser overview | [https://www\.aerolase\.com/](<https://www.aerolase.com/>) | \{"example\_type": "Product overview", "product\_category": "Dermatology lasers"} | aerolase | dfd958267fdf | 1 |
| CUNY IT Conference | [https://www\.garysguide\.com/events/nqbocki/CUNY\-IT\-Conference\-AI\-Disruption\-Opptys](<https://www.garysguide.com/events/nqbocki/CUNY-IT-Conference-AI-Disruption-Opptys>) | \{"city": "New York", "topic": "Artificial intelligence", "is\_free": true, "event\_date": "2026\-12\-03T00:00:00", "example\_type": "Event"} | garysguide | c021dbc3cab3 | 1 |
| AbbVie pipeline filters | [https://www\.abbvie\.com/science/pipeline\.html](<https://www.abbvie.com/science/pipeline.html>) | \{"example\_type": "Pipeline filters", "clinical\_phase\_count": 3} | abbvie | dfd958267fdf | 1 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| source\_url | text |
| facts | jsonb |
| source\_slug | text |
| original\_dataset\_id | text |
| original\_dataset\_version | integer |

## How the pipeline works

```mermaid
flowchart LR
  n0["snapshot#95;3"]
  n1["snapshot#95;2"]
  n2["snapshot#95;1"]
  n3["select#95;examples"]
  n4["Examples"]
  n3 --> n4
  n0 --> n3
  n1 --> n3
  n2 --> n3
```

- **snapshot\_3**: Existing verified public examples
- **snapshot\_2**: Existing verified public examples
- **snapshot\_1**: Existing verified public examples
- **select\_examples**: Select the approved public examples, preserve their useful facts, and check them against the requested snapshots\.
- **Examples**: sink

## Version history

- 2026-12-15T16:50:36.031488Z: v1: Adds one table with 22 examples from existing public snapshots, including source\-specific facts and original dataset versions\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-events-media-and-reference-data-6663831128df?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
