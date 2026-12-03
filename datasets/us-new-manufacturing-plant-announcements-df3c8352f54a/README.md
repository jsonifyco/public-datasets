# New Manufacturing Plants: US Plant Announcements from 6 States

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

New manufacturing plants announced in the US: company, city, county, stated investment and new jobs from 6 state economic development agencies, refreshed weekly\.

[Get the full dataset for free](https://www.jsonify.com/datasets/us-new-manufacturing-plant-announcements-df3c8352f54a?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 1
- Last published: 2026-12-03T10:22:32.666403Z

## The brief

> I need this data: New manufacturing plants announced in the US: company, city, county, stated investment and new jobs from 6 state economic development agencies, refreshed weekly\.

Summary from the public dataset description.

## US New Manufacturing Plant Announcements / Announcements

204 total rows · 50 sampled · Output revision 4
Published: 2026-12-03T10:22:32.666403Z · Producing pipeline version: 1

[CSV sample](outputs/ffa86e28bc70/announcements-fe02680f2479/sample.csv) · [JSON sample](outputs/ffa86e28bc70/announcements-fe02680f2479/sample.json) · [Schema](outputs/ffa86e28bc70/announcements-fe02680f2479/schema.json)

| row\_key | state | agency | announcement\_date | company\_name | project\_type | industry | city |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 8aecce44cd58447d35d14d59f23a11265a34fa641e5784eea5460d8ef9c7b996 | NC | North Carolina Department of Commerce | 2026\-11\-30 | Image Diagnostics Inc\. | expansion | Medical equipment manufacturing | Marion |
| 3fd470800291b9152cbf2f67bf02177e99dc2d1e731539f158bd2bf2fec3ceef | LA | Louisiana Economic Development | 2026\-12\-02 | CHS Inc\. and OCP North America | new | Fertilizer manufacturing \(phosphate\-based crop nutrients\) | Waggaman |
| f4a34afac6fbc7d47b8eb9a451c81963a82ed3683e15c938d67a5fb009ad7332 | TN | Tennessee Department of Economic and Community Development | 2026\-11\-12 | Acumen Co\., Ltd\. | new | Oral care products manufacturing | Gallatin |
| bb3c523a5589cc34e7127c6163f44fc4194f500c94574c6a60f940e15b097e05 | SC | South Carolina Department of Commerce | 2026\-11\-18 | Alpitronic Americas, Inc\. | new | EV charging equipment manufacturing | Fort Mill |
| 14498ab18b5f82ac8acc68c5ba1998d30f052e4ea19f53dc6a0c97f7ccdbd2e8 | LA | Louisiana Economic Development | 2026\-11\-19 | LA Gypsum | new | Gypsum wallboard manufacturing | None |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| row\_key | text |
| state | text |
| agency | text |
| announcement\_date | text |
| company\_name | text |
| project\_type | text |
| industry | text |
| city | text |
| county | text |
| investment\_usd | double precision |
| jobs\_new | double precision |
| headline | text |
| source\_url | text |
| first\_seen\_at | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["existing"]
  n1["agencies"]
  n2["lists"]
  n3["merge"]
  n4["Announcements"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n0 --> n1
  n0 --> n2
  n0 --> n3
```

- **existing**: Published announcements with original observation times
- **agencies**: Start with the six selected state newsrooms\.
- **lists**: Read and checkpoint qualifying links in six independent state archives\.
- **merge**: Keep the first observation time and limit monthly additions\.
- **Announcements**: sink

## Version history

- 2026-12-03T10:08:15.797601Z: v1: Refresh the corrected dataset over a rolling 30\-day window, reuse saved releases, and recognize abbreviated dollar figures and jobs stated in thousands\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/us-new-manufacturing-plant-announcements-df3c8352f54a?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
