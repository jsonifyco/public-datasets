# Public Finance and Company Directories

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

A collection of examples from public market, economic, and company directory sources\.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-finance-and-company-directories-6a1aa6cc6fed?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-12-15T17:07:47.204479Z

## The brief

> I need this data: A collection of examples from public market, economic, and company directory sources\.

Summary from the public dataset description.

## Public finance and company directories / Examples

36 total rows · 10 sampled · Output revision 1
Published: 2026-12-15T17:07:47.204479Z · Producing pipeline version: 1

[CSV sample](outputs/ab9f2619a4b9/examples-e68ee04dff59/sample.csv) · [JSON sample](outputs/ab9f2619a4b9/examples-e68ee04dff59/sample.json) · [Schema](outputs/ab9f2619a4b9/examples-e68ee04dff59/schema.json)

| title | source\_url | facts | source\_slug | source\_dataset\_version | source\_dataset\_id |
| --- | --- | --- | --- | --- | --- |
| 500 Global portfolio company | [https://500\.co/portfolio](<https://500.co/portfolio>) | \{"company": "Talkdesk"} | fivehundred\_global | 1 | 79aa49d3bfd7 |
| ERA portfolio company | [https://www\.eranyc\.com/portfolio/](<https://www.eranyc.com/portfolio/>) | \{"company": "TripleLift", "portfolio\_milestone": "Unicorn"} | eranyc | 1 | 79aa49d3bfd7 |
| Australian dollar to US dollar exchange rate | [https://www\.rba\.gov\.au/statistics/frequency/exchange\-rates\.html](<https://www.rba.gov.au/statistics/frequency/exchange-rates.html>) | \{"rate\_date": "2026\-12\-15T00:00:00", "rate\_type": "RBA published rate", "record\_type": "Exchange rate", "base\_currency": "AUD", "exchange\_rate": 0\.6445, "quote\_currency": "USD"} | rba | 1 | c96261bee6c1 |
| Bitcoin to US dollar ticker snapshot | [https://api\.kraken\.com/0/public/Ticker?pair=XBTUSD](<https://api.kraken.com/0/public/Ticker?pair=XBTUSD>) | \{"currency": "USD", "ask\_price": 44933\.7, "bid\_price": 44933\.6, "base\_asset": "XBT", "last\_price": 44933\.7} | kraken | 1 | 79aa49d3bfd7 |
| ADX listing of the Grayscale Bitcoin Trust ETF | [https://adx\.ae/english/market\-data/market\-summary](<https://adx.ae/english/market-data/market-summary>) | \{"symbol": "GBTC", "organization": "Grayscale Bitcoin Trust ETF", "instrument\_type": "ETF"} | adx | 1 | 4ef26fa71164 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| source\_url | text |
| facts | jsonb |
| source\_slug | text |
| source\_dataset\_version | integer |
| source\_dataset\_id | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["snapshot#95;3"]
  n1["snapshot#95;2"]
  n2["snapshot#95;1"]
  n3["select#95;examples"]
  n4["Examples"]
  n3 --> n4
  n0 --> n3
  n1 --> n3
  n2 --> n3
```

- **snapshot\_3**: Saved public examples, group 3\.
- **snapshot\_2**: Saved public examples, group 2\.
- **snapshot\_1**: Saved public examples, group 1\.
- **select\_examples**: Select one approved example per publisher from the three saved snapshots and keep its useful public facts and provenance\.
- **Examples**: Public finance and company examples with source facts and snapshot provenance\.

## Version history

- 2026-12-15T17:07:25.977419Z: v1: Combine 36 approved public examples into one table, with source facts and snapshot provenance\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-finance-and-company-directories-6a1aa6cc6fed?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
