# Public Careers and Technology

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Examples of public career and technology content from approved sources\.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-careers-and-technology-c2826b95e774?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-12-15T15:34:32.464446Z

## The brief

> I need this data: Examples of public career and technology content from approved sources\.

Summary from the public dataset description.

## Public careers and technology / Examples

45 total rows · 10 sampled · Output revision 1
Published: 2026-12-15T15:34:32.464446Z · Producing pipeline version: 1

[CSV sample](outputs/df6f3a061b47/examples-e68ee04dff59/sample.csv) · [JSON sample](outputs/df6f3a061b47/examples-e68ee04dff59/sample.json) · [Schema](outputs/df6f3a061b47/examples-e68ee04dff59/schema.json)

| title | source\_url | employment\_type | contract\_type | work\_arrangement | category | record\_type | api\_style |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Warehouse Operative | [https://www\.adzuna\.co\.uk/jobs/details/5994830375](<https://www.adzuna.co.uk/jobs/details/5994830375>) | Full\-time | Permanent | None | None | None | None |
| Software Engineer, AI Systems | [https://www\.workatastartup\.com/jobs/129120](<https://www.workatastartup.com/jobs/129120>) | Full\-time | None | None | None | Job posting | None |
| Magasinier cariste | [https://candidat\.francetravail\.fr/offres/recherche/detail/213NMCV](<https://candidat.francetravail.fr/offres/recherche/detail/213NMCV>) | Full\-time | Permanent | None | None | None | None |
| Software Developer | [https://www\.reed\.co\.uk/jobs/software\-developer/57536778](<https://www.reed.co.uk/jobs/software-developer/57536778>) | Full\-time | None | Hybrid | None | Job posting | None |
| Softwareentwickler für KI\-Applikationen | [https://www\.xing\.com/jobs/ortenburg\-softwareentwickler\-ki\-applikationen\-158427825](<https://www.xing.com/jobs/ortenburg-softwareentwickler-ki-applikationen-158427825>) | Full\-time | None | None | None | Job posting | None |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| source\_url | text |
| employment\_type | text |
| contract\_type | text |
| work\_arrangement | text |
| category | text |
| record\_type | text |
| api\_style | text |
| source\_slug | text |
| original\_dataset\_version | integer |
| original\_dataset\_id | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["snapshot#95;4"]
  n1["snapshot#95;3"]
  n2["snapshot#95;2"]
  n3["snapshot#95;1"]
  n4["select#95;examples"]
  n5["Examples"]
  n4 --> n5
  n0 --> n4
  n1 --> n4
  n2 --> n4
  n3 --> n4
```

- **snapshot\_4**: Saved public career examples, snapshot 4\.
- **snapshot\_3**: Saved public career examples, snapshot 3\.
- **snapshot\_2**: Saved public technology examples, snapshot 2\.
- **snapshot\_1**: Saved public career examples, snapshot 1\.
- **select\_examples**: Select the approved example from each saved public source and keep only its title, clean link, safe details and snapshot origin\.
- **Examples**: One public career or technology example per approved source, copied from four saved snapshots\.

## Version history

- 2026-12-15T15:34:09.113569Z: v1: Added a one\-time table of 45 public careers and technology examples with their original snapshot references\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-careers-and-technology-c2826b95e774?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
