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

| title | conditions | phase | status | sponsor | countries | target\_enrollment | start\_date |
| --- | --- | --- | --- | --- | --- | --- | --- |
| AI\-Based Tools for Stroke Diagnosis, Treatment and Outcome Prediction: a Multicentre Prospective Observational Study | Stroke; Ischemic Stroke; Intracerebral Hemorrhage; Transient Ischemic Attack; Atrial Fibrillation | None | RECRUITING | Hospital Universitari Vall d'Hebron Research Institute | Belgium; Germany; Italy; Netherlands; Spain; Switzerland | 10000 | 2026\-09\-28 |
| Removing the Planning Tumor Volume From Radiation Therapy for the Treatment of Head and Neck Squamous Cell Carcinoma | Clinical Stage I HPV\-Mediated \(p16\-Positive\) Oropharyngeal Carcinoma AJCC v8; Clinical Stage II HPV\-Mediated \(p16\-Positive\) Oropharyngeal Carcinoma AJCC v8; Clinical Stage III HPV\-Mediated \(p16\-Positive\) Oropharyngeal Carcinoma AJCC v8; Head and Neck Squamous Cell Carcinoma; Hypopharyngeal Squamous Cell Carcinoma; Laryngeal Squamous Cell Carcinoma; Oropharyngeal Squamous Cell Carcinoma; Stage 0 Oropharyngeal \(p16\-Negative\) Carcinoma AJCC v8; Stage I Hypopharyngeal Carcinoma AJCC v8; Stage I Laryngeal Cancer AJCC v8; Stage I Oropharyngeal \(p16\-Negative\) Carcinoma AJCC v8; Stage II Hypopharyngeal Carcinoma AJCC v8; Stage II Laryngeal Cancer AJCC v8; Stage II Oropharyngeal \(p16\-Negative\) Carcinoma AJCC v8; Stage III Hypopharyngeal Carcinoma AJCC v8; Stage III Laryngeal Cancer AJCC v8; Stage III Oropharyngeal \(p16\-Negative\) Carcinoma AJCC v8; Stage IVA Hypopharyngeal Carcinoma AJCC v8; Stage IVA Laryngeal Cancer AJCC v8; Stage IVA Oropharyngeal \(p16\-Negative\) Carcinoma AJCC v8; Stage IVB Oropharyngeal \(p16\-Negative\) Carcinoma AJCC v8 | NA | NOT\_YET\_RECRUITING | City of Hope Medical Center | United States | 30 | 2027\-06\-22 |
| Relacorilant in Patients With Poorly Controlled Type 2 Diabetes and Autonomous Cortisol Secretion | Type 2 Diabetes; Hypercortisolism | PHASE1; PHASE2 | NOT\_YET\_RECRUITING | The University of Texas Health Science Center at San Antonio | United States | 34 | 2026\-12\-01 |
| Posterior Versus Transmuscular Quadratus Lumborum Block in Children Undergoing Lower Abdominal Surgery | Postoperative Pain; Inguinal Hernias; Undescended Testis; Hydrocele | NA | NOT\_YET\_RECRUITING | Beni\-Suef University | Egypt | 70 | None |
| Comparing a Mobile App, AI Chatbot, and Printed Materials to Improve Parents' Dental Trauma Knowledge and Emergency Decisions | Dental Trauma; Traumatic Dental Injury; Parent Education / Emergency Decision\-Making | NA | NOT\_YET\_RECRUITING | Lincoln University College |  | 220 | 2026\-12\-15 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| conditions | text |
| phase | text |
| status | text |
| sponsor | text |
| countries | text |
| target\_enrollment | double precision |
| start\_date | text |
| trial\_id | text |
| source\_url | text |
| first\_seen\_at | text |
| last\_seen\_at | text |
| registered\_date | text |
| registry | text |
| sponsor\_type | text |
| study\_type | text |
| secondary\_ids | text |
| row\_key | text |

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
