# LEGO vs Compatible Bricks: Marketplace Price and Promotion Data

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Marketplace offer data for LEGO and compatible bricks from Allegro, eMAG and Trendyol, including prices, promotions and snapshot dates\.

[Get the full dataset for free](https://www.jsonify.com/datasets/lego-vs-compatible-bricks-11-11-promo-snapshot-499dcb3b47ae?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-11-30T12:32:08.933300Z

## The brief

> I need this data: Marketplace offer data for LEGO and compatible bricks from Allegro, eMAG and Trendyol, including prices, promotions and snapshot dates\.

Summary from the public dataset description.

## LEGO vs compatible bricks promo snapshots / offers

11,753 total rows · 50 sampled · Output revision 4
Published: 2026-11-30T12:32:08.933300Z · Producing pipeline version: 1

[CSV sample](outputs/5dbd2058d257/offers-92ab364e8f43/sample.csv) · [JSON sample](outputs/5dbd2058d257/offers-92ab364e8f43/sample.json) · [Schema](outputs/5dbd2058d257/offers-92ab364e8f43/schema.json)

| product\_title | brand | current\_price | currency | marketplace | previous\_price | discount\_pct | product\_url |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Игра Playmobil City Action \- Скейт парк | Playmobil | 62\.89 | EUR | eMAG | None | None | [https://www\.emag\.bg/igra\-playmobil\-city\-action\-skejt\-park\-4008789701688/pd/DPL308BBM/](<https://www.emag.bg/igra-playmobil-city-action-skejt-park-4008789701688/pd/DPL308BBM/>) |
| Комплект за конструиране LEGO® Technic Персонализиран Ford Mustang GT 42236, Играчки за деца, Играчки за момчета и момичета, Коли играчки, Идея за подарък за деца, 973 части | LEGO | 72\.67 | EUR | eMAG | None | None | [https://www\.emag\.bg/komplekt\-za\-konstruirane\-legor\-technic\-personaliziran\-ford\-mustang\-gt\-42236\-igrachki\-za\-deca\-igrachki\-za\-momcheta\-i\-momicheta\-koli\-igrachki\-ideja\-za\-podaryk\-za\-deca\-973\-chasti\-5702018067567/pd/DLGDF02BM/](<https://www.emag.bg/komplekt-za-konstruirane-legor-technic-personaliziran-ford-mustang-gt-42236-igrachki-za-deca-igrachki-za-momcheta-i-momicheta-koli-igrachki-ideja-za-podaryk-za-deca-973-chasti-5702018067567/pd/DLGDF02BM/>) |
| LEGO® Star Wars™ \- Nava stelara U\-Wing a rebelilor 75399, 594 piese | LEGO | 289\.99 | RON | eMAG | None | None | [https://www\.emag\.ro/legor\-star\-warstm\-nava\-stelara\-u\-wing\-a\-rebelilor\-75399\-594\-piese\-5702017817439/pd/DJPTPWYBM/](<https://www.emag.ro/legor-star-warstm-nava-stelara-u-wing-a-rebelilor-75399-594-piese-5702017817439/pd/DJPTPWYBM/>) |
| COBI 2280 Katiusza BM\-13 Katyusha Wyrzutnia Rakiet | Cobi | 198\.88 | PLN | Allegro | None | None | [https://allegro\.pl/produkt/klocki\-cobi\-historical\-collection\-wwii\-2280\-bm\-13\-katyusha\-zis\-6\-440\-el\-b68c0fd5\-8abe\-431c\-abf5\-5bd5b064d22a?offerId=15344825855](<https://allegro.pl/produkt/klocki-cobi-historical-collection-wwii-2280-bm-13-katyusha-zis-6-440-el-b68c0fd5-8abe-431c-abf5-5bd5b064d22a?offerId=15344825855>) |
| Lumibricks Redbrick Row House | Lumibricks | 881\.7 | RON | eMAG | None | None | [https://www\.emag\.ro/lumibricks\-redbrick\-row\-house\-15009/pd/DPWQJ37BM/](<https://www.emag.ro/lumibricks-redbrick-row-house-15009/pd/DPWQJ37BM/>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| product\_title | text |
| brand | text |
| current\_price | double precision |
| currency | text |
| marketplace | text |
| previous\_price | double precision |
| discount\_pct | double precision |
| product\_url | text |
| listing\_url | text |
| set\_number | text |
| seller\_name | text |
| country | text |
| availability\_delivery | text |
| promo\_labels | jsonb |
| rating | double precision |
| review\_count | integer |
| popularity\_text | text |
| official\_brand\_store | boolean |
| sponsored | boolean |
| reference\_price\_type | text |
| snapshot\_date | text |
| captured\_at | text |
| page\_number | integer |
| position\_on\_page | integer |
| unverified\_fields | jsonb |
| listing\_key | text |
| observation\_key | text |

## LEGO vs compatible bricks promo snapshots / coverage

456 total rows · 50 sampled · Output revision 4
Published: 2026-11-30T12:32:08.933300Z · Producing pipeline version: 1

[CSV sample](outputs/5dbd2058d257/coverage-c3a3091b9d32/sample.csv) · [JSON sample](outputs/5dbd2058d257/coverage-c3a3091b9d32/sample.json) · [Schema](outputs/5dbd2058d257/coverage-c3a3091b9d32/schema.json)

| brand | marketplace | country | listing\_url | snapshot\_date | captured\_at | page\_number | status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| LEGO | eMAG | RO | [https://www\.emag\.ro/search/lego/p2](<https://www.emag.ro/search/lego/p2>) | 2026\-11\-30 | 2026\-11\-30T12:17:20\.774831\+00:00 | 2 | observed |
| Playmobil | eMAG | RO | [https://www\.emag\.ro/search/playmobil/p6](<https://www.emag.ro/search/playmobil/p6>) | 2026\-11\-30 | 2026\-11\-30T12:17:20\.777534\+00:00 | 6 | observed |
| Mould King | eMAG | BG | [https://www\.emag\.bg/search/mould%20king/p6](<https://www.emag.bg/search/mould%20king/p6>) | 2026\-11\-09 | 2026\-11\-09T15:48:30\.377461\+00:00 | 6 | unverified\_access |
| Pantasy | eMAG | RO | [https://www\.emag\.ro/search/pantasy/p4](<https://www.emag.ro/search/pantasy/p4>) | 2026\-11\-09 | 2026\-11\-09T15:48:30\.376807\+00:00 | 4 | no\_qualified\_rows |
| LEGO | Allegro | PL | [https://allegro\.pl/listing?string=klocki%20LEGO&amp;p=1](<https://allegro.pl/listing?string=klocki%20LEGO&amp;p=1>) | 2026\-11\-09 | 2026\-11\-09T15:48:30\.374659\+00:00 | 1 | observed |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| brand | text |
| marketplace | text |
| country | text |
| listing\_url | text |
| snapshot\_date | text |
| captured\_at | text |
| page\_number | integer |
| status | text |
| observed\_cards | integer |
| qualified\_offers | integer |
| note | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["plan"]
  n1["discover"]
  n2["expand"]
  n3["collect"]
  n4["assemble"]
  n5["seller#95;batches"]
  n6["seller#95;details"]
  n7["tables"]
  n8["offers"]
  n9["coverage"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n6 --> n7
  n7 --> n9
  n7 --> n8
```

- **plan**: Prepare manual brand searches across Poland, Romania, Bulgaria and Turkey, with bounded pagination\.
- **discover**: Read the first brand search page and its source\-reported pagination, keeping inaccessible searches visible\.
- **expand**: Reuse the first\-page observations and prepare only bounded source\-supported follow\-up pages\.
- **collect**: Reuse observed first pages or read the next listing page, retaining exact seller offer and promotion context\.
- **assemble**: Deduplicate exact marketplace offers, balance the bounded snapshot across brand and country groups, and retain source coverage notes\.
- **seller\_batches**: Group the retained Turkish offers by exact merchant so one representative detail page can resolve each seller name\.
- **seller\_details**: Resolve each exact Turkish merchant name from its selected product detail page; leave unresolved sellers explicitly flagged\.
- **tables**: Separate real offer observations from page\-level coverage and access notes\.
- **offers**: Dated real marketplace offers, retained across manual runs for baseline comparisons\.
- **coverage**: Which brand pages were observed, empty after qualification, or could not be verified\.

## Version history

- 2026-11-09T13:59:59.694746Z: v1: Added manual LEGO and competitor marketplace snapshots with dated history, source\-labelled discount references, seller information and coverage notes\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/lego-vs-compatible-bricks-11-11-promo-snapshot-499dcb3b47ae?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
