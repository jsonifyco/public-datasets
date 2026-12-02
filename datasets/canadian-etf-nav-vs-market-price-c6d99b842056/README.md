# Canadian ETF NAV and Market Price

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Canadian ETF NAV and market price history with official NAV per unit, TSX closing prices in CAD, and premiums or discounts when source dates match\.

[Get the full dataset for free](https://www.jsonify.com/datasets/canadian-etf-nav-vs-market-price-c6d99b842056?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 1
- Last published: 2026-12-02T10:24:28.167387Z

## The brief

> I need this data: Canadian ETF NAV and market price history with official NAV per unit, TSX closing prices in CAD, and premiums or discounts when source dates match\.

Summary from the public dataset description.

## Canadian ETF NAV and Market Price History / etf\_captures

20 total rows · 10 sampled · Output revision 1
Published: 2026-12-02T10:24:28.167387Z · Producing pipeline version: 1

[CSV sample](outputs/ca851e45aa94/etf-captures-ed8cabaaba29/sample.csv) · [JSON sample](outputs/ca851e45aa94/etf-captures-ed8cabaaba29/sample.json) · [Schema](outputs/ca851e45aa94/etf-captures-ed8cabaaba29/schema.json)

| capture\_date | currency | fund\_name | issuer | market\_price | market\_price\_date | nav | nav\_date |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2026\-12\-02 | CAD | Vanguard FTSE Canadian High Dividend Yield Index ETF | Vanguard Canada | 74\.8 | 2026\-12\-01 | 74\.7773 | 2026\-12\-01 |
| 2026\-12\-02 | CAD | iShares Core Growth ETF Portfolio | iShares Canada | 37\.89 | 2026\-12\-01 | 37\.88 | 2026\-12\-01 |
| 2026\-12\-02 | CAD | BMO Growth ETF | BMO | 19\.28 | 2026\-10\-22 | 19\.2551 | 2026\-10\-22 |
| 2026\-12\-02 | CAD | Vanguard All\-Equity ETF Portfolio | Vanguard Canada | 60\.55 | 2026\-12\-01 | 60\.5289 | 2026\-12\-01 |
| 2026\-12\-02 | CAD | Vanguard S&amp;P 500 Index ETF | Vanguard Canada | 187\.62 | 2026\-12\-01 | 187\.7222 | 2026\-12\-01 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| capture\_date | text |
| currency | text |
| fund\_name | text |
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

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/canadian-etf-nav-vs-market-price-c6d99b842056?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
