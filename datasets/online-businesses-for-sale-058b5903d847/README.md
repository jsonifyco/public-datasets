# Online Businesses for Sale

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Online businesses for sale, with listing details such as asking prices, revenue, profit, traffic, business type, and marketplace\.

[Get the full dataset for free](https://www.jsonify.com/datasets/online-businesses-for-sale-058b5903d847?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 1
- Last published: 2026-12-14T08:15:08.729818Z

## The brief

> I need this data: Online businesses for sale, with listing details such as asking prices, revenue, profit, traffic, business type, and marketplace\.

Summary from the public dataset description.

## Online businesses for sale / listings

211 total rows · 50 sampled · Output revision 6
Published: 2026-12-14T08:15:08.729818Z · Producing pipeline version: 1

[CSV sample](outputs/519131a8bf0c/listings-8a836f245cd6/sample.csv) · [JSON sample](outputs/519131a8bf0c/listings-8a836f245cd6/sample.json) · [Schema](outputs/519131a8bf0c/listings-8a836f245cd6/schema.json)

| title | asking\_price\_usd | annual\_revenue\_usd | annual\_net\_profit\_usd | listing\_url | marketplace | business\_type | monetization |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $56\.0K Per Month Amazon FBA Business in the Hobbies Niche | 498052 | 672500 | 207522 | [https://empireflippers\.com/listing/97751/](<https://empireflippers.com/listing/97751/>) | Empire Flippers | Amazon FBA | \["Amazon FBA"\] |
| $32\.2K Per Month Amazon FBA Business in the Automotive Niche | 66630 | 386669 | 33315 | [https://empireflippers\.com/listing/88948/](<https://empireflippers.com/listing/88948/>) | Empire Flippers | Amazon FBA | \["Amazon FBA"\] |
| Colivance | None | 2004 | None | [https://flippa\.com/15243986\-boutique\-shopify\-colivance\-boites\-a\-colis\-et\-boites\-aux\-lettres\-fournisseur\-inclus\-domaine\-com\-google\-shopping\-actif\-seo\-en\-place\-prete\-a\-reprendre](<https://flippa.com/15243986-boutique-shopify-colivance-boites-a-colis-et-boites-aux-lettres-fournisseur-inclus-domaine-com-google-shopping-actif-seo-en-place-prete-a-reprendre>) | Flippa | Ecommerce | None |
| $5\.8K Per Month eCommerce Business in the Gaming Niche | 168465 | 69707 | 56154 | [https://empireflippers\.com/listing/96846/](<https://empireflippers.com/listing/96846/>) | Empire Flippers | eCommerce, Digital Product | \["eCommerce", "Digital Product"\] |
| $160\.1K Per Month Amazon FBA Business in the Supplements Niche | 1006145 | 1921487 | 346946 | [https://empireflippers\.com/listing/87554/](<https://empireflippers.com/listing/87554/>) | Empire Flippers | Amazon FBA, eCommerce, Amazon FBM | \["Amazon FBA", "eCommerce", "Amazon FBM"\] |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| asking\_price\_usd | double precision |
| annual\_revenue\_usd | double precision |
| annual\_net\_profit\_usd | double precision |
| listing\_url | text |
| marketplace | text |
| business\_type | text |
| monetization | jsonb |
| status | text |
| displayed\_multiple | text |
| multiple\_period | text |
| site\_age | text |
| listed\_date | text |
| revenue\_period | text |
| net\_profit\_period | text |
| monthly\_traffic | double precision |
| monthly\_traffic\_metric | text |
| monthly\_traffic\_period | text |
| captured\_at | text |
| listing\_id | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["sources"]
  n1["collect"]
  n2["validate"]
  n3["listings"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

- **sources**: Select the two public marketplaces for the current business\-for\-sale snapshot\.
- **collect**: Read all For Sale Empire Flippers listings and up to fifty newest operating Flippa businesses from public cards, skipping Flippa if access is blocked\.
- **validate**: Verify one row per marketplace listing and reject zero asking prices before saving the current snapshot\.
- **listings**: Current public business\-for\-sale listings with source periods and honest missing values\.

## Version history

- 2026-11-15T08:19:21.448953Z: v1: Add a weekly public snapshot of businesses for sale on Empire Flippers and Flippa, preserving source periods and meaningful missing values\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/online-businesses-for-sale-058b5903d847?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
