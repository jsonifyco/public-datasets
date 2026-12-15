# Vanguard, iShares, BMO and Global X Canadian ETF NAV vs\. market price dataset

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Canadian ETF NAV vs\. market price data, including official NAV per unit, TSX closing price and premium or discount\. Values are attributed to their source pages\.

[Get the full dataset for free](https://www.jsonify.com/datasets/canadian-etf-nav-vs-market-price-c6d99b842056?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 2
- Last published: 2026-12-14T23:31:07.423826Z

## The brief

> I need this data: Canadian ETF NAV vs\. market price data, including official NAV per unit, TSX closing price and premium or discount\. Values are attributed to their source pages\.

Summary from the public dataset description.

## Canadian ETF NAV and Market Price History / etf\_captures

200 total rows · 50 sampled · Output revision 10
Published: 2026-12-14T23:31:07.423826Z · Producing pipeline version: 2

[CSV sample](outputs/ca851e45aa94/etf-captures-ed8cabaaba29/sample.csv) · [JSON sample](outputs/ca851e45aa94/etf-captures-ed8cabaaba29/sample.json) · [Schema](outputs/ca851e45aa94/etf-captures-ed8cabaaba29/schema.json)

| capture\_date | currency | fund\_name | is\_stale | issuer | market\_price | market\_price\_date | nav |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2026\-12\-02 | CAD | Global X S&amp;P/TSX 60 Index Corporate Class ETF | None | Global X Canada | 94\.26 | 2026\-11\-30 | 94\.46 |
| 2026\-12\-10 | CAD | iShares Core MSCI All Country World ex Canada Index ETF | False | iShares Canada | 56\.7 | 2026\-12\-09 | 56\.78 |
| 2026\-12\-11 | CAD | Vanguard All\-Equity ETF Portfolio | False | Vanguard Canada | 59\.01 | 2026\-12\-11 | 59\.0635 |
| 2026\-12\-14 | CAD | BMO S&amp;P 500 Index ETF | False | BMO | 111\.34 | 2026\-12\-11 | 111\.41581 |
| 2026\-12\-02 | CAD | BMO S&amp;P 500 Index ETF | False | BMO | 115\.78 | 2026\-12\-01 | 115\.85553 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| capture\_date | text |
| currency | text |
| fund\_name | text |
| is\_stale | boolean |
| issuer | text |
| market\_price | double precision |
| market\_price\_date | text |
| nav | double precision |
| nav\_date | text |
| premium\_discount\_pct | double precision |
| source\_url\_nav | text |
| source\_url\_price | text |
| ticker | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["fund#95;panel"]
  n1["issuer#95;quote"]
  n2["etf#95;captures"]
  n0 --> n1
  n1 --> n2
```

- **fund\_panel**: Select the specified Canadian listings and record the capture day in Lisbon\.
- **issuer\_quote**: Read each issuer's dated Canadian\-dollar NAV and close, checking the listing before comparing them\.
- **etf\_captures**: One Canadian\-dollar ETF observation per capture, with separately dated NAV and close\.

## Version history

- 2026-12-02T10:22:57.060015Z: v1: Add daily historical Canadian ETF NAV and closing\-price comparisons with dated evidence\.
- 2026-12-02T11:16:39.299058Z: v2: Read the live BMO quote feed for ZGRO, ZCN and ZSP, and add a boolean stale\-NAV flag for every fund\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/canadian-etf-nav-vs-market-price-c6d99b842056?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
