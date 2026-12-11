# Airside Transit Visa Rules

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Information on transit visa rules, electronic travel authorisations and document exemptions for airport and passport combinations\.

[Get the full dataset for free](https://www.jsonify.com/datasets/airside-transit-visa-rules-sample-d375a83266c3?action=get) — CSV or JSON · Email required

- Refresh: daily
- Active pipeline version: 3
- Last published: 2026-12-11T06:16:33.197761Z

## The brief

> I need this data: Information on transit visa rules, electronic travel authorisations and document exemptions for airport and passport combinations\.

Summary from the public dataset description.

## Airside transit visa rules sample / main

205 total rows · 50 sampled · Output revision 17
Published: 2026-12-11T06:16:33.197761Z · Producing pipeline version: 3

[CSV sample](outputs/b9cd40da5261/main-0d6e4079e367/sample.csv) · [JSON sample](outputs/b9cd40da5261/main-0d6e4079e367/sample.json) · [Schema](outputs/b9cd40da5261/main-0d6e4079e367/schema.json)

| airside\_transit\_visa\_required | changed\_at | checked\_at | conditions\_exemptions | current\_conditions\_exemptions | electronic\_authorisation\_notes | esta\_or\_eta\_required | evidence\_excerpt |
| --- | --- | --- | --- | --- | --- | --- | --- |
| not required | None | 2026\-12\-11T06:01:37\+00:00 | MFA FAQ states no transit visa is required if the traveller does not leave the airport transit lounge\. Leaving the lounge/entering Türkiye requires separate entry eligibility\. Result concerns the general international\-lounge transit rule; no numerical transit\-hour maximum is stated\. | No transit visa is needed if the traveller stays in the IST international transit lounge and does not clear Turkish immigration\. Leaving the lounge requires a Turkish visa application and separate entry eligibility\. The source states no numeric airside time limit\. | The source mentions no entry\-only electronic authorisation for lounge\-only transit\. | no | If you will not leave the transit lounge at the airport you are not required to have transit visa\. |
| None | 2026\-12\-11T06:01:28\+00:00 | 2026\-12\-11T06:01:28\+00:00 | Remain within the Changi international transit area without clearing arrival immigration\. ICA states there are no specific transit requirements; Singapore MFA explicitly says foreigners remaining in Changi’s transit area do not require visas\. Collecting boarding passes or baggage and checking in again through arrival immigration means entry requirements apply instead\. Confirm airline transfer facilities and fulfil destination\-country requirements\. The 96\-hour Visa Free Transit Facility concerns eligible entry into Singapore, not a universal airside\-hour limit\. | Applies only while staying in the Changi transit area \(T1\-T4\) without clearing Singapore immigration\. Clearing arrival immigration, for example to collect a boarding pass or baggage for a low\-cost carrier, makes entry requirements apply instead\. Check the airline's transfer facilities and the destination's rules\. The sources set no airside hour limit\. | The sources impose no electronic authorisation for airside transit\. Entry requirements apply only to travellers who clear immigration\. | unknown | There are no specific requirements to transit through Singapore\. |
| not required | None | 2026\-12\-11T06:00:43\+00:00 | Qatar CAA AIP GEN 1\.3 paragraph 2\.2\.1 states no visa is required for passengers arriving/departing on the same through flight or transferring to another flight at the same airport\. Sample is international airside transfer at DOH; entering Qatar is governed separately by paragraph 2\.1\.1 and is outside this result\. No numeric transit\-hour maximum is stated\. The cited issue is effective 1 October 2026; that is an effective date, not a page last\-updated date\. | No visa is required for an international airside connection at Doha Hamad \(DOH\), whether on the same through flight or transferring to another flight at DOH\. Entry into Qatar is governed separately\. | No electronic authorisation is required for this airside connection\. | no | No documents or visa are required for passengers arriving and departing on the same through flight, or transferring to another flight at the same airport\. |
| not required | 2026\-12\-11T06:00:53\+00:00 | 2026\-12\-11T06:00:53\+00:00 | Ordinary passport; non\-Schengen arrival and onward destination outside Schengen; remain within the international transit area\. Nationality is absent from both the EU common ATV list and the country\-specific additional ATV list\. No airport transit visa is required for this airside scenario\. Entering Schengen, an airport change or a domestic/Schengen connection requires separate entry eligibility\. If the airport closes overnight during the connection, French guidance requires a valid short\-stay Schengen visa where applicable\. | Ordinary passport, airside connection in the CDG international zone between non\-Schengen points: no ATV required\. The United Kingdom is absent from the France\-Visas ATV list, Annex 7B and the EU common list in Annex IV\. Separate Schengen entry eligibility applies if entering Schengen, changing airports or making a Schengen connection\. Overnight airport closure requires a valid short\-stay Schengen visa where applicable\. | No entry\-only electronic authorisation \(e\.g\. ETIAS\) applies to airside transit\. | no |  |
| None | None | 2026\-12\-11T06:01:13\+00:00 | Visa\-required nationality\. A transit visa is normally required for international air transit of 48 hours or less when there is no valid Canadian visitor visa and no eTA eligibility\. Over 48 hours requires a visitor visa\. US lawful permanent residents can transit without a Canadian visa with required documents\.  | Supplied pages say a transit visa is needed by travellers from a visa\-required country \(international connection, 48 hours or less, no valid visitor visa, not eTA\-eligible\)\. They do not list Pakistan as visa\-required, so the nationality is not resolved\. Pakistan is not on the eTA\-eligible visa\-required list\. US lawful permanent residents can transit without a visa\. | Pakistan is not on the eTA\-eligible visa\-required list\. The supplied pages do not show Pakistan's visa or eTA category\. | unknown | your transit through Canada will last 48 hours or less; you don’t have a valid visitor visa; you’re not eligible for an eTA\. |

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
