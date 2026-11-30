# Bonte Filipidis Lisbon &amp; Cascais €1M\+ Property Listings

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Published tables cover Bonte Filipidis property listings in Lisbon and Cascais, including asking prices, property details and recorded changes\.

[Get the full dataset for free](https://www.jsonify.com/datasets/bonte-filipidis-lisbon-cascais-1m-live-refresh-f96e090101f4?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-11-30T13:26:01.766640Z

## The brief

> I need this data: Published tables cover Bonte Filipidis property listings in Lisbon and Cascais, including asking prices, property details and recorded changes\.

Summary from the public dataset description.

## Bonte Filipidis \| Lisbon &amp; Cascais €1M\+ live comparison / Listings

298 total rows · 50 sampled · Output revision 4
Published: 2026-11-30T13:26:01.766640Z · Producing pipeline version: Unknown

[CSV sample](outputs/df0b57360983/listings-5009238dba6b/sample.csv) · [JSON sample](outputs/df0b57360983/listings-5009238dba6b/sample.json) · [Schema](outputs/df0b57360983/listings-5009238dba6b/schema.json)

| agency | area\_basis | area\_m2 | asking\_price\_eur | bedrooms | days\_on\_market | first\_listed\_date | history\_note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| JLL Portugal | Source area \(definition not specified\) | 819 | 5900000 | 5 | None | None | First\-listed date and days on market are not asserted from creation or update metadata\. |
| Quintela \+ Penalva \| Knight Frank | Gross area | 122 | 1300000 | 3 | None | None | First\-listed date and days on market are not asserted from creation or update metadata\. |
| Imojoy Real Estate | Gross area | 157 | 1075000 | 3 | None | None | First\-listed date and days on market are not asserted from creation or update metadata\. |
| Hugo Glória | Gross area | 578 | 2999999 | 9 | None | None | First\-listed date and days on market are not asserted from creation or update metadata\. |
| Engel &amp; Völkers Lisboa | Gross area | 540 | 3500000 | 5 | None | None | First\-listed date and days on market are not asserted from creation or update metadata\. |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| agency | text |
| area\_basis | text |
| area\_m2 | double precision |
| asking\_price\_eur | double precision |
| bedrooms | integer |
| days\_on\_market | text |
| first\_listed\_date | text |
| history\_note | text |
| listing\_id | text |
| municipality | text |
| parish | text |
| parish\_original | text |
| previous\_price\_eur | double precision |
| price\_cut\_amount\_eur | double precision |
| price\_per\_m2\_basis | text |
| price\_per\_m2\_eur | double precision |
| property\_type | text |
| result\_page | integer |
| result\_url | text |
| snapshot\_date | text |
| source | text |
| source\_reference | text |
| source\_title | text |
| url | text |
| verification\_level | text |

## Bonte Filipidis \| Lisbon &amp; Cascais €1M\+ live comparison / Changes since 7 Nov

109 total rows · 50 sampled · Output revision 4
Published: 2026-11-30T13:26:01.766640Z · Producing pipeline version: Unknown

[CSV sample](outputs/df0b57360983/changes-since-7-nov-f7b1336aefee/sample.csv) · [JSON sample](outputs/df0b57360983/changes-since-7-nov-f7b1336aefee/sample.json) · [Schema](outputs/df0b57360983/changes-since-7-nov-f7b1336aefee/schema.json)

| baseline\_date | change\_eur | change\_pct | change\_type | evidence | listing\_id | municipality | new\_asking\_price\_eur |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2026\-11\-07 | \-370000 | \-6\.3248 | Price change | Detail page checked | OTH103323 | Cascais | 5480000 |
| 2026\-11\-07 | None | None | New to sample | Detail page checked | 35049536 | Lisboa | 1725000 |
| 2026\-11\-07 | None | None | No longer shown | Public listing URL returned HTTP 404\. | 34280888 | Lisboa | None |
| 2026\-11\-07 | None | None | New to sample | Detail page checked | 33850759 | Lisboa | 1690000 |
| 2026\-11\-07 | None | None | No longer shown | Public listing URL returned HTTP 404\. | 34996569 | Lisboa | None |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| baseline\_date | text |
| change\_eur | double precision |
| change\_pct | double precision |
| change\_type | text |
| evidence | text |
| listing\_id | text |
| municipality | text |
| new\_asking\_price\_eur | double precision |
| old\_asking\_price\_eur | integer |
| snapshot\_date | text |
| source | text |
| source\_title | text |
| status | text |
| url | text |

## Bonte Filipidis \| Lisbon &amp; Cascais €1M\+ live comparison / Coverage

4 total rows · 4 sampled · Output revision 4
Published: 2026-11-30T13:26:01.766640Z · Producing pipeline version: Unknown

[CSV sample](outputs/df0b57360983/coverage-523487a5de21/sample.csv) · [JSON sample](outputs/df0b57360983/coverage-523487a5de21/sample.json) · [Schema](outputs/df0b57360983/coverage-523487a5de21/schema.json)

| cascais | detail\_checks\_attempted | detail\_checks\_unverified | lisboa | listings | new\_to\_sample | no\_longer\_shown | pages\_requested |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 90 | 211 | 0 | 90 | 180 | 31 | 31 | 6 |
| 43 | 77 | 0 | 29 | 72 | 7 | 3 | 8 |
| 30 | 44 | 0 | 8 | 38 | 3 | 6 | 6 |
| 4 | 12 | 0 | 4 | 8 | 8 | 4 | 1 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| cascais | bigint |
| detail\_checks\_attempted | bigint |
| detail\_checks\_unverified | bigint |
| lisboa | bigint |
| listings | bigint |
| new\_to\_sample | bigint |
| no\_longer\_shown | bigint |
| pages\_requested | bigint |
| pages\_verified | bigint |
| price\_changes | bigint |
| price\_cuts\_shown | bigint |
| rate\_limited\_listing\_checks | bigint |
| rate\_limited\_result\_pages | bigint |
| result\_card\_only | bigint |
| sampling | text |
| snapshot\_date | text |
| source | text |
| source\_url | text |
| unresolved\_comparisons | bigint |
| unverified\_result\_urls | text |
| access\_note | text |

## Bonte Filipidis \| Lisbon &amp; Cascais €1M\+ live comparison / Exclusions

2 total rows · 2 sampled · Output revision 4
Published: 2026-11-30T13:26:01.766640Z · Producing pipeline version: Unknown

[CSV sample](outputs/df0b57360983/exclusions-fcc9f1f92978/sample.csv) · [JSON sample](outputs/df0b57360983/exclusions-fcc9f1f92978/sample.json) · [Schema](outputs/df0b57360983/exclusions-fcc9f1f92978/schema.json)

| listing\_id | reason | source | url |
| --- | --- | --- | --- |
| 80480 | Non\-residential property or land package | Sotheby's Portugal | [https://www\.sothebysrealtypt\.com/properties/detached\-house\-carcavelos\-e\-parede\-cascais\_pt1\_80480](<https://www.sothebysrealtypt.com/properties/detached-house-carcavelos-e-parede-cascais_pt1_80480>) |
| 75068 | Non\-residential property or land package | Sotheby's Portugal | [https://www\.sothebysrealtypt\.com/properties/flat\-chiado\-lisboa\_pt1\_75068](<https://www.sothebysrealtypt.com/properties/flat-chiado-lisboa_pt1_75068>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| listing\_id | text |
| reason | text |
| source | text |
| url | text |

## Bonte Filipidis \| Lisbon &amp; Cascais €1M\+ live comparison / Notes

7 total rows · 7 sampled · Output revision 4
Published: 2026-11-30T13:26:01.766640Z · Producing pipeline version: Unknown

[CSV sample](outputs/df0b57360983/notes-8a7525b1492f/sample.csv) · [JSON sample](outputs/df0b57360983/notes-8a7525b1492f/sample.json) · [Schema](outputs/df0b57360983/notes-8a7525b1492f/schema.json)

| note | topic |
| --- | --- |
| Idealista pages 1–3 per municipality; Sotheby's pages 1–4 per municipality; JLL national sale/resale pages 1–6 by descending price; Christie's first property result page filtered to sales\. | Sampling |
| New to sample does not prove a first listing date\. No longer shown describes verified page or eligibility status and is not evidence of a sale\. Unresolved comparisons are excluded from the no\-longer\-shown count\. | Changes |
| Live cards are identified separately if listing detail cannot be checked\. Rate limits and page gaps are recorded in Coverage\. Area basis differs across publishers\. | Evidence |
| Exact source and listing ID; no cross\-agency property matching\. No scheduled refresh\. | Identity |
| Baseline 7 November 2026; live observation dated 2026\-11\-30 in Lisbon time\. | Dates |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| note | text |
| topic | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["november#95;snapshot"]
  n1["plan#95;pages"]
  n2["collect#95;pages"]
  n3["plan#95;details"]
  n4["check#95;details"]
  n5["reconcile"]
  n6["Listings"]
  n7["changes"]
  n8["Changes since 7 Nov"]
  n9["coverage"]
  n10["Coverage"]
  n11["exclusions"]
  n12["Exclusions"]
  n13["notes"]
  n14["Notes"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n6 --> n7
  n7 --> n8
  n8 --> n9
  n9 --> n10
  n10 --> n11
  n11 --> n12
  n12 --> n13
  n13 --> n14
  n0 --> n1
  n0 --> n1
```

- **november\_snapshot**: Baseline listings verified on 7 November 2026\.
- **plan\_pages**: Use the same page counts and ranking as the 7 November snapshot\.
- **collect\_pages**: Read each public ranked page and record any blocked or rate\-limited results\.
- **plan\_details**: Deduplicate exact source listing IDs, then queue current candidates and baseline listings missing from the sample\.
- **check\_details**: Check individual listing pages for price, property details and explicit missing\-page evidence\.
- **reconcile**: Publish fresh asking prices and compare exact source listing IDs with 7 November\.
- **Listings**: Current listings with source evidence and asking prices\.
- **changes**: Save price comparisons, additions, absences and unresolved checks\.
- **Changes since 7 Nov**: Observed comparison events by source and listing ID\.
- **coverage**: Save observed source coverage, rate limits and comparison counts\.
- **Coverage**: Pages verified, listings saved, access gaps and changes by source\.
- **exclusions**: Save result cards excluded after detail review\.
- **Exclusions**: Candidate result cards excluded during detail verification\.
- **notes**: Publish the criteria and interpretation of changes\.
- **Notes**: Scope, sampling and interpretation notes for the comparison\.

## Version history

- 2026-11-30T12:37:08.228756Z: v1: Refresh all four public sources and compare exact listing IDs against the November snapshot\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/bonte-filipidis-lisbon-cascais-1m-live-refresh-f96e090101f4?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
