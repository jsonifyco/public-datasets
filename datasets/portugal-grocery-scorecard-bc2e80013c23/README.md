# Portugal Grocery Scorecard

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Portugal Grocery Scorecard brings together public supermarket price observations and price comparisons for Portugal\.

[Get the full dataset for free](https://www.jsonify.com/datasets/portugal-grocery-scorecard-bc2e80013c23?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-12-07T16:26:54.453561Z

## The brief

> I need this data: Portugal Grocery Scorecard brings together public supermarket price observations and price comparisons for Portugal\.

Summary from the public dataset description.

## Portugal Grocery Observations / observations

27 total rows · 10 sampled · Output revision 1
Published: 2026-12-07T16:26:54.453561Z · Producing pipeline version: 1

[CSV sample](outputs/a99cf68c2a04/observations-bfc5a6b45b6a/sample.csv) · [JSON sample](outputs/a99cf68c2a04/observations-bfc5a6b45b6a/sample.json) · [Schema](outputs/a99cf68c2a04/observations-bfc5a6b45b6a/schema.json)

| product | metric | period | category | data\_type | evidence | period\_end | period\_start |
| --- | --- | --- | --- | --- | --- | --- | --- |
| None | Average spend per visit | primeiras 40 semanas de 2026 | Take\-home consumer goods | Purchase panel | O Lidl apresenta uma evolução mais abrangente\. A frequência de compra passou de 19,9 para 20,7 visitas, o gasto médio por visita aumentou de 21,23 euros para 22,43 euros e o volume adquirido subiu de 8,30 para 8,41 unidades\. A insígnia consegue, assim, combinar visitas mais frequentes com cabazes de maior valor e volume\. | None | None |
| Leite UHT Meio Gordo Continente | Online unit price | 2026\-12\-07 | Semi\-skimmed UHT milk | Advertised price | 0,85€/lt | 2026\-12\-07 | 2026\-12\-07 |
| None | Household penetration | primeiras 40 semanas de 2026 | Take\-home consumer goods | Purchase panel | Os resultados mostram que conquistar compradores e aumentar o valor das compras são desafios distintos\. A Mercadona, por exemplo, aumentou a sua penetração de 59,5% para 61,7%, mas registou uma redução do gasto médio por visita, de 29,99 euros para 29,10 euros\. Já o Pingo Doce e o Lidl conseguiram aumentar o valor médio dos cabazes, acompanhando o crescimento das respetivas quotas de mercado\. | None | None |
| None | Purchase frequency | primeiras 40 semanas de 2026 | Take\-home consumer goods | Purchase panel | O Lidl apresenta uma evolução mais abrangente\. A frequência de compra passou de 19,9 para 20,7 visitas, o gasto médio por visita aumentou de 21,23 euros para 22,43 euros e o volume adquirido subiu de 8,30 para 8,41 unidades\. A insígnia consegue, assim, combinar visitas mais frequentes com cabazes de maior valor e volume\. | None | None |
| None | Purchase frequency | primeiras 40 semanas de 2026 | Take\-home consumer goods | Purchase panel | No Pingo Doce, o gasto médio por visita aumentou de 26,09 euros para 27,24 euros, acompanhado por um ligeiro crescimento do volume adquirido, que chegou às 8,58 unidades por compra\. A frequência manteve\-se praticamente estável, nas 26,1 visitas\. | None | None |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| product | text |
| metric | text |
| period | text |
| category | text |
| data\_type | text |
| evidence | text |
| period\_end | text |
| period\_start | text |
| prior\_year\_value | double precision |
| promotion\_note | text |
| retailer | text |
| scope | text |
| sku | text |
| source | text |
| source\_url | text |
| unit | text |
| value | double precision |
| observation\_id | text |

## Portugal Grocery Observations / price\_comparisons

9 total rows · 9 sampled · Output revision 1
Published: 2026-12-07T16:26:54.453561Z · Producing pipeline version: 1

[CSV sample](outputs/a99cf68c2a04/price-comparisons-742a238b005f/sample.csv) · [JSON sample](outputs/a99cf68c2a04/price-comparisons-742a238b005f/sample.json) · [Schema](outputs/a99cf68c2a04/price-comparisons-742a238b005f/schema.json)

| product | advertised\_price | paid\_price | advertised\_date | advertised\_source\_url | category | comparison\_status | evaluated\_on |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Ovos de Solo Classe XL Continente | 2\.35 | 1\.58 | 2026\-12\-07 | [https://www\.continente\.pt/produto/ovos\-de\-solo\-classe\-xl\-continente\-6903601\.html](<https://www.continente.pt/produto/ovos-de-solo-classe-xl-continente-6903601.html>) | Eggs | No overlapping shelf snapshot | 2026\-12\-07 |
| leite uht auchan meio gordo 1l | 0\.85 | 0\.88 | 2026\-12\-07 | [https://www\.auchan\.pt/pt/alimentacao/produtos\-lacteos/leites/leite\-uht/leite\-uht\-auchan\-meio\-gordo\-1l/3010403\.html](<https://www.auchan.pt/pt/alimentacao/produtos-lacteos/leites/leite-uht/leite-uht-auchan-meio-gordo-1l/3010403.html>) | Semi\-skimmed UHT milk | No overlapping shelf snapshot | 2026\-12\-07 |
| azeite auchan bio virgem extra 500ml | 10\.98 | 5\.92 | 2026\-12\-07 | [https://www\.auchan\.pt/pt/alimentacao/mercearia/azeite\-oleo\-e\-vinagre/azeite\-especial\-dop\-e\-bio/azeite\-auchan\-bio\-virgem\-extra\-500ml/2732097\.html](<https://www.auchan.pt/pt/alimentacao/mercearia/azeite-oleo-e-vinagre/azeite-especial-dop-e-bio/azeite-auchan-bio-virgem-extra-500ml/2732097.html>) | Extra virgin olive oil | No overlapping shelf snapshot | 2026\-12\-07 |
| Tomate Chucha Continente | 2\.69 | 2\.72 | 2026\-12\-07 | [https://www\.continente\.pt/produto/tomate\-chucha\-continente\-2076838\.html](<https://www.continente.pt/produto/tomate-chucha-continente-2076838.html>) | Tomatoes | No overlapping shelf snapshot | 2026\-12\-07 |
| ovos galinhas solo auchan classe m 24un | 1\.44 | 1\.58 | 2026\-12\-07 | [https://www\.auchan\.pt/pt/alimentacao/produtos\-lacteos/ovos/ovos\-galinhas\-criadas\-no\-solo/ovos\-auchan\-galinhas\-solo\-classe\-m\-duas\-duzias/446856\.html](<https://www.auchan.pt/pt/alimentacao/produtos-lacteos/ovos/ovos-galinhas-criadas-no-solo/ovos-auchan-galinhas-solo-classe-m-duas-duzias/446856.html>) | Eggs | No overlapping shelf snapshot | 2026\-12\-07 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| product | text |
| advertised\_price | double precision |
| paid\_price | double precision |
| advertised\_date | text |
| advertised\_source\_url | text |
| category | text |
| comparison\_status | text |
| evaluated\_on | text |
| paid\_period\_end | text |
| paid\_period\_start | text |
| paid\_source\_url | text |
| promotion\_note | text |
| retailer | text |
| unit | text |
| observation\_id | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["sources"]
  n1["plan"]
  n2["collect"]
  n3["validate"]
  n4["compare"]
  n5["tables"]
  n6["observations"]
  n7["price#95;comparisons"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n0 --> n1
  n5 --> n6
  n5 --> n7
  n0 --> n1
```

- **sources**: The supermarket products, official food price tables and Portuguese household purchase report index\.
- **plan**: Queue the public supermarket products, official food price tables, and Portugal retail panel releases\.
- **collect**: Read each public source and retain numeric observations with their original periods, units and evidence\.
- **validate**: Check that all three types of evidence are present and that their periods and source identities stay separate\.
- **compare**: Align the supermarket basket with category prices paid in the same units, flag nonoverlapping dates, and keep the reporting scopes visible\.
- **tables**: Keep original observations and the like\-for\-like comparison checks on separate worksheets\.
- **observations**: Source\-linked advertised prices, paid prices and retailer purchase metrics\.
- **price\_comparisons**: Each tracked shelf offer next to its potential household price benchmark and comparison status\.

## Version history

- 2026-12-07T16:25:23.636694Z: v1: Added a comparison worksheet that shows where advertised prices and household price benchmarks line up\. Both the price history and the comparison retain promotions that retailers publish\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/portugal-grocery-scorecard-bc2e80013c23?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
