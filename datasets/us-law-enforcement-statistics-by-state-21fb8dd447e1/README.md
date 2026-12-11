# FBI Crime Data Explorer data: US police officers by state dataset

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

State\-level police staffing, agency reporting and estimated violent crime data from FBI Crime Data Explorer public downloads\. Export to CSV, JSON or Google Sheets\.

[Get the full dataset for free](https://www.jsonify.com/datasets/us-law-enforcement-statistics-by-state-21fb8dd447e1?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 1
- Last published: 2026-12-07T08:01:21.742389Z

## The brief

> I need this data: State\-level police staffing, agency reporting and estimated violent crime data from FBI Crime Data Explorer public downloads\. Export to CSV, JSON or Google Sheets\.

Summary from the public dataset description.

## US Law Enforcement Statistics by State / state\_statistics

510 total rows · 50 sampled · Output revision 2
Published: 2026-12-07T08:01:21.742389Z · Producing pipeline version: 1

[CSV sample](outputs/fb0c54c5501a/state-statistics-14c26838b7db/sample.csv) · [JSON sample](outputs/fb0c54c5501a/state-statistics-14c26838b7db/sample.json) · [Schema](outputs/fb0c54c5501a/state-statistics-14c26838b7db/schema.json)

| agencies\_reporting | capture\_date | capture\_key | civilian\_employees | data\_year | estimated\_violent\_crime\_per\_100000 | nibrs\_participating\_agencies | officers\_per\_1000\_residents |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 138 | 2026\-12\-07 | 2026\-12\-07:2024:UT | 3388 | 2024 | 232\.79 | 138 | 1\.711 |
| 649 | 2026\-12\-07 | 2026\-12\-07:2021:OH | 3843 | 2021 | 317\.41 | 649 | 2\.313 |
| 406 | 2026\-12\-07 | 2026\-12\-07:2023:MN | 5864 | 2023 | 262\.92 | 406 | 1\.735 |
| 466 | 2026\-12\-06 | 2026\-12\-06:2022:SC | 4203 | 2022 | 499\.01 | 466 | 2\.341 |
| 263 | 2026\-12\-07 | 2026\-12\-07:2022:IA | 3104 | 2022 | 290\.73 | 263 | 1\.783 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| agencies\_reporting | integer |
| capture\_date | text |
| capture\_key | text |
| civilian\_employees | integer |
| data\_year | integer |
| estimated\_violent\_crime\_per\_100000 | double precision |
| nibrs\_participating\_agencies | integer |
| officers\_per\_1000\_residents | double precision |
| population\_covered | integer |
| source\_name | text |
| source\_url | text |
| staffing\_reporting\_agencies | integer |
| state | text |
| state\_abbr | text |
| sworn\_officers | integer |
| total\_agencies | integer |
| total\_law\_enforcement\_employees | integer |

## How the pipeline works

```mermaid
flowchart LR
  n0["fbi#95;source"]
  n1["find#95;releases"]
  n2["read#95;staffing"]
  n3["check#95;coverage"]
  n4["state#95;statistics"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n0 --> n1
  n0 --> n1
```

- **fbi\_source**: Official FBI Crime Data Explorer download catalog\.
- **find\_releases**: Find the latest five annual staffing releases and read FBI crime reporting participation and violent crime estimates\.
- **read\_staffing**: Read official state staffing totals and join the matching crime reporting figures by year and jurisdiction\.
- **check\_coverage**: Confirm exactly one staffing row for every state and DC in each selected data year\.
- **state\_statistics**: Annual FBI state and DC aggregates for each capture date\.

## Version history

- 2026-12-06T08:20:01.940768Z: v1: Adds weekly FBI staffing and crime reporting statistics for all 50 states and DC, with capture history\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/us-law-enforcement-statistics-by-state-21fb8dd447e1?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
