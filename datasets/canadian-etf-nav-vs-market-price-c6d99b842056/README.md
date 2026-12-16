# Vanguard, iShares, BMO and Global X Canadian ETF NAV vs\. market price dataset

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Canadian ETF NAV vs\. market price data, including official NAV per unit, TSX closing price and premium or discount\. Values are attributed to their source pages\.

[Get the full dataset for free](https://www.jsonify.com/datasets/canadian-etf-nav-vs-market-price-c6d99b842056?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 2
- Last published: 2026-12-15T23:30:39.796294Z

## The brief

> I need this data: Canadian ETF NAV vs\. market price data, including official NAV per unit, TSX closing price and premium or discount\. Values are attributed to their source pages\.

Summary from the public dataset description.

## Canadian ETF NAV and Market Price History / etf\_captures

220 total rows · 50 sampled · Output revision 11
Published: 2026-12-15T23:30:39.796294Z · Producing pipeline version: 2

[CSV sample](outputs/ca851e45aa94/etf-captures-ed8cabaaba29/sample.csv) · [JSON sample](outputs/ca851e45aa94/etf-captures-ed8cabaaba29/sample.json) · [Schema](outputs/ca851e45aa94/etf-captures-ed8cabaaba29/schema.json)

| fund\_name | ticker | market\_price | currency | nav | premium\_discount\_pct | issuer | source\_url\_price |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Global X S&amp;P/TSX 60 Index Corporate Class ETF | HXT | 94\.26 | CAD | 94\.46 | \-0\.21172983 | Global X Canada | [https://www\.globalx\.ca/product/hxt](<https://www.globalx.ca/product/hxt>) |
| iShares Core MSCI All Country World ex Canada Index ETF | XAW | 56\.7 | CAD | 56\.78 | \-0\.14089468 | iShares Canada | [https://www\.blackrock\.com/ca/investors/en/products/272108/ishares\-core\-msci\-all\-country\-world\-ex\-canada\-index\-etf](<https://www.blackrock.com/ca/investors/en/products/272108/ishares-core-msci-all-country-world-ex-canada-index-etf>) |
| Vanguard All\-Equity ETF Portfolio | VEQT | 59\.01 | CAD | 59\.0635 | \-0\.09058048 | Vanguard Canada | [https://www\.vanguard\.ca/en/product/etf/asset\-allocation/9692/vanguard\-all\-equity\-etf\-portfolio](<https://www.vanguard.ca/en/product/etf/asset-allocation/9692/vanguard-all-equity-etf-portfolio>) |
| BMO S&amp;P 500 Index ETF | ZSP | 111\.34 | CAD | 111\.41581 | \-0\.06804241 | BMO | [https://bmogam\.com/ca\-en/products/exchange\-traded\-fund/bmo\-sp\-500\-index\-etf\-zsp](<https://bmogam.com/ca-en/products/exchange-traded-fund/bmo-sp-500-index-etf-zsp>) |
| BMO S&amp;P 500 Index ETF | ZSP | 115\.78 | CAD | 115\.85553 | \-0\.06519326 | BMO | [https://bmogam\.com/ca\-en/products/exchange\-traded\-fund/bmo\-sp\-500\-index\-etf\-zsp](<https://bmogam.com/ca-en/products/exchange-traded-fund/bmo-sp-500-index-etf-zsp>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| fund\_name | text |
| ticker | text |
| market\_price | double precision |
| currency | text |
| nav | double precision |
| premium\_discount\_pct | double precision |
| issuer | text |
| source\_url\_price | text |
| source\_url\_nav | text |
| market\_price\_date | text |
| nav\_date | text |
| capture\_date | text |
| is\_stale | boolean |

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
