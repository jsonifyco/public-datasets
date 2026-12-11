# Clinical Trial Registry Data: Trials from 3 Registries

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Clinical trial registry data from ClinicalTrials\.gov, EU CTIS and ISRCTN in one table, with sponsor, conditions, phase, status and countries\.

[Get the full dataset for free](https://www.jsonify.com/datasets/clinical-trial-registrations-clinicaltrials-gov-eu-ctis-isrc-0c54ba927797?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 3
- Last published: 2026-12-11T08:13:45.773958Z

## The brief

> I need this data: Clinical trial registry data from ClinicalTrials\.gov, EU CTIS and ISRCTN in one table, with sponsor, conditions, phase, status and countries\.

Summary from the public dataset description.

## Clinical Trial Registrations / trials

5,340 total rows · 50 sampled · Output revision 4
Published: 2026-12-11T08:13:45.773958Z · Producing pipeline version: 3

[CSV sample](outputs/eae9c06c6298/trials-959a9132f6c7/sample.csv) · [JSON sample](outputs/eae9c06c6298/trials-959a9132f6c7/sample.json) · [Schema](outputs/eae9c06c6298/trials-959a9132f6c7/schema.json)

| conditions | countries | first\_seen\_at | last\_seen\_at | phase | registered\_date | registry | row\_key |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Stroke; Ischemic Stroke; Intracerebral Hemorrhage; Transient Ischemic Attack; Atrial Fibrillation | Belgium; Germany; Italy; Netherlands; Spain; Switzerland | 2026\-12\-07T13:56:12\.888744\+00:00 | 2026\-12\-07T14:18:39\.040375\+00:00 | None | 2026\-11\-09 | ClinicalTrials\.gov | 743ddf14c31784b06ea3681f7ffcc36a7bd5798499609571ed252617f2cc76c7 |
| Clinical Stage I HPV\-Mediated \(p16\-Positive\) Oropharyngeal Carcinoma AJCC v8; Clinical Stage II HPV\-Mediated \(p16\-Positive\) Oropharyngeal Carcinoma AJCC v8; Clinical Stage III HPV\-Mediated \(p16\-Positive\) Oropharyngeal Carcinoma AJCC v8; Head and Neck Squamous Cell Carcinoma; Hypopharyngeal Squamous Cell Carcinoma; Laryngeal Squamous Cell Carcinoma; Oropharyngeal Squamous Cell Carcinoma; Stage 0 Oropharyngeal \(p16\-Negative\) Carcinoma AJCC v8; Stage I Hypopharyngeal Carcinoma AJCC v8; Stage I Laryngeal Cancer AJCC v8; Stage I Oropharyngeal \(p16\-Negative\) Carcinoma AJCC v8; Stage II Hypopharyngeal Carcinoma AJCC v8; Stage II Laryngeal Cancer AJCC v8; Stage II Oropharyngeal \(p16\-Negative\) Carcinoma AJCC v8; Stage III Hypopharyngeal Carcinoma AJCC v8; Stage III Laryngeal Cancer AJCC v8; Stage III Oropharyngeal \(p16\-Negative\) Carcinoma AJCC v8; Stage IVA Hypopharyngeal Carcinoma AJCC v8; Stage IVA Laryngeal Cancer AJCC v8; Stage IVA Oropharyngeal \(p16\-Negative\) Carcinoma AJCC v8; Stage IVB Oropharyngeal \(p16\-Negative\) Carcinoma AJCC v8 | United States | 2026\-12\-07T13:56:12\.888744\+00:00 | 2026\-12\-07T14:18:39\.040375\+00:00 | NA | 2026\-11\-09 | ClinicalTrials\.gov | f60ebb90ceb3d5c6b3e298c99ca903c8e5fda86c4feb5094c0821bff9a927cb0 |
| Type 2 Diabetes; Hypercortisolism | United States | 2026\-12\-07T13:56:12\.888744\+00:00 | 2026\-12\-07T14:18:39\.040375\+00:00 | PHASE1; PHASE2 | 2026\-11\-09 | ClinicalTrials\.gov | dd4c4644a6736d66bdbb6a537fd730bed3cd336ad9fe96e25a7f140879cbf9c8 |
| Postoperative Pain; Inguinal Hernias; Undescended Testis; Hydrocele | Egypt | 2026\-12\-07T13:56:12\.888744\+00:00 | 2026\-12\-07T14:18:39\.040375\+00:00 | NA | 2026\-11\-09 | ClinicalTrials\.gov | 8a766d6b2c15df13752393955514fcf30b62eafc6b51c8a27588e030dbe4ad84 |
| Dental Trauma; Traumatic Dental Injury; Parent Education / Emergency Decision\-Making |  | 2026\-12\-07T13:56:12\.888744\+00:00 | 2026\-12\-07T14:18:39\.040375\+00:00 | NA | 2026\-11\-09 | ClinicalTrials\.gov | 044651c72b8ebc609f31f5f45c382bda3c7a88865ed90046ab0e4c12833bfe04 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| conditions | text |
| countries | text |
| first\_seen\_at | text |
| last\_seen\_at | text |
| phase | text |
| registered\_date | text |
| registry | text |
| row\_key | text |
| secondary\_ids | text |
| source\_url | text |
| sponsor | text |
| sponsor\_type | text |
| start\_date | text |
| status | text |
| study\_type | text |
| target\_enrollment | double precision |
| title | text |
| trial\_id | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["history"]
  n1["windows"]
  n2["registry#95;days"]
  n3["count#95;sources"]
  n4["plan#95;checks"]
  n5["verify#95;history"]
  n6["track#95;observations"]
  n7["trials"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n6 --> n7
  n0 --> n1
  n0 --> n4
  n0 --> n5
```

- **history**: Previously published trial rows
- **windows**: Select registry dates to check\.
- **registry\_days**: Read registry listings for the selected dates\.
- **count\_sources**: Count empty and unavailable registries; keep other complete sources\.
- **plan\_checks**: Group existing trials for sponsor checks\.
- **verify\_history**: Verify saved sponsors using matching registry records\.
- **track\_observations**: Keep each trial's original observation and enforce the monthly publication limit\.
- **trials**: sink

## Version history

- 2026-12-07T13:55:57.000650Z: v1: Preserves named research bureaus and other clearly designated institutions as sponsors while excluding individual and ambiguous names\.
- 2026-12-07T14:18:27.226947Z: v2: Preserves registry\-stated sponsors with the individual sponsor exception, uses EU CTIS text statuses, and saves stated enrollment counts\.
- 2026-12-11T08:10:50.827411Z: v3: Check personal sponsors on new and saved registrations while protecting registry\-confirmed organisations and original observation dates\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/clinical-trial-registrations-clinicaltrials-gov-eu-ctis-isrc-0c54ba927797?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
