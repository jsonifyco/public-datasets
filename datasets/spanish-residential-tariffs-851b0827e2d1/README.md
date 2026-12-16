# Spanish Residential Electricity and Gas Tariffs

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Spanish residential electricity and gas tariff sample with published prices, fees, contract terms and source links\.

[Get the full dataset for free](https://www.jsonify.com/datasets/spanish-residential-tariffs-851b0827e2d1?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-11-11T20:42:25.162441Z

## The brief

> I need this data: Spanish residential electricity and gas tariff sample with published prices, fees, contract terms and source links\.

Summary from the public dataset description.

## Spanish residential tariff sample / tariffs

61 total rows · 10 sampled · Output revision 1
Published: 2026-11-11T20:42:25.162441Z · Producing pipeline version: 1

[CSV sample](outputs/7f69123647d7/tariffs-3057902be319/sample.csv) · [JSON sample](outputs/7f69123647d7/tariffs-3057902be319/sample.json) · [Schema](outputs/7f69123647d7/tariffs-3057902be319/schema.json)

| plan\_name | provider | energy\_eur\_kwh | energy\_p1\_eur\_kwh | energy\_p2\_eur\_kwh | energy\_p3\_eur\_kwh | monthly\_fee\_eur | monthly\_fee\_taxes\_included |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Tarifa Estable de Luz — clientes sin Pepephone | Pepeenergy | 0\.1199 | None | None | None | 4 | True |
| Octopus Gas RL1 | Octopus Spain | 0\.105 | None | None | None | 6\.41791667 | False |
| Tarifa de gas RL3 | Holaluz | 0\.114 | None | None | None | 22\.28 | False |
| Tarifa Gas Mercado RL\.3 | Podo | None | None | None | None | 21\.32 | False |
| Tarifa Conecta Luz | Endesa | 0\.12999 | None | None | None | None | None |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| plan\_name | text |
| provider | text |
| energy\_eur\_kwh | double precision |
| energy\_p1\_eur\_kwh | double precision |
| energy\_p2\_eur\_kwh | double precision |
| energy\_p3\_eur\_kwh | double precision |
| monthly\_fee\_eur | double precision |
| monthly\_fee\_taxes\_included | boolean |
| power\_p1 | double precision |
| power\_p2 | double precision |
| power\_unit | text |
| telecom\_monthly\_price\_eur | text |
| source\_url | text |
| product\_type | text |
| price\_type | text |
| index\_formula | text |
| permanence\_contract | text |
| promo\_discount | text |
| taxes\_included | boolean |
| valid\_from | text |
| price\_notes | text |
| price\_evidence | text |
| telecom\_speed\_data | text |
| scraped\_at | text |
| plan\_id | text |

## Spanish residential tariff sample / coverage

42 total rows · 10 sampled · Output revision 1
Published: 2026-11-11T20:42:25.162441Z · Producing pipeline version: 1

[CSV sample](outputs/7f69123647d7/coverage-c3a3091b9d32/sample.csv) · [JSON sample](outputs/7f69123647d7/coverage-c3a3091b9d32/sample.json) · [Schema](outputs/7f69123647d7/coverage-c3a3091b9d32/schema.json)

| provider | status | plans\_kept | source\_url | plans\_dropped | scraped\_at | detail |
| --- | --- | --- | --- | --- | --- | --- |
| Iberdrola | collected | 2 | [https://www\.iberdrola\.es/luz/tarifas/plan\-online\-tres\-periodos](<https://www.iberdrola.es/luz/tarifas/plan-online-tres-periodos>) | 0 | 2026\-11\-11T20:41:15\.682131\+00:00 | Complete core\-price offers retained; personalised quotes, historical averages and unreadable prices excluded\. |
| Podo | no\_readable\_core\_price | 0 | [https://www\.mipodo\.com/tarifas\-luz/mercado](<https://www.mipodo.com/tarifas-luz/mercado>) | 0 | 2026\-11\-11T20:42:00\.539587\+00:00 | Complete core\-price offers retained; personalised quotes, historical averages and unreadable prices excluded\. |
| Pepeenergy | collected | 2 | [https://www\.pepeenergy\.com/tarifas\-luz/tarifa\-estable\-luz](<https://www.pepeenergy.com/tarifas-luz/tarifa-estable-luz>) | 0 | 2026\-11\-11T20:41:10\.280209\+00:00 | Complete core\-price offers retained; personalised quotes, historical averages and unreadable prices excluded\. |
| Repsol | no\_readable\_core\_price | 0 | [https://www\.repsol\.es/particulares/hogar/luz\-y\-gas/tarifas/tarifa\-sin\-horarios/](<https://www.repsol.es/particulares/hogar/luz-y-gas/tarifas/tarifa-sin-horarios/>) | 0 | 2026\-11\-11T20:40:58\.192366\+00:00 | Complete core\-price offers retained; personalised quotes, historical averages and unreadable prices excluded\. |
| Endesa | collected | 1 | [https://www\.endesa\.com/es/luz\-y\-gas/luz/conecta\-de\-endesa](<https://www.endesa.com/es/luz-y-gas/luz/conecta-de-endesa>) | 0 | 2026\-11\-11T20:41:04\.145480\+00:00 | Complete core\-price offers retained; personalised quotes, historical averages and unreadable prices excluded\. |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| provider | text |
| status | text |
| plans\_kept | integer |
| source\_url | text |
| plans\_dropped | integer |
| scraped\_at | text |
| detail | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["sources"]
  n1["collect"]
  n2["deduplicate"]
  n3["route"]
  n4["tariffs"]
  n5["coverage"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
  n3 --> n5
  n3 --> n4
```

- **sources**: Select public Spanish residential electricity and gas offer pages for the one\-off sample\.
- **collect**: Read public tariff prices and terms, excluding inaccessible or incomplete offers without interacting with verification challenges\.
- **deduplicate**: Keep one record per named tariff variant and preserve a page\-by\-page coverage report\.
- **route**: Separate usable tariff rows from source coverage and exclusion notes\.
- **tariffs**: sink
- **coverage**: sink

## Version history

- 2026-11-11T20:40:40.087756Z: v1: Builds a private one\-off Spanish electricity and gas tariff sample with source links, price terms and a separate page coverage report\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/spanish-residential-tariffs-851b0827e2d1?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
