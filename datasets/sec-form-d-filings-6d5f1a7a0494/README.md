# SEC Form D Filings Search: Private Offering Notices

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Search SEC Form D and Form D/A filings for issuer details, claimed exemptions, offering amounts, amounts sold, first\-sale dates and filing links\.

[Get the full dataset for free](https://www.jsonify.com/datasets/sec-form-d-filings-6d5f1a7a0494?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 4
- Last published: 2026-12-14T09:43:06.146147Z

## The brief

> I need this data: Search SEC Form D and Form D/A filings for issuer details, claimed exemptions, offering amounts, amounts sold, first\-sale dates and filing links\.

Summary from the public dataset description.

## SEC Form D filings / filings

6,467 total rows · 50 sampled · Output revision 8
Published: 2026-12-14T09:43:06.146147Z · Producing pipeline version: 4

[CSV sample](outputs/c449a470b322/filings-4b3249d71f72/sample.csv) · [JSON sample](outputs/c449a470b322/filings-4b3249d71f72/sample.json) · [Schema](outputs/c449a470b322/filings-4b3249d71f72/schema.json)

| issuer\_name | filing\_date | total\_offering\_amount\_usd | total\_amount\_sold\_usd | total\_remaining\_usd | industry\_group | issuer\_city | issuer\_state |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DocToMe, Inc\. | 2026\-11\-24 | 14999994 | 14999994 | 0 | Other Technology | GIG HARBOR | WA |
| Angle Health, Inc\. | 2026\-10\-29 | 600000001 | 591524799 | 8475202 | Other | SAN FRANCISCO | CA |
| Lucki Capital UAE Fund LP | 2026\-12\-04 | 30000000 | 0 | 30000000 | Pooled Investment Fund | CHARLOTTE | NC |
| BEEVIVA LLC | 2026\-11\-25 | 90000 | 30000 | 60000 | Other | NAPERVILLE | IL |
| NVP Coinvest Mottu, LP | 2026\-11\-06 | None | 0 | None | Pooled Investment Fund | NEW YORK | NY |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| issuer\_name | text |
| filing\_date | text |
| total\_offering\_amount\_usd | double precision |
| total\_amount\_sold\_usd | double precision |
| total\_remaining\_usd | double precision |
| industry\_group | text |
| issuer\_city | text |
| issuer\_state | text |
| filing\_url | text |
| accession\_number | text |
| cik | text |
| date\_of\_first\_sale | text |
| entity\_type | text |
| federal\_exemptions | text |
| first\_sale\_yet\_to\_occur | boolean |
| form\_type | text |
| is\_amendment | boolean |
| jurisdiction\_of\_incorporation | text |
| minimum\_investment\_usd | double precision |
| offering\_amount\_indefinite | boolean |
| revenue\_range | text |
| total\_number\_already\_invested | integer |
| year\_of\_incorporation | integer |

## How the pipeline works

```mermaid
flowchart LR
  n0["published"]
  n1["days"]
  n2["indexes"]
  n3["reserve"]
  n4["filings"]
  n5["validate"]
  n6["filings"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n0 --> n1
  n0 --> n1
```

- **published**: Previously saved filings used to exclude existing accession numbers\.
- **days**: Select SEC daily indexes within the previous ten completed UTC calendar days\.
- **indexes**: Read each SEC form index and retain only D and D/A filing links\.
- **reserve**: Deduplicate new filings and reserve no more than 10,000 distinct filings per UTC month\.
- **filings**: Read and checkpoint each filing, retaining only the specified non\-personal issuer and offering fields\.
- **validate**: Count skipped documents and verify unique accession numbers before saving the new filing batch\.
- **filings**: One row per SEC Form D or D/A filing, without people or contact details\.

## Version history

- 2026-11-05T11:48:34.455281Z: v1: Create private incremental SEC Form D collection with requested fields and monthly limit\.
- 2026-11-05T11:53:56.561402Z: v2: Resolve primary issuer identity for filings listed under multiple issuers\.
- 2026-11-05T12:10:52.133260Z: v3: Check the prior ten completed UTC days on every refresh and read fresh SEC indexes to catch late additions\.
- 2026-11-10T08:03:22.961604Z: v4: Raised the monthly filing limit from 5,000 to 10,000\. All other collection behavior and settings remain unchanged\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/sec-form-d-filings-6d5f1a7a0494?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
