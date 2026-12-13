# Texas insurance receiverships and insolvencies: TDI and TPCIGA data

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Texas Department of Insurance receivership listings and the Texas Property and Casualty Insurance Guaranty Association liquidation directory, with published placement, liquidation and closure dates where available\. The dataset can be exported to CSV or Google Sheets\.

[Get the full dataset for free](https://www.jsonify.com/datasets/texas-insurance-company-receiverships-e519ee9a85b0?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 3
- Last published: 2026-12-07T08:08:10.042831Z

## The brief

> I need this data: Texas Department of Insurance receivership listings and the Texas Property and Casualty Insurance Guaranty Association liquidation directory, with published placement, liquidation and closure dates where available\. The dataset can be exported to CSV or Google Sheets\.

Summary from the public dataset description.

## Texas Insurance Company Receiverships / receiverships

702 total rows · 50 sampled · Output revision 6
Published: 2026-12-07T08:08:10.042831Z · Producing pipeline version: 3

[CSV sample](outputs/d03bd13018e8/receiverships-dec6f28e2698/sample.csv) · [JSON sample](outputs/d03bd13018e8/receiverships-dec6f28e2698/sample.json) · [Schema](outputs/d03bd13018e8/receiverships-dec6f28e2698/schema.json)

| company\_name | date\_closed | date\_placed | line\_of\_business | raw\_status | receivership\_type | source | source\_url |
| --- | --- | --- | --- | --- | --- | --- | --- |
| National Benefit Life Ins\. Co\. | 1995\-05\-08 | 1990\-08\-23 | LAH | None | None | TDI historic | [https://www\.tdi\.texas\.gov/receiverships/documents/historicrcvrshp\.pdf\#page=10](<https://www.tdi.texas.gov/receiverships/documents/historicrcvrshp.pdf#page=10>) |
| American Agency Lloyds | 1957\-11\-25 | 1940\-01\-05 | P&amp;C | None | None | TDI historic | [https://www\.tdi\.texas\.gov/receiverships/documents/historicrcvrshp\.pdf\#page=1](<https://www.tdi.texas.gov/receiverships/documents/historicrcvrshp.pdf#page=1>) |
| Mutual Protective Association, et al | 1976\-03\-16 | 1966\-05\-17 | None | None | None | TDI historic | [https://www\.tdi\.texas\.gov/receiverships/documents/historicrcvrshp\.pdf\#page=10](<https://www.tdi.texas.gov/receiverships/documents/historicrcvrshp.pdf#page=10>) |
| Legal Protective Life Ins\. Co\. | 1994\-07\-26 | 1990\-10\-17 | LAH | None | None | TDI historic | [https://www\.tdi\.texas\.gov/receiverships/documents/historicrcvrshp\.pdf\#page=8](<https://www.tdi.texas.gov/receiverships/documents/historicrcvrshp.pdf#page=8>) |
| Lloyds of America Ins\. Co\. | 1992\-01\-24 | 1982\-09\-27 | P&amp;C | None | None | TDI historic | [https://www\.tdi\.texas\.gov/receiverships/documents/historicrcvrshp\.pdf\#page=8](<https://www.tdi.texas.gov/receiverships/documents/historicrcvrshp.pdf#page=8>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| company\_name | text |
| date\_closed | text |
| date\_placed | text |
| line\_of\_business | text |
| raw\_status | text |
| receivership\_type | text |
| source | text |
| source\_url | text |
| status | text |
| date\_placed\_source\_url | text |
| directory\_date | text |
| domicile\_state | text |
| liquidation\_date | text |
| liquidation\_date\_source\_url | text |
| matched\_tdi\_case\_key | text |
| tdi\_case\_key | text |
| tdi\_match\_status | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["sources"]
  n1["read#95;cases"]
  n2["document#95;scope"]
  n3["case#95;documents"]
  n4["reconcile"]
  n5["receiverships"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
```

- **sources**: Select TDI's Texas case list and the full historical PDF\.
- **read\_cases**: Read all pages of closed historical cases and all three sections of the Texas case list\.
- **document\_scope**: Record the full live\-list count before checking case documents\.
- **case\_documents**: Read linked court documents for each TDI live case and verify date evidence against the document text\.
- **reconcile**: Match the same case across the two sources while retaining separate placements and reopened episodes\.
- **receiverships**: One company per TDI receivership episode, with the status and dates TDI publishes\.

## Version history

- 2026-11-21T11:23:34.246822Z: v1: Combined TDI's current and historic lists into one dataset, keeping separate reopened cases and source links\.
- 2026-11-21T12:28:42.674743Z: v2: Added sourced placement and liquidation dates, TPCIGA records with linked TDI matches, and separate records for the three Members insurers\.
- 2026-11-21T12:43:53.645592Z: v3: Corrected ACCC's effective liquidation date and removed a Petrosurance match to an earlier, closed estate\.

## Recorded repairs

- 2026-12-07T08:02:54.232464Z: no change
- 2026-12-07T08:03:38.810823Z: repaired
- 2026-12-07T08:08:43.024113Z: repaired

[Get the full dataset for free](https://www.jsonify.com/datasets/texas-insurance-company-receiverships-e519ee9a85b0?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
