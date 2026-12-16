# BLOXOME EU Building and Parcel Sample

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

BLOXOME EU building and parcel sample with address, location, building attributes, and transaction fields\.

[Get the full dataset for free](https://www.jsonify.com/datasets/bloxome-eu-building-and-parcel-sample-023cb9bef779?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-11-10T12:09:59.030747Z

## The brief

> I need this data: BLOXOME EU building and parcel sample with address, location, building attributes, and transaction fields\.

Summary from the public dataset description.

## BLOXOME EU building and parcel sample / main

400 total rows · 50 sampled · Output revision 2
Published: 2026-11-10T12:09:59.030747Z · Producing pipeline version: 1

[CSV sample](outputs/79ea966c7c60/main-0d6e4079e367/sample.csv) · [JSON sample](outputs/79ea966c7c60/main-0d6e4079e367/sample.json) · [Schema](outputs/79ea966c7c60/main-0d6e4079e367/schema.json)

| address | city | country | last\_transaction\_price\_eur | last\_transaction\_date | source\_url | use\_type | year\_built |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CL FELIPE III 3 | Madrid | Spain | None | None | [https://www1\.sedecatastro\.gob\.es/CYCBienInmueble/OVCListaBienes\.aspx?rc1=0143519&amp;rc2=VK4704C](<https://www1.sedecatastro.gob.es/CYCBienInmueble/OVCListaBienes.aspx?rc1=0143519&amp;rc2=VK4704C>) | residential | 1850 |
| CL POSTAS 28 | Madrid | Spain | None | None | [https://www1\.sedecatastro\.gob\.es/CYCBienInmueble/OVCListaBienes\.aspx?rc1=0143805&amp;rc2=VK4704C](<https://www1.sedecatastro.gob.es/CYCBienInmueble/OVCListaBienes.aspx?rc1=0143805&amp;rc2=VK4704C>) | residential | 1820 |
| 1 RUE DES PYRAMIDES 75001 | Paris | France | 28400 | 2025\-12\-01 | [https://files\.data\.gouv\.fr/geo\-dvf/latest/csv/2025/communes/75/75101\.csv](<https://files.data.gouv.fr/geo-dvf/latest/csv/2025/communes/75/75101.csv>) | ancillary | None |
| 62 RUE DE L ARBRE SEC 75001 | Paris | France | 480000 | 2025\-12\-19 | [https://files\.data\.gouv\.fr/geo\-dvf/latest/csv/2025/communes/75/75101\.csv](<https://files.data.gouv.fr/geo-dvf/latest/csv/2025/communes/75/75101.csv>) | residential | None |
| 28 RUE PIERRE LESCOT 75001 | Paris | France | 264830 | 2025\-11\-03 | [https://files\.data\.gouv\.fr/geo\-dvf/latest/csv/2025/communes/75/75101\.csv](<https://files.data.gouv.fr/geo-dvf/latest/csv/2025/communes/75/75101.csv>) | residential | None |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| address | text |
| city | text |
| country | text |
| last\_transaction\_price\_eur | double precision |
| last\_transaction\_date | text |
| source\_url | text |
| use\_type | text |
| year\_built | integer |
| floor\_area\_m2 | double precision |
| footprint\_area\_m2 | double precision |
| units | integer |
| record\_type | text |
| source | text |
| source\_use\_type | text |
| floor\_area\_basis | text |
| units\_basis | text |
| transaction\_price\_scope | text |
| transaction\_coverage | text |
| coordinate\_basis | text |
| latitude | double precision |
| longitude | double precision |
| notes | text |
| parcel\_building\_id | text |
| transaction\_id | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["sources"]
  n1["collect"]
  n2["validate"]
  n3["main"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

- **sources**: Select the four public register sources used in the BLOXOME sample\.
- **collect**: Recollect 100 building or parcel records per source, join register details and normalize the existing sample columns\.
- **validate**: Require 400 unique records, 100 from each source, and validate identifiers, addresses, coordinates and schema before publication\.
- **main**: Private BLOXOME building and parcel sample in the existing 24\-column schema\.

## Version history

- 2026-11-10T12:09:04.299056Z: v1: Saved the four\-source BLOXOME sample as a private collector that recreates 400 records in the existing dataset schema\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/bloxome-eu-building-and-parcel-sample-023cb9bef779?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
