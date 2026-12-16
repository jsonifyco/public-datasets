# Lisbon &amp; Cascais €1M\+ Property Listings

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Residential sale listings in Lisboa and Cascais with asking prices of at least €1 million\.

[Get the full dataset for free](https://www.jsonify.com/datasets/bonte-filipidis-lisbon-cascais-1m-snapshot-c5f15a05fc46?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-11-30T11:54:15.188638Z

## The brief

> I need this data: Residential sale listings in Lisboa and Cascais with asking prices of at least €1 million\.

Summary from the public dataset description.

## Bonte Filipidis demo \| Lisbon &amp; Cascais €1M\+ \| 7 Nov 2026 / Listings

293 total rows · 50 sampled · Output revision 3
Published: 2026-11-30T11:54:15.188638Z · Producing pipeline version: 1

[CSV sample](outputs/fb075e9d15a0/listings-5009238dba6b/sample.csv) · [JSON sample](outputs/fb075e9d15a0/listings-5009238dba6b/sample.json) · [Schema](outputs/fb075e9d15a0/listings-5009238dba6b/schema.json)

| source\_title | asking\_price\_eur | municipality | bedrooms | previous\_price\_eur | price\_cut\_amount\_eur | price\_per\_m2\_eur | url |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Monte Estoril | 3495000 | Cascais | 4 | None | None | 10590\.91 | [https://properties\.jll\.pt/resale\-villa/cascais\-2765\-452\-oth157716](<https://properties.jll.pt/resale-villa/cascais-2765-452-oth157716>) |
| Apartamento T2 na Rua Rodrigues Sampaio, Av\. da Liberdade \- Marquês de Pombal, Santo António | 1690000 | Lisboa | 2 | None | None | 14083 | [https://www\.idealista\.pt/imovel/34928596/](<https://www.idealista.pt/imovel/34928596/>) |
| Moradia independente na Rua de Pádua, Amoreira, Alcabideche | 2850000 | Cascais | 5 | None | None | 4612 | [https://www\.idealista\.pt/imovel/34834784/](<https://www.idealista.pt/imovel/34834784/>) |
| Penthouse na Rua da Junqueira, Centro de Belém, Belém | 1480000 | Lisboa | 3 | None | None | 5267 | [https://www\.idealista\.pt/imovel/34215752/](<https://www.idealista.pt/imovel/34215752/>) |
| Moradia independente na Rua Areia, 355, Birre, Cascais e Estoril | 2750000 | Cascais | 3 | None | None | 8384 | [https://www\.idealista\.pt/imovel/34105944/](<https://www.idealista.pt/imovel/34105944/>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| source\_title | text |
| asking\_price\_eur | integer |
| municipality | text |
| bedrooms | integer |
| previous\_price\_eur | integer |
| price\_cut\_amount\_eur | integer |
| price\_per\_m2\_eur | double precision |
| url | text |
| source | text |
| agency | text |
| parish | text |
| parish\_original | text |
| property\_type | text |
| area\_m2 | double precision |
| area\_basis | text |
| price\_per\_m2\_basis | text |
| first\_listed\_date | text |
| days\_on\_market | text |
| snapshot\_date | text |
| verification\_level | text |
| history\_note | text |
| source\_reference | text |
| listing\_id | text |

## Bonte Filipidis demo \| Lisbon &amp; Cascais €1M\+ \| 7 Nov 2026 / Coverage

5 total rows · 5 sampled · Output revision 3
Published: 2026-11-30T11:54:15.188638Z · Producing pipeline version: 1

[CSV sample](outputs/fb075e9d15a0/coverage-523487a5de21/sample.csv) · [JSON sample](outputs/fb075e9d15a0/coverage-523487a5de21/sample.json) · [Schema](outputs/fb075e9d15a0/coverage-523487a5de21/schema.json)

| listings | lisboa | cascais | source | source\_url | price\_cuts\_shown | unresolved\_access\_failures | coverage\_and\_failures |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 4 | 2 | 2 | Porta da Frente Christie's | [https://www\.portadafrente\.com/en/properties](<https://www.portadafrente.com/en/properties>) | 0 | 0 | Optional source: four eligible individual residential listings on the initial sale\-results page\. All four detail pages checked\. This is a small supplemental sample\. |
| 180 | 90 | 90 | Idealista | [https://www\.idealista\.pt/](<https://www.idealista.pt/>) | 9 | 0 | First three €1M\+ sale\-result pages per municipality\. All 180 listing detail pages checked\. Raw detail requests hit HTTP 429; alternative HTML and readable\-page retrieval recovered every selected listing\. Nine displayed previous prices retained\. |
| 0 | 0 | 0 | Engel &amp; Völkers | [https://www\.engelvoelkers\.com/pt/pt/propriedades/res/venda/sector\-imobiliario/lisboa/cascais](<https://www.engelvoelkers.com/pt/pt/propriedades/res/venda/sector-imobiliario/lisboa/cascais>) | 0 | 0 | Optional source not collected; kept the snapshot lean after the required sources and Christie’s supplement were verified\. Not an access failure\. |
| 68 | 28 | 40 | Sotheby's Portugal | [https://www\.sothebysrealtypt\.com/](<https://www.sothebysrealtypt.com/>) | 0 | 0 | First four sale\-result pages per municipality, retaining individually priced residential homes\. 70 candidates checked; two excluded after detail review as a services\-to\-housing conversion and a development\-land package\. One palace has no explicit total bedroom count\. |
| 41 | 9 | 32 | JLL Portugal | [https://properties\.jll\.pt/](<https://properties.jll.pt/>) | 0 | 0 | First six nationwide sale/resale result pages ordered by descending price, then exact municipality and individual residential\-type filtering\. 41 retained detail pages checked\. Eight initial detail timeouts recovered using HTML retrieval\. Development price ranges, land and commercial property excluded\. |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| listings | integer |
| lisboa | integer |
| cascais | integer |
| source | text |
| source\_url | text |
| price\_cuts\_shown | integer |
| unresolved\_access\_failures | integer |
| coverage\_and\_failures | text |

## Bonte Filipidis demo \| Lisbon &amp; Cascais €1M\+ \| 7 Nov 2026 / Exclusions

2 total rows · 2 sampled · Output revision 3
Published: 2026-11-30T11:54:15.188638Z · Producing pipeline version: 1

[CSV sample](outputs/fb075e9d15a0/exclusions-fcc9f1f92978/sample.csv) · [JSON sample](outputs/fb075e9d15a0/exclusions-fcc9f1f92978/sample.json) · [Schema](outputs/fb075e9d15a0/exclusions-fcc9f1f92978/schema.json)

| reason | url | source | listing\_id |
| --- | --- | --- | --- |
| Excluded: services\-to\-housing conversion or development land package, not an individual residential listing | [https://www\.sothebysrealtypt\.com/properties/detached\-house\-carcavelos\-e\-parede\-cascais\_pt1\_80480](<https://www.sothebysrealtypt.com/properties/detached-house-carcavelos-e-parede-cascais_pt1_80480>) | Sotheby's Portugal | 80480 |
| Excluded: services\-to\-housing conversion or development land package, not an individual residential listing | [https://www\.sothebysrealtypt\.com/properties/flat\-chiado\-lisboa\_pt1\_75068](<https://www.sothebysrealtypt.com/properties/flat-chiado-lisboa_pt1_75068>) | Sotheby's Portugal | 75068 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| reason | text |
| url | text |
| source | text |
| listing\_id | text |

## Bonte Filipidis demo \| Lisbon &amp; Cascais €1M\+ \| 7 Nov 2026 / Notes

11 total rows · 10 sampled · Output revision 3
Published: 2026-11-30T11:54:15.188638Z · Producing pipeline version: 1

[CSV sample](outputs/fb075e9d15a0/notes-8a7525b1492f/sample.csv) · [JSON sample](outputs/fb075e9d15a0/notes-8a7525b1492f/sample.json) · [Schema](outputs/fb075e9d15a0/notes-8a7525b1492f/schema.json)

| topic | note |
| --- | --- |
| Bedrooms | Bedroom counts follow the displayed headline typology\. Additional rooms in descriptions \(for example T5\+2\) are not silently added\. One Sotheby’s palace lacks an explicit total bedroom count and remains blank\. |
| Unit of observation | One source listing, deduplicated within each source by listing ID\. Counts are listings, not unique homes across agencies; the same property may appear on multiple sources\. No speculative cross\-source matches\. |
| Currency | All monetary values are EUR asking prices, not transaction prices\. Per\-square\-metre amounts are EUR/m²\. |
| Purpose | One\-off demo snapshot for Andrew Freire, Commercial Director at Bonte Filipidis, Web Summit meeting 11 November 2026 at 10:00\. Collected and verified 7 November 2026\. |
| Availability | Verification establishes what the public source pages displayed on 7 November 2026\. No agency was contacted to confirm availability\. |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| topic | text |
| note | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["snapshot#95;notes"]
  n1["snapshot#95;exclusions"]
  n2["snapshot#95;coverage"]
  n3["snapshot#95;listings"]
  n4["validate#95;listings"]
  n5["Listings"]
  n6["coverage"]
  n7["Coverage"]
  n8["exclusions"]
  n9["Exclusions"]
  n10["notes"]
  n11["Notes"]
  n4 --> n5
  n5 --> n6
  n6 --> n7
  n7 --> n8
  n8 --> n9
  n9 --> n10
  n10 --> n11
  n0 --> n4
  n1 --> n4
  n2 --> n4
  n3 --> n4
  n2 --> n4
  n3 --> n4
  n2 --> n6
  n1 --> n8
  n0 --> n10
```

- **snapshot\_notes**: Interpretation notes and sampling limitations\.
- **snapshot\_exclusions**: Inspected source listings excluded from the residential sample\.
- **snapshot\_coverage**: Source coverage and resolved access failures for the saved snapshot\.
- **snapshot\_listings**: Saved residential listings verified on 7 November 2026\.
- **validate\_listings**: Validate the saved one\-off listing snapshot without revisiting the source websites\.
- **Listings**: Verified source listings in the fixed 7 November 2026 luxury\-property snapshot\.
- **coverage**: Preserve source counts, sampling scope and resolved collection failures\.
- **Coverage**: Coverage and collection notes for each considered source\.
- **exclusions**: Preserve the inspected non\-residential candidates excluded from the sample\.
- **Exclusions**: Source listings excluded after detail inspection\.
- **notes**: Preserve the snapshot date, missing\-history explanation and area definitions\.
- **Notes**: Interpretation notes for using the one\-off sample\.

## Version history

- 2026-11-08T07:57:00.503079Z: v1: Added a one\-off pipeline for the verified Lisbon and Cascais luxury\-property snapshot, keeping all listings and coverage notes in the existing dataset\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/bonte-filipidis-lisbon-cascais-1m-snapshot-c5f15a05fc46?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
