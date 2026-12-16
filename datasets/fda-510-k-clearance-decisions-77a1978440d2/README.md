# FDA 510\(k\) Database: Clearance Decisions

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

FDA 510\(k\) database of clearance decisions, with device, applicant, product code, device class, medical specialty and decision date\.

[Get the full dataset for free](https://www.jsonify.com/datasets/fda-510-k-clearance-decisions-77a1978440d2?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 2
- Last published: 2026-12-09T06:01:15.527403Z

## The brief

> I need this data: FDA 510\(k\) database of clearance decisions, with device, applicant, product code, device class, medical specialty and decision date\.

Summary from the public dataset description.

## FDA 510\(k\) clearance decisions / decisions

3,586 total rows · 50 sampled · Output revision 8
Published: 2026-12-09T06:01:15.527403Z · Producing pipeline version: 2

[CSV sample](outputs/31779f403f5f/decisions-3183d37be506/sample.csv) · [JSON sample](outputs/31779f403f5f/decisions-3183d37be506/sample.json) · [Schema](outputs/31779f403f5f/decisions-3183d37be506/schema.json)

| device\_name | applicant | decision | decision\_date | medical\_specialty | device\_class | k\_number | fda\_record\_url |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Lancing device | Tianjin Huahong Technology Co\., Ltd\. | Substantially Equivalent | 2026\-08\-18 | General, Plastic Surgery | 2 | K262135 | [https://www\.accessdata\.fda\.gov/scripts/cdrh/cfdocs/cfpmn/pmn\.cfm?ID=K262135](<https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfpmn/pmn.cfm?ID=K262135>) |
| AIR Recon DL | GE Medical Systems | Substantially Equivalent | 2026\-08\-13 | Radiology | 2 | K253808 | [https://www\.accessdata\.fda\.gov/scripts/cdrh/cfdocs/cfpmn/pmn\.cfm?ID=K253808](<https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfpmn/pmn.cfm?ID=K253808>) |
| Lancet | Tianjin Huahong Technology Co\., Ltd\. | Substantially Equivalent | 2026\-07\-22 | General, Plastic Surgery | 2 | K262211 | [https://www\.accessdata\.fda\.gov/scripts/cdrh/cfdocs/cfpmn/pmn\.cfm?ID=K262211](<https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfpmn/pmn.cfm?ID=K262211>) |
| Momcozy Wearable Breast Pump \(Model: BP334, BP334\-A, BP334\-B, BP334\-C, BP334\-D, BP434\) | Shenzhen Root Innovation Technology Co\., Ltd\. | Substantially Equivalent | 2026\-04\-29 | Obstetrics/Gynecology | 2 | K253914 | [https://www\.accessdata\.fda\.gov/scripts/cdrh/cfdocs/cfpmn/pmn\.cfm?ID=K253914](<https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfpmn/pmn.cfm?ID=K253914>) |
| Helo Thrombectomy System | Endovascular Engineering, Inc\. | Substantially Equivalent | 2025\-12\-18 | Cardiovascular | 2 | K252956 | [https://www\.accessdata\.fda\.gov/scripts/cdrh/cfdocs/cfpmn/pmn\.cfm?ID=K252956](<https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfpmn/pmn.cfm?ID=K252956>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| device\_name | text |
| applicant | text |
| decision | text |
| decision\_date | text |
| medical\_specialty | text |
| device\_class | text |
| k\_number | text |
| fda\_record\_url | text |
| applicant\_city | text |
| applicant\_country | text |
| applicant\_state | text |
| clearance\_type | text |
| date\_received | text |
| product\_code | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["published"]
  n1["plan"]
  n2["api#95;pages"]
  n3["select#95;new"]
  n4["verify#95;records"]
  n5["validated"]
  n6["decisions"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n0 --> n1
  n0 --> n1
```

- **published**: Previously saved FDA decisions, used to add only new clearance numbers\.
- **plan**: Count decisions in the 52\-week window and plan small API pages\.
- **api\_pages**: Read API pages and retain only the requested non\-personal fields\.
- **select\_new**: Remove saved clearance numbers and allow at most 5,000 published additions per UTC month\.
- **verify\_records**: Check a reproducible random sample of ten new decisions against FDA record pages and report the findings\.
- **validated**: Count skipped records and validate the exact output fields and unique clearance numbers\.
- **decisions**: sink

## Version history

- 2026-10-30T09:04:14.779043Z: v1: Created a private incremental FDA 510\(k\) decision collection with monthly limits and per\-record checks\.
- 2026-10-30T09:10:04.863417Z: v2: Kept decisions with blank product codes or specialties and replaced full FDA page checking with a random ten\-record check\. De Novo decisions remain excluded and counted\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/fda-510-k-clearance-decisions-77a1978440d2?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
