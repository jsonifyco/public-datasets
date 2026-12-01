# Official UK timber price indices

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Official real and nominal timber price benchmarks for Great Britain and the United Kingdom\.

[Get the full dataset for free](https://www.jsonify.com/datasets/uk-timber-prices-a13dc3d4da8a?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-12-01T08:58:55.174253Z

## The brief

> I need this data: Official real and nominal timber price benchmarks for Great Britain and the United Kingdom\.

Summary from the public dataset description.

## UK timber price indices / Timber price indices

406 total rows · 50 sampled · Output revision 2
Published: 2026-12-01T08:58:55.174253Z · Producing pipeline version: 1

[CSV sample](outputs/ee2f80282e6c/timber-price-indices-15f55cb82fab/sample.csv) · [JSON sample](outputs/ee2f80282e6c/timber-price-indices-15f55cb82fab/sample.json) · [Schema](outputs/ee2f80282e6c/timber-price-indices-15f55cb82fab/schema.json)

| base | frequency | geography | index\_name | period | publisher | quality\_rating | release\_url |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Sep 2026 = 100 | 12 months ending | Great Britain | Coniferous Standing Sales Price Index \(nominal terms\) | 1996\-03\-31 | Forest Research | None | [https://www\.forestresearch\.gov\.uk/publications/timber\-price\-indices\-data\-to\-september\-2026/](<https://www.forestresearch.gov.uk/publications/timber-price-indices-data-to-september-2026/>) |
| Sep 2026 = 100 | 12 months ending | Great Britain | Coniferous Standing Sales Price Index \(nominal terms\) | 1995\-03\-31 | Forest Research | None | [https://www\.forestresearch\.gov\.uk/publications/timber\-price\-indices\-data\-to\-september\-2026/](<https://www.forestresearch.gov.uk/publications/timber-price-indices-data-to-september-2026/>) |
| Sep 2026 = 100 | 12 months ending | Great Britain | Coniferous Standing Sales Price Index \(real terms\) | 2005\-09\-30 | Forest Research | None | [https://www\.forestresearch\.gov\.uk/publications/timber\-price\-indices\-data\-to\-september\-2026/](<https://www.forestresearch.gov.uk/publications/timber-price-indices-data-to-september-2026/>) |
| Sep 2026 = 100 | 12 months ending | Great Britain | Coniferous Standing Sales Price Index \(real terms\) | 2009\-03\-31 | Forest Research | None | [https://www\.forestresearch\.gov\.uk/publications/timber\-price\-indices\-data\-to\-september\-2026/](<https://www.forestresearch.gov.uk/publications/timber-price-indices-data-to-september-2026/>) |
| 2015 = 100 | Monthly | United Kingdom | Particle board | 2026\-01 | DBT / ONS | C | [https://www\.gov\.uk/government/statistics/building\-materials\-and\-components\-statistics\-october\-2026](<https://www.gov.uk/government/statistics/building-materials-and-components-statistics-october-2026>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| base | text |
| frequency | text |
| geography | text |
| index\_name | text |
| period | text |
| publisher | text |
| quality\_rating | text |
| release\_url | text |
| series\_code | text |
| source\_url | text |
| status | text |
| value | double precision |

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

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/uk-timber-prices-a13dc3d4da8a?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
