# Airside Transit Visa Rules

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Information on transit visa rules, electronic travel authorisations and document exemptions for airport and passport combinations\.

[Get the full dataset for free](https://www.jsonify.com/datasets/airside-transit-visa-rules-sample-d375a83266c3?action=get) — CSV or JSON · Email required

- Refresh: daily
- Active pipeline version: 3
- Last published: 2026-12-13T06:10:10.613761Z

## The brief

> I need this data: Information on transit visa rules, electronic travel authorisations and document exemptions for airport and passport combinations\.

Summary from the public dataset description.

## Airside transit visa rules sample / main

205 total rows · 50 sampled · Output revision 19
Published: 2026-12-13T06:10:10.613761Z · Producing pipeline version: 3

[CSV sample](outputs/b9cd40da5261/main-0d6e4079e367/sample.csv) · [JSON sample](outputs/b9cd40da5261/main-0d6e4079e367/sample.json) · [Schema](outputs/b9cd40da5261/main-0d6e4079e367/schema.json)

| airside\_transit\_visa\_required | changed\_at | checked\_at | conditions\_exemptions | current\_conditions\_exemptions | electronic\_authorisation\_notes | esta\_or\_eta\_required | evidence\_excerpt |
| --- | --- | --- | --- | --- | --- | --- | --- |
| not required | None | 2026\-12\-13T06:00:51\+00:00 | Incheon Airport international airside connection without Korean immigration clearance\. Korean embassy C\-3\-10 guidance explicitly permits all nationalities other than ordinary passports of Egypt, Sudan, Syria and Yemen to transit without a visa if they will not clear immigration at Incheon\. The separate 30\-day Tourist/Transit B\-2 entry scheme and its excluded\-country list do not govern this airside result\. No numeric airside layover maximum is stated on the cited C\-3\-10 page\. | Ordinary Kenyan passport holders may connect internationally at Seoul Incheon without a visa if they do not clear Korean immigration\. The separate 30\-day B\-2 transit\-entry scheme does not govern this connection\. | No K\-ETA applies to this connection without immigration clearance\. | no | All other nationalities \(excluding the aforementioned countries\) who will NOT clear through immigration at Incheon Airport may transit without visa\. |
| required | 2026\-12\-13T06:00:57\+00:00 | 2026\-12\-13T06:00:57\+00:00 | Single German airport, remain in its international transit area, onward destination outside Schengen\. Entering Schengen or a connection within Schengen requires separate entry eligibility\. Category A airport transit visa normally required\. Exemptions include valid EU/Schengen visas or national residence permits; specified residence permits from Andorra, Japan, Canada, San Marino or USA; valid EEA, Japanese, Canadian or US visas\. Check exact permit eligibility with the official source\. | Ghanaian ordinary\-passport holders need a category A airport transit visa for transit at German airports, including Frankfurt and Munich, unless an exemption applies\. Exemptions: valid EU/Schengen visas or national residence permits; certain residence permits from Andorra, Japan, Canada, San Marino or the US; valid EEA, Japanese, Canadian or US visas\. Entering Schengen or connecting within Schengen needs separate eligibility\. | No electronic travel authorisation is cited for airside transit\. ETIAS applies to entry, not to airside passengers\. | no | The vast majority of foreign travellers benefit from the “transit privilege”\. |
| not required | None | 2026\-12\-13T06:00:51\+00:00 | Incheon Airport international airside connection without Korean immigration clearance\. Korean embassy C\-3\-10 guidance explicitly permits all nationalities other than ordinary passports of Egypt, Sudan, Syria and Yemen to transit without a visa if they will not clear immigration at Incheon\. The separate 30\-day Tourist/Transit B\-2 entry scheme and its excluded\-country list do not govern this airside result\. No numeric airside layover maximum is stated on the cited C\-3\-10 page\. | Ordinary Vietnamese passport holders may connect internationally at Seoul Incheon without a visa if they do not clear Korean immigration\. The separate 30\-day B\-2 transit\-entry scheme does not govern this connection\. | No K\-ETA applies to this connection without immigration clearance\. | no | All other nationalities \(excluding the aforementioned countries\) who will NOT clear through immigration at Incheon Airport may transit without visa\. |
| not required | None | 2026\-12\-13T06:00:51\+00:00 | Incheon Airport international airside connection without Korean immigration clearance\. Korean embassy C\-3\-10 guidance explicitly permits all nationalities other than ordinary passports of Egypt, Sudan, Syria and Yemen to transit without a visa if they will not clear immigration at Incheon\. The separate 30\-day Tourist/Transit B\-2 entry scheme and its excluded\-country list do not govern this airside result\. No numeric airside layover maximum is stated on the cited C\-3\-10 page\. | Ordinary Chinese passport holders may connect internationally at Seoul Incheon without a visa if they do not clear Korean immigration\. The separate 30\-day B\-2 transit\-entry scheme does not govern this connection\. | No K\-ETA applies to this connection without immigration clearance\. | no | All other nationalities \(excluding the aforementioned countries\) who will NOT clear through immigration at Incheon Airport may transit without visa\. |
| conditional | None | 2026\-12\-13T06:01:16\+00:00 | No visa is required if the connection can be completed within the international transit area without clearing immigration\. This covers a connection within NRT OR within HND, not an NRT–HND airport transfer\. Some airlines lack airside transfer facilities, and overnight terminal access is not guaranteed by this general rule\. If immigration clearance is needed, a Temporary Visitor visa is required unless separately visa\-exempt\. The cited current embassy FAQ states no numeric airside\-hour maximum\. | No visa if the connection is completed within the airport transit area without clearing immigration\. Some airlines lack transfer facilities and require immigration clearance; then a Temporary Visitor Visa is required\. Entering Japan even for a few hours needs a visa unless the nationality is visa\-exempt\. The source gives no airside\-hour limit and does not name NRT or HND\. | The source mentions no electronic travel authorisation for airside transit without immigration clearance\. | no | A visa is not required if you can complete the transit by staying within the transit area of the airport without clearing immigration\. |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| airside\_transit\_visa\_required | text |
| changed\_at | text |
| checked\_at | text |
| conditions\_exemptions | text |
| current\_conditions\_exemptions | text |
| electronic\_authorisation\_notes | text |
| esta\_or\_eta\_required | text |
| evidence\_excerpt | text |
| exempt\_with\_residence\_permit | text |
| exempt\_with\_valid\_canada\_visa | text |
| exempt\_with\_valid\_japan\_visa | text |
| exempt\_with\_valid\_schengen\_visa | text |
| exempt\_with\_valid\_uk\_visa | text |
| exempt\_with\_valid\_us\_visa | text |
| exemption\_notes | text |
| hub\_airports | text |
| live\_evidence | jsonb |
| max\_transit\_hours | text |
| new\_value | jsonb |
| old\_value | jsonb |
| passport\_nationality | text |
| residence\_permit\_issuing\_countries | jsonb |
| source | text |
| source\_check\_complete | boolean |
| source\_checks | jsonb |
| source\_content\_hashes | jsonb |
| source\_last\_updated | text |
| source\_url | text |
| supporting\_source\_urls | text |
| transit\_country | text |
| unresolved\_reason | text |
| verification\_status | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["previous"]
  n1["saved"]
  n2["plan#95;sources"]
  n3["read#95;official#95;sources"]
  n4["group#95;evidence"]
  n5["derive#95;current#95;rules"]
  n6["compare#95;changes"]
  n7["main"]
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n6 --> n7
  n0 --> n2
  n1 --> n2
  n0 --> n2
  n1 --> n2
  n0 --> n6
```

- **previous**: The last published rules for exact run\-to\-run comparison\.
- **saved**: The complete airport and passport panel and its official reference URLs\.
- **plan\_sources**: Enumerate every official primary and supporting source for the complete passport and airport panel\.
- **read\_official\_sources**: Fetch every unique official source live, retaining the text and content fingerprint for this run\.
- **group\_evidence**: Match fresh official evidence to each country and preserve all original passport combinations\.
- **derive\_current\_rules**: Re\-derive each passport rule from the live official evidence, with separate electronic authorisation and exemption fields\.
- **compare\_changes**: Compare the newly checked rules and source fingerprints with the previous publication, without treating check timestamps as rule changes\.
- **main**: Daily official\-source transit rule checks with electronic authorisations, document exemptions, evidence and changes\.

## Version history

- 2026-11-16T10:36:00.091740Z: v1: Publish the saved transit visa rules sample with a neutral overview\.
- 2026-11-25T21:32:54.676249Z: v2: Corrected U\.S\. transit requirements and added separate columns for documented visa and residence permit exemptions\. Changed rows now show the previous and new values, the source and when the change was detected\.
- 2026-11-26T09:03:43.030950Z: v3: Replaced snapshot\-only refreshes with live official\-source checks\. Added consistent visa statuses, correct VWP/ESTA handling, electronic authorisation flags and non\-circular exemptions, with quoted evidence and changes against the previous run\.

## Recorded repairs

- 2026-12-01T06:29:19.952343Z: no change
- 2026-12-01T06:29:35.845163Z: temporary blocker
- 2026-12-02T06:30:34.389364Z: no change
- 2026-12-02T06:30:52.917624Z: repaired
- 2026-12-02T06:51:59.761598Z: repaired

[Get the full dataset for free](https://www.jsonify.com/datasets/airside-transit-visa-rules-sample-d375a83266c3?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
