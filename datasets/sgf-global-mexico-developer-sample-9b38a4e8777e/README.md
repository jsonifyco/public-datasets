# SGF Global \| Mexico Developer Sample

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Public professional profiles for bilingual backend and full\-stack software developers in Mexico\.

[Get the full dataset for free](https://www.jsonify.com/datasets/sgf-global-mexico-developer-sample-9b38a4e8777e?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 2
- Last published: 2026-12-09T16:29:35.783889Z

## The brief

> I need this data: Public professional profiles for bilingual backend and full\-stack software developers in Mexico\.

Summary from the public dataset description.

## SGF Global \| Mexico Developer Sample / candidates

80 total rows · 10 sampled · Output revision 2
Published: 2026-12-09T16:29:35.783889Z · Producing pipeline version: 2

[CSV sample](outputs/8f88456c9f3f/candidates-ba159dbf9d2f/sample.csv) · [JSON sample](outputs/8f88456c9f3f/candidates-ba159dbf9d2f/sample.json) · [Schema](outputs/8f88456c9f3f/candidates-ba159dbf9d2f/schema.json)

| city | contact\_route | contactability | country | display\_name | english\_level | headline | last\_active |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Tijuana | [https://torre\.ai/emmanuelfriasavina](<https://torre.ai/emmanuelfriasavina>) | contact via platform | Mexico | Emmanuel Frías Aviña | Fully fluent | Software engineer | None |
| None | [https://torre\.ai/davidsanluisaguirre](<https://torre.ai/davidsanluisaguirre>) | contact via platform | Mexico | David San Luis Aguirre | Conversational | Fullstack Developer · Angular, NestJS, TypeScript | None |
| None | [https://www\.workana\.com/freelancer/9d94c3955c99290d9311a2aef1da7f4c](<https://www.workana.com/freelancer/9d94c3955c99290d9311a2aef1da7f4c>) | contact via platform | Mexico | Jesus G\. P\. P\. | Intermedio | Trabajando por mi pasion | 16 Mayo, 2026 21:50 |
| Mexico City | [https://torre\.ai/95juce](<https://torre.ai/95juce>) | contact via platform | Mexico | Julio Cesar Garcia Sabogal | Conversational | Desarrollador de software | None |
| Guadalajara | [https://torre\.ai/mariefrantzjoseealcenat](<https://torre.ai/mariefrantzjoseealcenat>) | contact via platform | Mexico | Marie Frantz Josee Alcenat | Fully fluent | Software Developer | None |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| city | text |
| contact\_route | text |
| contactability | text |
| country | text |
| display\_name | text |
| english\_level | text |
| headline | text |
| last\_active | text |
| profile\_url | text |
| rate\_or\_availability | text |
| skills | jsonb |
| source | text |
| years\_experience | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["profile#95;pages"]
  n1["directory#95;pages"]
  n2["workana#95;directory"]
  n3["profile#95;list"]
  n4["verify#95;profile"]
  n5["sample"]
  n6["candidates"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n0 --> n1
  n0 --> n3
```

- **profile\_pages**: Public profile pages found in the approved recruiting sources\.
- **directory\_pages**: Enumerate public Mexico directories for backend programming skills using source\-published page templates and page counts\.
- **workana\_directory**: Read direct profile links from a public Mexico directory, stopping at gated or unavailable pages\.
- **profile\_list**: Merge discovered freelancer profiles with the public shortlist, ranking role\-specific listings first and removing duplicate links\.
- **verify\_profile**: Check that the public profile supports Mexico, backend or full\-stack work, mid\-level experience and both languages\.
- **sample**: Keep distinct people, prefer a route where one was published and cap the delivered sample\.
- **candidates**: Personal data\. Unlisted sample of public professional developer profiles for SGF Global\.

## Version history

- 2026-12-09T13:49:34.103995Z: v1: Preserve stated experience ranges in English and Spanish and check both ends before accepting them as mid\-level\.
- 2026-12-09T16:19:16.969868Z: v2: Screen additional public profiles and check the latest relevant engineering role for seniority\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/sgf-global-mexico-developer-sample-9b38a4e8777e?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
