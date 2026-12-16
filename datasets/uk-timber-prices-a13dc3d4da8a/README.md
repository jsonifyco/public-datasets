# Official UK timber price indices

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Official real and nominal timber price benchmarks for Great Britain and the United Kingdom\.

[Get the full dataset for free](https://www.jsonify.com/datasets/uk-timber-prices-a13dc3d4da8a?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 2
- Last published: 2026-12-02T12:04:31.716083Z

## The brief

> I need this data: Official real and nominal timber price benchmarks for Great Britain and the United Kingdom\.

Summary from the public dataset description.

## UK timber price indices / Timber price indices

406 total rows · 50 sampled · Output revision 3
Published: 2026-12-02T12:04:31.716083Z · Producing pipeline version: 2

[CSV sample](outputs/ee2f80282e6c/timber-price-indices-15f55cb82fab/sample.csv) · [JSON sample](outputs/ee2f80282e6c/timber-price-indices-15f55cb82fab/sample.json) · [Schema](outputs/ee2f80282e6c/timber-price-indices-15f55cb82fab/schema.json)

| index\_name | geography | period | value | release\_url | source\_url | frequency | base |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Coniferous Standing Sales Price Index \(nominal terms\) | Great Britain | 1996\-09\-30 | 68\.1 | [https://www\.forestresearch\.gov\.uk/publications/timber\-price\-indices\-data\-to\-september\-2026/](<https://www.forestresearch.gov.uk/publications/timber-price-indices-data-to-september-2026/>) | [https://cdn\.forestresearch\.gov\.uk/2026/11/TPI112026\.ods](<https://cdn.forestresearch.gov.uk/2026/11/TPI112026.ods>) | 12 months ending | Sep 2026 = 100 |
| Coniferous Standing Sales Price Index \(nominal terms\) | Great Britain | 2015\-03\-31 | 68\.5 | [https://www\.forestresearch\.gov\.uk/publications/timber\-price\-indices\-data\-to\-september\-2026/](<https://www.forestresearch.gov.uk/publications/timber-price-indices-data-to-september-2026/>) | [https://cdn\.forestresearch\.gov\.uk/2026/11/TPI112026\.ods](<https://cdn.forestresearch.gov.uk/2026/11/TPI112026.ods>) | 12 months ending | Sep 2026 = 100 |
| Coniferous Standing Sales Price Index \(nominal terms\) | Great Britain | 2021\-03\-31 | 109\.3 | [https://www\.forestresearch\.gov\.uk/publications/timber\-price\-indices\-data\-to\-september\-2026/](<https://www.forestresearch.gov.uk/publications/timber-price-indices-data-to-september-2026/>) | [https://cdn\.forestresearch\.gov\.uk/2026/11/TPI112026\.ods](<https://cdn.forestresearch.gov.uk/2026/11/TPI112026.ods>) | 12 months ending | Sep 2026 = 100 |
| Other conifers Sawlog Price Index \(real terms\) | Great Britain | 2024\-09\-30 | 118\.2 | [https://www\.forestresearch\.gov\.uk/publications/timber\-price\-indices\-data\-to\-september\-2026/](<https://www.forestresearch.gov.uk/publications/timber-price-indices-data-to-september-2026/>) | [https://cdn\.forestresearch\.gov\.uk/2026/11/TPI112026\.ods](<https://cdn.forestresearch.gov.uk/2026/11/TPI112026.ods>) | 6 months ending | Sep 2026 = 100 |
| Coniferous Standing Sales Price Index \(real terms\) | Great Britain | 2018\-09\-30 | 150\.1 | [https://www\.forestresearch\.gov\.uk/publications/timber\-price\-indices\-data\-to\-september\-2026/](<https://www.forestresearch.gov.uk/publications/timber-price-indices-data-to-september-2026/>) | [https://cdn\.forestresearch\.gov\.uk/2026/11/TPI112026\.ods](<https://cdn.forestresearch.gov.uk/2026/11/TPI112026.ods>) | 12 months ending | Sep 2026 = 100 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| index\_name | text |
| geography | text |
| period | text |
| value | double precision |
| release\_url | text |
| source\_url | text |
| frequency | text |
| base | text |
| publisher | text |
| series\_code | text |
| status | text |
| quality\_rating | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["release#95;sources"]
  n1["official#95;publishers"]
  n2["read#95;releases"]
  n3["validate#95;indices"]
  n4["Timber price indices"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n0 --> n1
  n0 --> n1
```

- **release\_sources**: Official release hubs and most recently confirmed Forest Research bulletin\.
- **official\_publishers**: Track the two official bulletin series separately\.
- **read\_releases**: Resolve and validate the latest official release and read its downloadable workbook\.
- **validate\_indices**: Reject duplicate or missing series and list each series newest first\.
- **Timber price indices**: Official historical timber price indices from Forest Research and DBT / ONS\.

## Version history

- 2026-11-30T15:26:30.633782Z: v1: Adds official UK timber benchmarks, with the index base, publication period and source for each observation\.
- 2026-12-02T12:04:10.837453Z: v2: The timber indices refresh now reads DBT’s Excel tables as well as OpenDocument workbooks\. It keeps the same index series and publication labels\.

## Recorded repairs

- 2026-12-02T12:02:01.040020Z: no change
- 2026-12-02T12:03:04.833637Z: no change
- 2026-12-02T12:05:56.933691Z: repair failed

[Get the full dataset for free](https://www.jsonify.com/datasets/uk-timber-prices-a13dc3d4da8a?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
