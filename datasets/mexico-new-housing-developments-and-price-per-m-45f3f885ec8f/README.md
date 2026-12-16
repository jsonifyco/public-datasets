# Mexico New Housing Developments and Prices per m²

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

A saved sample of residential developments in Querétaro, San Miguel de Allende, Mexico City, and Guadalajara/Zapopan, with advertised prices and housing details\.

[Get the full dataset for free](https://www.jsonify.com/datasets/mexico-new-housing-developments-and-price-per-m-45f3f885ec8f?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-11-16T12:25:31.824093Z

## The brief

> I need this data: A saved sample of residential developments in Querétaro, San Miguel de Allende, Mexico City, and Guadalajara/Zapopan, with advertised prices and housing details\.

Summary from the public dataset description.

## Mexico New Housing Developments and Price per m² / main

144 total rows · 50 sampled · Output revision 1
Published: 2026-11-16T12:25:31.824093Z · Producing pipeline version: 1

[CSV sample](outputs/8ea6cac86939/main-0d6e4079e367/sample.csv) · [JSON sample](outputs/8ea6cac86939/main-0d6e4079e367/sample.json) · [Schema](outputs/8ea6cac86939/main-0d6e4079e367/schema.json)

| development\_name | developer\_name | city | price\_from\_mxn | currency | price\_to\_mxn | price\_per\_m2\_mxn | paired\_model\_price\_mxn |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Casa Colón | GDC Desarrollos | CDMX | 3904841 | MXN | None | 95240\.02 | None |
| Nuvola Juan Palomar | None | Guadalajara | 3693610 | MXN | 6512062 | 86158\.39 | None |
| Empresa 66 | None | CDMX | 6394500 | MXN | 10170000 | 66609\.38 | 6394500 |
| Quierocasa Río Consulado | Quierocasa | CDMX | 2089046 | MXN | 3324918 | 50399\.18 | 2089046 |
| Amaia | Grupo CAISA | Querétaro | 3396140 | MXN | 5020538 | 35651\.27 | 4035443 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| development\_name | text |
| developer\_name | text |
| city | text |
| price\_from\_mxn | double precision |
| currency | text |
| price\_to\_mxn | double precision |
| price\_per\_m2\_mxn | double precision |
| paired\_model\_price\_mxn | double precision |
| paired\_model\_price\_per\_m2\_mxn | double precision |
| paired\_model\_name | text |
| paired\_model\_surface\_m2 | double precision |
| surface\_from\_m2 | double precision |
| surface\_to\_m2 | double precision |
| surface\_basis | text |
| bedrooms\_from | integer |
| bedrooms\_to | double precision |
| property\_type | text |
| municipality | text |
| neighbourhood | text |
| stage | text |
| delivery\_date\_text | text |
| number\_of\_units | integer |
| advertiser\_name | text |
| amenities | text |
| source\_url | text |
| source\_urls | text |
| paired\_model\_source\_url | text |
| evidence\_url | text |
| source | text |
| source\_type | text |
| price\_evidence | text |
| area\_evidence | text |
| price\_per\_m2\_basis | text |
| range\_basis | text |
| lot\_surface\_from\_m2 | integer |
| lot\_surface\_to\_m2 | integer |
| last\_updated | text |
| listing\_date | text |
| latitude | double precision |
| longitude | double precision |
| coordinate\_precision | text |
| quality\_notes | text |
| source\_observation\_count | integer |
| scraped\_at | text |
| development\_key | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["saved"]
  n1["prepare"]
  n2["main"]
  n1 --> n2
  n0 --> n1
  n0 --> n1
```

- **saved**: Read the already saved 144\-development sample without revisiting source websites\.
- **prepare**: Preserve the saved project fields and observation dates, check the complete sample, and sort the main markets first\.
- **main**: Saved Mexican new housing developments with original prices, floor areas and source evidence\.

## Version history

- 2026-11-16T12:25:06.230175Z: v1: Prepared the existing 144\-development Mexico housing sample for a neutral public dataset page\. Saved fields, source links and original observation dates are preserved\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/mexico-new-housing-developments-and-price-per-m-45f3f885ec8f?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
