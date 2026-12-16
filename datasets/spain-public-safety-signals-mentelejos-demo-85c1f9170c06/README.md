# Spain Public\-Safety Signals

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Spain public\-safety signals dataset with 3,939 rows across signals and source\-coverage tables\. The signals table contains 3,925 rows; the coverage table contains 14\.

[Get the full dataset for free](https://www.jsonify.com/datasets/spain-public-safety-signals-mentelejos-demo-85c1f9170c06?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 2
- Last published: 2026-11-09T11:05:24.629643Z

## The brief

> I need this data: Spain public\-safety signals dataset with 3,939 rows across signals and source\-coverage tables\. The signals table contains 3,925 rows; the coverage table contains 14\.

Summary from the public dataset description.

## Spain public\-safety signals / signals

3,925 total rows · 50 sampled · Output revision 15
Published: 2026-11-09T11:05:24.629643Z · Producing pipeline version: 2

[CSV sample](outputs/15a77f8665eb/signals-c1d2c1df9eab/sample.csv) · [JSON sample](outputs/15a77f8665eb/signals-c1d2c1df9eab/sample.json) · [Schema](outputs/15a77f8665eb/signals-c1d2c1df9eab/schema.json)

| title | incident\_type | event\_date | locations | url | source | severity | alert\_status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| vehicleObstruction · DP\-7001 · As Pontes de García Rodríguez · A Coruña | traffic | None | None | [https://nap\.dgt\.es/datex2/v3/dgt/SituationPublication/datex2\_v37\.xml\#29822198](<https://nap.dgt.es/datex2/v3/dgt/SituationPublication/datex2_v37.xml#29822198>) | DGT | None | None |
| vehicleObstruction · N\-330 · Zaragoza · Zaragoza | traffic | None | None | [https://nap\.dgt\.es/datex2/v3/dgt/SituationPublication/datex2\_v37\.xml\#29820375](<https://nap.dgt.es/datex2/v3/dgt/SituationPublication/datex2_v37.xml#29820375>) | DGT | None | None |
| abnormalTraffic · A\-5 · Navalcarnero · Madrid | traffic | None | None | [https://nap\.dgt\.es/datex2/v3/dgt/SituationPublication/datex2\_v37\.xml\#29816841](<https://nap.dgt.es/datex2/v3/dgt/SituationPublication/datex2_v37.xml#29816841>) | DGT | medium | None |
| Aviso de lluvias de nivel amarillo\. Estrecho | weather alert | None | \["Estrecho"\] | [https://www\.aemet\.es/documentos\_d/eltiempo/prediccion/avisos/cap/Z\_CAP\_C\_LEMM\_20261109104951\_AFAZ611104PRP21123\.xml](<https://www.aemet.es/documentos_d/eltiempo/prediccion/avisos/cap/Z_CAP_C_LEMM_20261109104951_AFAZ611104PRP21123.xml>) | AEMET | amarillo | Actual |
| vehicleObstruction · LU\-P\-2601 · Xove · Lugo | traffic | None | None | [https://nap\.dgt\.es/datex2/v3/dgt/SituationPublication/datex2\_v37\.xml\#29857278](<https://nap.dgt.es/datex2/v3/dgt/SituationPublication/datex2_v37.xml#29857278>) | DGT | None | None |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| incident\_type | text |
| event\_date | text |
| locations | jsonb |
| url | text |
| source | text |
| severity | text |
| alert\_status | text |
| message\_type | text |
| published\_at | text |
| valid\_from | text |
| valid\_to | text |
| municipality | text |
| province | text |
| latitude | double precision |
| longitude | double precision |
| coordinate\_note | text |
| area\_polygons | jsonb |
| summary\_body | text |
| source\_type | text |
| source\_count | integer |
| observed\_at | text |
| last\_observed\_at | text |
| source\_created\_at | text |
| publication\_precision | text |
| source\_url | text |
| source\_references | text |
| kind | text |
| dedupe\_evidence | text |
| reports | jsonb |
| sources | jsonb |
| source\_version | text |
| incident\_id | text |
| source\_id | text |
| record\_id | text |

## Spain public\-safety signals / coverage

14 total rows · 10 sampled · Output revision 15
Published: 2026-11-09T11:05:24.629643Z · Producing pipeline version: 2

[CSV sample](outputs/15a77f8665eb/coverage-c3a3091b9d32/sample.csv) · [JSON sample](outputs/15a77f8665eb/coverage-c3a3091b9d32/sample.json) · [Schema](outputs/15a77f8665eb/coverage-c3a3091b9d32/schema.json)

| kind | current\_signals | coverage\_note | source | source\_url | source\_type | status | checked\_at |
| --- | --- | --- | --- | --- | --- | --- | --- |
| coverage | 0 | Official Ministry releases include Policía Nacional and civil\-protection notices; selective published coverage\. | Ministerio del Interior / Policía Nacional | [https://www\.interior\.gob\.es/opencms/es/prensa/noticias/](<https://www.interior.gob.es/opencms/es/prensa/noticias/>) | official | no\_recent\_signals | 2026\-11\-09T11:00:49\.306177\+00:00 |
| coverage | 0 | Public communications only\. CAT112 open data aggregates monthly counts and is not a live incident feed\. | CAT112 \(Govern\.cat\) | [https://govern\.cat/salapremsa/api/v1/rss/search?objectType=1&amp;departament=401](<https://govern.cat/salapremsa/api/v1/rss/search?objectType=1&amp;departament=401>) | official | no\_recent\_signals | 2026\-11\-09T11:00:49\.017139\+00:00 |
| coverage | 0 | Public communications only\. No open incident stream verified; institutional SMS/email and private emergency tracking are excluded\. | 112 Comunidad de Madrid | [https://www\.comunidad\.madrid/seguridad\-emergencias\-asem\-112](<https://www.comunidad.madrid/seguridad-emergencias-asem-112>) | official | coverage\_gap | 2026\-11\-09T11:00:50\.922147\+00:00 |
| coverage | 0 | Recent public notices from the press index\. | Protección Civil España | [https://www\.proteccioncivil\.es/sala\-de\-prensa/notas\-prensa](<https://www.proteccioncivil.es/sala-de-prensa/notas-prensa>) | official | no\_recent\_signals | 2026\-11\-09T11:00:49\.304542\+00:00 |
| coverage | 224 | Current warnings and forecast horizon; removed warnings before first collection cannot be replayed\. | AEMET | [https://www\.aemet\.es/documentos\_d/eltiempo/prediccion/avisos/rss/CAP\_AFAE\_RSS\.xml](<https://www.aemet.es/documentos_d/eltiempo/prediccion/avisos/rss/CAP_AFAE_RSS.xml>) | official | ok | 2026\-11\-09T11:00:48\.293925\+00:00 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| kind | text |
| current\_signals | integer |
| coverage\_note | text |
| source | text |
| source\_url | text |
| source\_type | text |
| status | text |
| checked\_at | text |
| history\_start | text |
| oldest\_listing\_at | text |
| observed\_count | integer |
| retained\_signals | integer |
| excluded\_count | integer |
| duplicate\_links | integer |
| detail\_failure\_count | integer |
| failure | text |
| detail\_failures | jsonb |

## How the pipeline works

```mermaid
flowchart LR
  n0["sources"]
  n1["discover"]
  n2["prepare#95;details"]
  n3["read#95;details"]
  n4["retain#95;history"]
  n5["match#95;incidents"]
  n6["assemble"]
  n7["separate#95;outputs"]
  n8["signals"]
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

- **sources**: Select the official Spanish safety feeds and regional news indexes, and set the recent\-history window\.
- **discover**: Read each source independently and preserve its status, history limits and discovered public records\.
- **prepare\_details**: Carry source coverage forward and deduplicate exact article URLs before reading their details\.
- **read\_details**: Read CAP warning details and article bodies, retaining only recent source\-backed public\-safety signals\.
- **retain\_history**: Retain the recent observed history, group corroborated reports of the same incident, and report coverage and failures for every source\.
- **match\_incidents**: Compare candidate reports across official and news sources, requiring specific corroborating incident facts before grouping\.
- **assemble**: Publish one row per corroborated incident with every original report retained, plus source coverage and failures\.
- **separate\_outputs**: Separate verified incident rows from source coverage and failure notes\.
- **signals**: sink
- **coverage**: sink

## Version history

- 2026-11-07T19:36:03.093726Z: v1: Adds a Spain public\-safety feed with recent official and regional news reports, corroborated incident grouping and source coverage notes\.
- 2026-11-08T08:04:42.798968Z: v2: Fixed updates failing as recent observation history grows\. Existing observations are retained without reducing the history window or source coverage\.

## Recorded repairs

- 2026-11-08T08:02:37.015939Z: no change
- 2026-11-08T08:04:53.855133Z: repaired

[Get the full dataset for free](https://www.jsonify.com/datasets/spain-public-safety-signals-mentelejos-demo-85c1f9170c06?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
