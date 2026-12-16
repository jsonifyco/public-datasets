# Public Retail Product Snapshots

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Public product records from retailers, including product details, prices, currencies, and availability\.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-retail-product-snapshots-55c9a978c9d2?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-12-15T14:43:51.431747Z

## The brief

> I need this data: Public product records from retailers, including product details, prices, currencies, and availability\.

Summary from the public dataset description.

## Public retail product snapshots / Products

26 total rows · 10 sampled · Output revision 1
Published: 2026-12-15T14:43:51.431747Z · Producing pipeline version: 1

[CSV sample](outputs/df14151d753e/products-4edc8bfafc6b/sample.csv) · [JSON sample](outputs/df14151d753e/products-4edc8bfafc6b/sample.json) · [Schema](outputs/df14151d753e/products-4edc8bfafc6b/schema.json)

| title | price | currency | source\_url | brand | color | availability | price\_basis |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Funnel Neck Button Detail Blouse | 38 | GBP | [https://www\.marksandspencer\.com/blouson\-back\-blouse/p/clp61266497?color=CHOCOLATE](<https://www.marksandspencer.com/blouson-back-blouse/p/clp61266497?color=CHOCOLATE>) | M&amp;S | Chocolate | None | None |
| Video door phone 1198 V2 | None | None | [https://www\.electropeyk\.com/fa/product/گوشی\-تصویری\-مدل\-1198\-v2](<https://www.electropeyk.com/fa/product/%DA%AF%D9%88%D8%B4%DB%8C-%D8%AA%D8%B5%D9%88%DB%8C%D8%B1%DB%8C-%D9%85%D8%AF%D9%84-1198-v2>) | ElectroPeyk | None | None | None |
| Nike Air Force 1 '07 shoes | 115 | USD | [https://www\.nike\.com/t/air\-force\-1\-07\-mens\-shoes\-jBrhbr/CW2288\-111](<https://www.nike.com/t/air-force-1-07-mens-shoes-jBrhbr/CW2288-111>) | Nike | White | None | Structured catalog price |
| IQ Gateway Commercial | 929\.5 | USD | [https://enphase\.com/store/communication/iq\-gateway\-and\-combiner/commercial\-iq\-gateway](<https://enphase.com/store/communication/iq-gateway-and-combiner/commercial-iq-gateway>) | None | None | None | None |
| Cosmetic Blending Sponge | 7\.99 | AUD | [https://www\.chemistwarehouse\.com\.au/buy/124298/my\-beauty\-cosmetic\-blending\-sponge](<https://www.chemistwarehouse.com.au/buy/124298/my-beauty-cosmetic-blending-sponge>) | None | None | None | Primary online variant |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| price | double precision |
| currency | text |
| source\_url | text |
| brand | text |
| color | text |
| availability | text |
| price\_basis | text |
| volume\_ml | integer |
| screen\_inches | integer |
| battery\_voltage | integer |
| source\_slug | text |
| product\_id | text |
| original\_dataset\_id | text |
| original\_dataset\_version | integer |

## How the pipeline works

```mermaid
flowchart LR
  n0["retail#95;2"]
  n1["retail#95;1"]
  n2["retail#95;0"]
  n3["curate"]
  n4["Products"]
  n3 --> n4
  n0 --> n3
  n1 --> n3
  n2 --> n3
```

- **retail\_2**: Retail snapshot 3
- **retail\_1**: Retail snapshot 2
- **retail\_0**: Retail snapshot 1
- **curate**: Match the approved product links in each saved retail snapshot and keep only public product details\.
- **Products**: sink

## Version history

- 2026-12-15T14:43:21.698406Z: v1: Select one public product per approved retailer from three saved snapshots\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-retail-product-snapshots-55c9a978c9d2?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
