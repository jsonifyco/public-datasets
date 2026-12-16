# Public Retail Products and Offers

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Public retail product and offer examples, with prices shown as snapshots rather than checkout totals\.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-retail-products-and-offers-1d9d86d8dd53?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-12-15T13:33:48.157133Z

## The brief

> I need this data: Public retail product and offer examples, with prices shown as snapshots rather than checkout totals\.

Summary from the public dataset description.

## Public retail products and offers / Products and offers

16 total rows · 10 sampled · Output revision 1
Published: 2026-12-15T13:33:48.157133Z · Producing pipeline version: 1

[CSV sample](outputs/27bb799e2171/products-and-offers-4923f1f374e5/sample.csv) · [JSON sample](outputs/27bb799e2171/products-and-offers-4923f1f374e5/sample.json) · [Schema](outputs/27bb799e2171/products-and-offers-4923f1f374e5/schema.json)

| title | price | currency | source\_url | market | price\_basis | available | color |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Creamy facial cleanser | 32 | USD | [https://www\.sephora\.com/product/green\-clean\-gentle\-creamy\-cleanser\-P514787?skuId=2831659](<https://www.sephora.com/product/green-clean-gentle-creamy-cleanser-P514787?skuId=2831659>) | US | Public displayed offer | True | None |
| Soft\-handled can opener | 16\.99 | USD | [https://www\.wayfair\.com/kitchen\-tabletop/pdp/oxo\-good\-grips\-soft\-handled\-can\-opener\-w114180460\.html](<https://www.wayfair.com/kitchen-tabletop/pdp/oxo-good-grips-soft-handled-can-opener-w114180460.html>) | US | Public displayed offer | None | None |
| Flexible silicone turner | 11\.99 | USD | [https://www\.wayfair\.com/kitchen\-tabletop/pdp/oxo\-good\-grips\-silicone\-flexible\-turner\-oxo1103\.html](<https://www.wayfair.com/kitchen-tabletop/pdp/oxo-good-grips-silicone-flexible-turner-oxo1103.html>) | US | Public displayed offer | None | None |
| Glossy body highlighter | 14 | USD | [https://www\.ulta\.com/p/halo\-glow\-goddess\-balm\-glossy\-body\-highlighter\-pimprod2061644?sku=2661744](<https://www.ulta.com/p/halo-glow-goddess-balm-glossy-body-highlighter-pimprod2061644?sku=2661744>) | US | Public displayed offer | True | None |
| Jeans | 5 | USD | [https://www\.depop\.com/search/?q=jeans](<https://www.depop.com/search/?q=jeans>) | US | Search listing item price | None | None |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| price | double precision |
| currency | text |
| source\_url | text |
| market | text |
| price\_basis | text |
| available | boolean |
| color | text |
| size\_count | text |
| source\_slug | text |
| product\_id | text |
| variant\_id | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["select#95;products"]
  n1["read#95;products"]
  n2["final#95;examples"]
  n3["Products and offers"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

- **select\_products**: Choose a bounded set of public product lookups\.
- **read\_products**: Verify products using the selected public sources\.
- **final\_examples**: Keep up to two distinct verified products for each source\.
- **Products and offers**: sink

## Version history

- 2026-12-15T13:26:13.906132Z: v1: Collect up to two verified public products per requested library in a single table, without seller or customer details\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-retail-products-and-offers-1d9d86d8dd53?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
