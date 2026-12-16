# FBI Crime Data Explorer data: US police officers by state dataset

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

State\-level police staffing, agency reporting and estimated violent crime data from FBI Crime Data Explorer public downloads\. Export to CSV, JSON or Google Sheets\.

[Get the full dataset for free](https://www.jsonify.com/datasets/us-law-enforcement-statistics-by-state-21fb8dd447e1?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 1
- Last published: 2026-12-14T08:00:59.987450Z

## The brief

> I need this data: State\-level police staffing, agency reporting and estimated violent crime data from FBI Crime Data Explorer public downloads\. Export to CSV, JSON or Google Sheets\.

Summary from the public dataset description.

## US Law Enforcement Statistics by State / state\_statistics

765 total rows · 50 sampled · Output revision 3
Published: 2026-12-14T08:00:59.987450Z · Producing pipeline version: 1

[CSV sample](outputs/fb0c54c5501a/state-statistics-14c26838b7db/sample.csv) · [JSON sample](outputs/fb0c54c5501a/state-statistics-14c26838b7db/sample.json) · [Schema](outputs/fb0c54c5501a/state-statistics-14c26838b7db/schema.json)

| state | data\_year | sworn\_officers | officers\_per\_1000\_residents | estimated\_violent\_crime\_per\_100000 | state\_abbr | source\_name | source\_url |
| --- | --- | --- | --- | --- | --- | --- | --- |
| North Carolina | 2021 | 23788 | 2\.258 | 419\.54 | NC | FBI Crime Data Explorer / Uniform Crime Reporting Program | [https://cde\.ucr\.cjis\.gov/LATEST/webapp/\#/pages/downloads](<https://cde.ucr.cjis.gov/LATEST/webapp/#/pages/downloads>) |
| Utah | 2024 | 5844 | 1\.711 | 232\.79 | UT | FBI Crime Data Explorer / Uniform Crime Reporting Program | [https://cde\.ucr\.cjis\.gov/LATEST/webapp/\#/pages/downloads](<https://cde.ucr.cjis.gov/LATEST/webapp/#/pages/downloads>) |
| Ohio | 2021 | 10922 | 2\.313 | 317\.41 | OH | FBI Crime Data Explorer / Uniform Crime Reporting Program | [https://cde\.ucr\.cjis\.gov/LATEST/webapp/\#/pages/downloads](<https://cde.ucr.cjis.gov/LATEST/webapp/#/pages/downloads>) |
| Utah | 2021 | 5446 | 1\.638 | 259\.14 | UT | FBI Crime Data Explorer / Uniform Crime Reporting Program | [https://cde\.ucr\.cjis\.gov/LATEST/webapp/\#/pages/downloads](<https://cde.ucr.cjis.gov/LATEST/webapp/#/pages/downloads>) |
| Minnesota | 2023 | 9946 | 1\.735 | 262\.92 | MN | FBI Crime Data Explorer / Uniform Crime Reporting Program | [https://cde\.ucr\.cjis\.gov/LATEST/webapp/\#/pages/downloads](<https://cde.ucr.cjis.gov/LATEST/webapp/#/pages/downloads>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| state | text |
| data\_year | integer |
| sworn\_officers | integer |
| officers\_per\_1000\_residents | double precision |
| estimated\_violent\_crime\_per\_100000 | double precision |
| state\_abbr | text |
| source\_name | text |
| source\_url | text |
| population\_covered | integer |
| civilian\_employees | integer |
| total\_law\_enforcement\_employees | integer |
| total\_agencies | integer |
| agencies\_reporting | integer |
| staffing\_reporting\_agencies | integer |
| nibrs\_participating\_agencies | integer |
| capture\_date | text |
| capture\_key | text |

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
