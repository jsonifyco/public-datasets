# Brazilian Apartment Prices per m²

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Apartment sale listing prices per m² from ZAP Imóveis, Viva Real and OLX in São Paulo and Vitória\. The published dataset contains 540 rows\.

[Get the full dataset for free](https://www.jsonify.com/datasets/domus-brazilian-apartment-price-per-m-1e787631c4a4?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 3
- Last published: 2026-11-09T12:51:52.148844Z

## The brief

> I need this data: Apartment sale listing prices per m² from ZAP Imóveis, Viva Real and OLX in São Paulo and Vitória\. The published dataset contains 540 rows\.

Summary from the public dataset description.

## Domus apartment price history / observations

540 total rows · 50 sampled · Output revision 5
Published: 2026-11-09T12:51:52.148844Z · Producing pipeline version: 3

[CSV sample](outputs/e3922300bff0/observations-bfc5a6b45b6a/sample.csv) · [JSON sample](outputs/e3922300bff0/observations-bfc5a6b45b6a/sample.json) · [Schema](outputs/e3922300bff0/observations-bfc5a6b45b6a/schema.json)

| address\_text | neighbourhood | price\_brl | bedrooms | price\_per\_m2 | condo\_fee\_brl | iptu\_brl | listing\_url |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Rua Léo de Morais, 231 \- Vila das Mercês, São Paulo \- SP | Vila das Mercês | 290000 | 2 | 6304\.35 | None | None | [https://www\.zapimoveis\.com\.br/imovel/venda\-apartamento\-2\-quartos\-com\-piscina\-vila\-das\-merces\-zona\-sul\-sao\-paulo\-sp\-46m2\-id\-2894468074/](<https://www.zapimoveis.com.br/imovel/venda-apartamento-2-quartos-com-piscina-vila-das-merces-zona-sul-sao-paulo-sp-46m2-id-2894468074/>) |
| Rua Acopiara, 138 \- Alto da Lapa, São Paulo \- SP | Alto da Lapa | 1500000 | 3 | 14018\.69 | 1700 | 584 | [https://www\.vivareal\.com\.br/imovel/apartamento\-3\-quartos\-alto\-da\-lapa\-zona\-oeste\-sao\-paulo\-com\-garagem\-107m2\-venda\-RS1500000\-id\-2919954390/](<https://www.vivareal.com.br/imovel/apartamento-3-quartos-alto-da-lapa-zona-oeste-sao-paulo-com-garagem-107m2-venda-RS1500000-id-2919954390/>) |
| Avenida Raimundo Pereira de Magalhães, 909 \- Lapa, São Paulo \- SP | Lapa | 830000 | 1 | 15090\.91 | 600 | 25 | [https://www\.zapimoveis\.com\.br/imovel/venda\-apartamento\-1\-quarto\-com\-varanda\-lapa\-zona\-oeste\-sao\-paulo\-sp\-55m2\-id\-2916425979/](<https://www.zapimoveis.com.br/imovel/venda-apartamento-1-quarto-com-varanda-lapa-zona-oeste-sao-paulo-sp-55m2-id-2916425979/>) |
| Rua Enéas Camargo, 326 \- Chácara Maria Trindade, São Paulo \- SP | Chácara Maria Trindade | 200000 | 2 | 4761\.9 | 0 | 0 | [https://www\.vivareal\.com\.br/imovel/apartamento\-2\-quartos\-chacara\-maria\-trindade\-zona\-oeste\-sao\-paulo\-42m2\-venda\-RS200000\-id\-2844185518/](<https://www.vivareal.com.br/imovel/apartamento-2-quartos-chacara-maria-trindade-zona-oeste-sao-paulo-42m2-venda-RS200000-id-2844185518/>) |
| Jardim Camburi, Vitória, ES, 29090580 | Jardim Camburi | 1581418 | 3 | 16823\.6 | 1 | 3 | [https://es\.olx\.com\.br/norte\-do\-espirito\-santo/imoveis/jardim\-camburi\-apartamento\-3\-quartos\-em\-condominio\-com\-lazer\-completo\-e\-sustentabilidade\-1551364860](<https://es.olx.com.br/norte-do-espirito-santo/imoveis/jardim-camburi-apartamento-3-quartos-em-condominio-com-lazer-completo-e-sustentabilidade-1551364860>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| address\_text | text |
| neighbourhood | text |
| price\_brl | double precision |
| bedrooms | double precision |
| price\_per\_m2 | double precision |
| condo\_fee\_brl | double precision |
| iptu\_brl | double precision |
| listing\_url | text |
| source | text |
| city | text |
| property\_type | text |
| area\_m2 | double precision |
| area\_useful\_m2 | double precision |
| area\_total\_m2 | text |
| bathrooms | double precision |
| parking\_spaces | double precision |
| advertiser\_type | text |
| published\_at | text |
| updated\_at | text |
| collected\_at | text |
| latitude | double precision |
| longitude | double precision |
| listing\_id | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["searches"]
  n1["discover"]
  n2["details"]
  n3["validate"]
  n4["observations"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
  n3 --> n4
```

- **searches**: Prepare the six apartment\-sale searches for São Paulo capital and Vitória\.
- **discover**: Read portal results and follow OLX pages when needed to select individual apartments in the exact city, excluding developments with price or area ranges\.
- **details**: Read each listing's current detail page, verify its identity and location, and normalize prices, useful area, address, seller and source dates\.
- **validate**: Validate six source\-city groups, unique source listing identities and positive prices and areas before appending this dated snapshot\.
- **observations**: Daily source\-specific apartment sale observations, preserving previous runs\.

## Version history

- 2026-11-06T19:31:40.541797Z: v1: Created a daily apartment sale sample across three Brazilian portals and two cities, with useful\-area pricing and dated history\.
- 2026-11-06T19:56:19.717245Z: v2: OLX now follows additional search pages when needed to fill the São Paulo sample without including other cities\.
- 2026-11-09T12:47:52.403127Z: v3: Added an expanded one\-off snapshot option with neighbourhood spread, keeping the usual daily sample at ten listings per portal and city\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/domus-brazilian-apartment-price-per-m-1e787631c4a4?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
