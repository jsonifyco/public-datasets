# eBay sold listings data: Pokémon card prices dataset

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

eBay US sold listings for Pokémon cards, with displayed sold price, shipping, sold date, listing format and Best Offer status\. Includes listing data and per\-card summaries\.

[Get the full dataset for free](https://www.jsonify.com/datasets/ebay-us-pok-mon-sold-listings-9c1de2dcf5cc?action=get) — CSV or JSON · Email required

- Refresh: daily
- Active pipeline version: 3
- Last published: 2026-12-15T09:11:53.701741Z

## The brief

> I need this data: eBay US sold listings for Pokémon cards, with displayed sold price, shipping, sold date, listing format and Best Offer status\. Includes listing data and per\-card summaries\.

Summary from the public dataset description.

## eBay Pokémon sold sales and summaries / listings

27,123 total rows · 50 sampled · Output revision 33
Published: 2026-12-15T09:11:53.701741Z · Producing pipeline version: 3

[CSV sample](outputs/77b8757ad9a2/listings-8a836f245cd6/sample.csv) · [JSON sample](outputs/77b8757ad9a2/listings-8a836f245cd6/sample.json) · [Schema](outputs/77b8757ad9a2/listings-8a836f245cd6/schema.json)

| card | listing\_title | sold\_price | currency | sold\_date | grade | condition | item\_url |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Glaceon VMAX Evolving Skies Alt Art 209/203 \| PSA 10 | 2021 Pokemon SWSH Evolving Skies Glaceon VMAX \#209/203 PSA 10 GEM MINT | 425 | USD | 2026\-11\-07 | PSA 10 | New \(Other\) | [https://www\.ebay\.com/itm/377615688482](<https://www.ebay.com/itm/377615688482>) |
| Lugia V Silver Tempest Alt Art 186/195 \| raw | Lugia V \(Alternate Full Art\) 186/195 Swsh12: Sword &amp; Shield \- Silver Tempest\.\.\. | 330 | USD | 2026\-12\-08 | raw \(no grading stated\) | Pre\-Owned | [https://www\.ebay\.com/itm/920204090640](<https://www.ebay.com/itm/920204090640>) |
| Espeon VMAX Fusion Strike Alt Art 270/264 \| PSA 10 | Pokemon Company 2021 Fusion Strike Espeon VMAX 270/264 Secret Rare PSA 10 | 585 | USD | 2026\-12\-03 | PSA 10 | New \(Other\) | [https://www\.ebay\.com/itm/206733309305](<https://www.ebay.com/itm/206733309305>) |
| Venusaur ex 151 SIR 198/165 \| raw | Venusaur ex \- 198/165 151 Holo Special Illustration Pokemon \- NM/LP | 85 | USD | 2026\-11\-18 | raw \(no grading stated\) | Pre\-Owned | [https://www\.ebay\.com/itm/366820432843](<https://www.ebay.com/itm/366820432843>) |
| Charizard Base Set Unlimited 4/102 \| raw | Wizards of the Coast Charizard Base Set 4/102 Unlimited Rare 120 HP | 365 | USD | 2026\-12\-02 | raw \(no grading stated\) | Pre\-Owned | [https://www\.ebay\.com/itm/147697990727](<https://www.ebay.com/itm/147697990727>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| card | text |
| listing\_title | text |
| sold\_price | double precision |
| currency | text |
| sold\_date | text |
| grade | text |
| condition | text |
| item\_url | text |
| shipping\_cost | double precision |
| shipping\_text | text |
| listing\_format | text |
| best\_offer\_accepted | boolean |
| price\_basis | text |
| search\_query | text |
| captured\_at | text |
| image\_url | text |
| image\_urls | jsonb |
| row\_key | text |

## eBay Pokémon sold sales and summaries / summaries

620 total rows · 50 sampled · Output revision 33
Published: 2026-12-15T09:11:53.701741Z · Producing pipeline version: 3

[CSV sample](outputs/77b8757ad9a2/summaries-c626a992e31b/sample.csv) · [JSON sample](outputs/77b8757ad9a2/summaries-c626a992e31b/sample.json) · [Schema](outputs/77b8757ad9a2/summaries-c626a992e31b/schema.json)

| card | median\_sold\_price | currency | sales\_count | min\_sold\_price | max\_sold\_price | window\_start | window\_end |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Charizard Base Set Unlimited 4/102 \| raw | 334\.995 | USD | 50 | 121\.99 | 1300 | 2026\-11\-12 | 2026\-12\-12 |
| Pikachu ex Surging Sparks SIR 238/191 \| PSA 10 | 699\.99 | USD | 50 | 520 | 900 | 2026\-10\-24 | 2026\-11\-23 |
| Gengar VMAX Fusion Strike Alt Art 271/264 \| raw | 750 | USD | 50 | 24 | 1500 | 2026\-11\-03 | 2026\-12\-03 |
| Pikachu VMAX Vivid Voltage Rainbow 188/185 \| raw | 139\.35 | USD | 45 | 20 | 265 | 2026\-10\-19 | 2026\-11\-18 |
| Magikarp Paldea Evolved Illustration Rare 203/193 \| raw | 187\.5 | USD | 50 | 38\.32 | 575 | 2026\-11\-03 | 2026\-12\-03 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| card | text |
| median\_sold\_price | double precision |
| currency | text |
| sales\_count | integer |
| min\_sold\_price | double precision |
| max\_sold\_price | double precision |
| window\_start | text |
| window\_end | text |
| best\_offer\_count | integer |
| unknown\_offer\_status\_count | integer |
| captured\_at | text |
| search\_query | text |
| coverage | text |
| price\_basis | text |
| pages\_read | integer |
| rejected\_results | integer |
| row\_key | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["cards"]
  n1["prepare"]
  n2["collect"]
  n3["assemble"]
  n4["tables"]
  n5["listings"]
  n6["summaries"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n0 --> n1
  n4 --> n5
  n4 --> n6
  n0 --> n1
```

- **cards**: Twenty English Pokémon card and grade searches\.
- **prepare**: Prepare the selected card searches and one shared capture time and rolling date window\.
- **collect**: Read recent eBay US sold results, reject other cards and grades, and keep only sale details without account identities\.
- **assemble**: Check sale counts and assemble the listing and per\-card summary tables for the same capture\.
- **tables**: Send each sale to listings and each card capture to summaries\.
- **listings**: sink
- **summaries**: sink

## Version history

- 2026-11-18T08:24:39.343048Z: v1: Added recent eBay US sold Pokémon capture history and per\-card price summaries for 20 searches, with filters for card identity and stated grades and clear Best Offer price labels\.
- 2026-11-18T08:33:33.295959Z: v2: Exclude non\-card merchandise and explicitly labelled foreign\-language variants from the card\-price comparisons\.
- 2026-11-18T14:34:51.037093Z: v3: Added source listing images to sale rows and daily captures\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/ebay-us-pok-mon-sold-listings-9c1de2dcf5cc?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
