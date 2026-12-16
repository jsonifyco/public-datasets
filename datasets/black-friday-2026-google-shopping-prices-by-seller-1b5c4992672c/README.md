# Google Shopping Prices by Seller

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Explore Google Shopping seller offers and product prices, with retail price comparisons for branded products\.

[Get the full dataset for free](https://www.jsonify.com/datasets/black-friday-2026-google-shopping-prices-by-seller-1b5c4992672c?action=get) — CSV or JSON · Email required

- Refresh: daily
- Active pipeline version: 4
- Last published: 2026-12-15T18:49:15.963774Z

## The brief

> I need this data: Explore Google Shopping seller offers and product prices, with retail price comparisons for branded products\.

Summary from the public dataset description.

## Black Friday 2026 prices / Offers

105,926 total rows · 50 sampled · Output revision 25
Published: 2026-12-15T18:49:15.963774Z · Producing pipeline version: 4

[CSV sample](outputs/4285477bd4a4/offers-e98bf0e26046/sample.csv) · [JSON sample](outputs/4285477bd4a4/offers-e98bf0e26046/sample.json) · [Schema](outputs/4285477bd4a4/offers-e98bf0e26046/schema.json)

| Product name | Price | Currency | Market | Availability | Category | Condition | Discount % |
| --- | --- | --- | --- | --- | --- | --- | --- |
| JBL Tune 770NC black | 131\.82 | GBP | United Kingdom | out of stock | Headphones | None | None |
| Sony WH\-CH720N black | 80 | USD | United States | in stock | Headphones | open box | None |
| Braun Skin i\-expert IPL PL7147 | 465\.22 | EUR | Germany | in stock | Beauty | None | None |
| LEGO Pretty Pink Flower Bouquet 10342 | 54\.99 | EUR | Germany | in stock | Toys | None | None |
| LEGO Wildflower Bouquet 10313 | 54\.99 | EUR | Germany | in stock | Toys | None | None |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| Product name | text |
| Price | double precision |
| Currency | text |
| Market | text |
| Availability | text |
| Category | text |
| Condition | text |
| Discount % | double precision |
| Discount badge | text |
| GTIN | text |
| MPN | text |
| Observed at | text |
| Offer URL | text |
| SKU | text |
| Seller | text |
| Seller product title | text |
| Shipping | double precision |
| Snapshot | text |
| Was price | double precision |
| seller\_type | text |

## Black Friday 2026 prices / Products

6,000 total rows · 50 sampled · Output revision 25
Published: 2026-12-15T18:49:15.963774Z · Producing pipeline version: 4

[CSV sample](outputs/4285477bd4a4/products-4edc8bfafc6b/sample.csv) · [JSON sample](outputs/4285477bd4a4/products-4edc8bfafc6b/sample.json) · [Schema](outputs/4285477bd4a4/products-4edc8bfafc6b/schema.json)

| Product name | Min price | Currency | Cheapest seller | Category | Coverage status | GTIN | Lowest price change |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Thrustmaster T300 RS GT Edition racing wheel | 308\.04 | GBP | GCC Gamers | Gaming | partial | None | 53\.15 |
| JBL Tune 770NC black | 38\.99 | GBP | A1 Tech Deals | Headphones | found | None | None |
| Ninja Foodi Dual Zone AF300 7\.6L black | 149\.99 | EUR | M\-Markt\.com | Air fryers | partial | None | 48\.5 |
| LEGO Harry Potter Hogwarts Castle Boathouse 76426 | 95 | GBP | Retired Sets | Toys | partial | None | \-62\.99 |
| Sennheiser Momentum 4 Wireless black | None | GBP | None | Headphones | partial | None | None |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| Product name | text |
| Min price | numeric |
| Currency | text |
| Cheapest seller | text |
| Category | text |
| Coverage status | text |
| GTIN | text |
| Lowest price change | numeric |
| Lowest price change % | numeric |
| MPN | text |
| Market | text |
| Max price | numeric |
| Median price | numeric |
| Observed at | text |
| Offer count | bigint |
| Previous coverage status | text |
| Previous min price | numeric |
| Price basis | text |
| Retail offer count | bigint |
| Retail seller count | bigint |
| SKU | text |
| Seller count | bigint |
| Snapshot | text |
| Unknown condition offer count | bigint |
| Used min price | numeric |
| Used offer count | bigint |

## Black Friday 2026 prices / Coverage

6,000 total rows · 50 sampled · Output revision 25
Published: 2026-12-15T18:49:15.963774Z · Producing pipeline version: 4

[CSV sample](outputs/4285477bd4a4/coverage-523487a5de21/sample.csv) · [JSON sample](outputs/4285477bd4a4/coverage-523487a5de21/sample.json) · [Schema](outputs/4285477bd4a4/coverage-523487a5de21/schema.json)

| Product name | Market | Offer count | Search URL | Currency | Category | Status | Complete |
| --- | --- | --- | --- | --- | --- | --- | --- |
| LEGO Plum Blossom 10369 | Germany | 4 | [https://www\.google\.com/search?q=LEGO\+Plum\+Blossom\+10369&amp;udm=28&amp;gl=de&amp;hl=en](<https://www.google.com/search?q=LEGO+Plum+Blossom+10369&amp;udm=28&amp;gl=de&amp;hl=en>) | EUR | Toys | partial | False |
| Ninja 3\-in\-1 Food Processor BN800 black silver | Germany | 9 | [https://www\.google\.com/search?q=Ninja\+3\-in\-1\+Food\+Processor\+BN800\+black\+silver&amp;udm=28&amp;gl=de&amp;hl=en](<https://www.google.com/search?q=Ninja+3-in-1+Food+Processor+BN800+black+silver&amp;udm=28&amp;gl=de&amp;hl=en>) | EUR | Blenders | found | True |
| Sony WH\-CH720N black | United Kingdom | 17 | [https://www\.google\.com/search?q=Sony\+WH\-CH720N\+black&amp;udm=28&amp;gl=gb&amp;hl=en](<https://www.google.com/search?q=Sony+WH-CH720N+black&amp;udm=28&amp;gl=gb&amp;hl=en>) | GBP | Headphones | partial | False |
| LEGO Star Wars Tantive IV 75376 | United States | 12 | [https://www\.google\.com/search?q=LEGO\+Star\+Wars\+Tantive\+IV\+75376&amp;udm=28&amp;gl=us&amp;hl=en](<https://www.google.com/search?q=LEGO+Star+Wars+Tantive+IV+75376&amp;udm=28&amp;gl=us&amp;hl=en>) | USD | Toys | partial | False |
| LEGO Technic Lamborghini Huracan Tecnica 42161 | Germany | 59 | [https://www\.google\.com/search?q=LEGO\+Technic\+Lamborghini\+Huracan\+Tecnica\+42161&amp;udm=28&amp;gl=de&amp;hl=en](<https://www.google.com/search?q=LEGO+Technic+Lamborghini+Huracan+Tecnica+42161&amp;udm=28&amp;gl=de&amp;hl=en>) | EUR | Toys | partial | False |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| Product name | text |
| Market | text |
| Offer count | bigint |
| Search URL | text |
| Currency | text |
| Category | text |
| Status | text |
| Complete | boolean |
| Seller count | bigint |
| Product groups | bigint |
| Rejected offers | bigint |
| Reason | text |
| Observed at | text |
| Snapshot | text |
| GTIN | text |
| MPN | text |
| Search query | text |
| SKU | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["previous#95;products"]
  n1["roster"]
  n2["prepare"]
  n3["collect"]
  n4["tables"]
  n5["Offers"]
  n6["Products"]
  n7["Coverage"]
  n2 --> n3
  n3 --> n4
  n0 --> n2
  n1 --> n2
  n4 --> n7
  n4 --> n5
  n4 --> n6
  n0 --> n2
  n1 --> n2
```

- **previous\_products**: Published product snapshots for price change comparisons\.
- **roster**: Independent branded Black Friday product panel with manufacturer identifiers\.
- **prepare**: Pair the independently selected branded products with each requested market and read the previous published snapshot\.
- **collect**: Search each exact product in its market, read all matching seller groups through the reused anonymous collection method, and record inaccessible products without stopping the snapshot\.
- **tables**: Separate seller offers, one product summary per market, and transparent coverage checks\.
- **Offers**: Every verified seller offer from the accessible matching Google Shopping groups\.
- **Products**: One SKU per market and snapshot with seller price statistics and changes from the preceding published snapshot\.
- **Coverage**: One search outcome per SKU and market, including missing, blocked and partial results\.

## Version history

- 2026-11-25T18:52:55.708848Z: v1: Create the independent Black Friday price panel and retain source\-stated seller condition grades\.
- 2026-11-26T04:36:32.955621Z: v2: The pipeline now reads saved minimum prices as numbers before calculating changes\. The comparison was checked against the first published snapshot\.
- 2026-11-26T06:40:15.791011Z: v3: Products prices now use explicitly new offers, with separate used prices and unknown\-condition counts\.
- 2026-11-26T08:58:10.722842Z: v4: Retail comparisons now include unstated\-condition offers and exclude resale sellers and explicit non\-new offers\. All offers remain with seller classifications and separate used/resale summaries\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/black-friday-2026-google-shopping-prices-by-seller-1b5c4992672c?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
