# Airside Transit Visa Rules

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Information on transit visa rules, electronic travel authorisations and document exemptions for airport and passport combinations\.

[Get the full dataset for free](https://www.jsonify.com/datasets/airside-transit-visa-rules-sample-d375a83266c3?action=get) — CSV or JSON · Email required

- Refresh: daily
- Active pipeline version: 3
- Last published: 2026-12-12T06:16:44.523886Z

## The brief

> I need this data: Information on transit visa rules, electronic travel authorisations and document exemptions for airport and passport combinations\.

Summary from the public dataset description.

## Airside transit visa rules sample / main

205 total rows · 50 sampled · Output revision 18
Published: 2026-12-12T06:16:44.523886Z · Producing pipeline version: 3

[CSV sample](outputs/b9cd40da5261/main-0d6e4079e367/sample.csv) · [JSON sample](outputs/b9cd40da5261/main-0d6e4079e367/sample.json) · [Schema](outputs/b9cd40da5261/main-0d6e4079e367/schema.json)

| airside\_transit\_visa\_required | changed\_at | checked\_at | conditions\_exemptions | current\_conditions\_exemptions | electronic\_authorisation\_notes | esta\_or\_eta\_required | evidence\_excerpt |
| --- | --- | --- | --- | --- | --- | --- | --- |
| required | None | 2026\-12\-12T06:01:30\+00:00 | Transit C visa normally required for immediate and continuous transit through the United States; an existing valid visitor B visa may be used for transit in appropriate cases instead\. This passport nationality is not on the retrieved Visa Waiver Program list\. Airport\-only travel is not a general visa\-free exemption: the TWOV/International\-to\-International programs were suspended\. Separate US residence or citizenship is outside this ordinary\-passport baseline\. No numeric airside\-hour maximum is stated in the State Department transit guidance\. | Turkish ordinary passport holders are not on the supplied Visa Waiver Program list, so ESTA is unavailable\. They need a Transit \(C\) visa for immediate and continuous transit, or a valid visitor \(B\) visa where appropriate\. No generic airside exemption is documented; TWOV/ITI were suspended\. No numeric layover limit is stated\. | ESTA applies only to Visa Waiver Program nationals\. Türkiye is not on the supplied list, so no ESTA\-based transit is available\. | no | If you already have a valid visitor \(B\) visa, you may be able to use it to transit the United States\. |
| required | 2026\-12\-12T06:01:21\+00:00 | 2026\-12\-12T06:01:21\+00:00 | Single German airport, remain in its international transit area, onward destination outside Schengen\. Entering Schengen or a connection within Schengen requires separate entry eligibility\. Category A airport transit visa normally required\. Exemptions include valid EU/Schengen visas or national residence permits; specified residence permits from Andorra, Japan, Canada, San Marino or USA; valid EEA, Japanese, Canadian or US visas\. Check exact permit eligibility with the official source\. | Pakistan is on the German category A list and the EU common airport transit visa list\. An airport transit visa is required for the FRA/MUC international transit area unless an exemption applies: valid EU/Schengen/EEA visa or national residence permit, listed Andorra/Japan/Canada/San Marino/US residence permits, or a valid Japan/Canada/US visa\. It does not allow leaving the transit area\. Entering Schengen or a Schengen connection needs separate eligibility\. No airside hour limit is stated\. | No electronic travel authorisation is cited for airside transit\. ETIAS is entry\-only and is not applied to airside passengers\. | no | The vast majority of foreign travellers benefit from the “transit privilege”\. |
| not required | 2026\-12\-12T06:01:31\+00:00 | 2026\-12\-12T06:01:31\+00:00 | Remain within the Changi international transit area without clearing arrival immigration\. ICA states there are no specific transit requirements; Singapore MFA explicitly says foreigners remaining in Changi’s transit area do not require visas\. Collecting boarding passes or baggage and checking in again through arrival immigration means entry requirements apply instead\. Confirm airline transfer facilities and fulfil destination\-country requirements\. The 96\-hour Visa Free Transit Facility concerns eligible entry into Singapore, not a universal airside\-hour limit\. | Applies only while staying in the Changi transit area \(T1\-T4\) without clearing Singapore immigration\. Clearing arrival immigration, for example to collect a boarding pass or baggage for a low\-cost carrier, makes entry requirements apply instead\. Check the airline's transfer facilities and the destination's rules\. The sources set no airside hour limit\. | The sources impose no electronic authorisation for airside transit\. Entry requirements apply only to travellers who clear immigration\. | no | There are no specific requirements to transit through Singapore\. |
| not required | None | 2026\-12\-12T06:01:43\+00:00 | MFA FAQ states no transit visa is required if the traveller does not leave the airport transit lounge\. Leaving the lounge/entering Türkiye requires separate entry eligibility\. Result concerns the general international\-lounge transit rule; no numerical transit\-hour maximum is stated\. | No transit visa is needed if the traveller stays in the IST international transit lounge and does not clear Turkish immigration\. Leaving the lounge requires a Turkish visa application and separate entry eligibility\. The source states no numeric airside time limit\. | The source mentions no entry\-only electronic authorisation for lounge\-only transit\. | no | If you will not leave the transit lounge at the airport you are not required to have transit visa\. |
| conditional | 2026\-12\-12T06:01:23\+00:00 | 2026\-12\-12T06:01:23\+00:00 | Visa\-required nationality\. A transit visa is normally required for international air transit of 48 hours or less when there is no valid Canadian visitor visa and no eTA eligibility\. Over 48 hours requires a visitor visa\. US lawful permanent residents can transit without a Canadian visa with required documents\. An approved eTA can substitute for a visa when flying/transiting by air with an eligible passport, for a temporary stay, if a Canadian visitor visa was held within the past ten years OR a US nonimmigrant visa was valid on the eTA application date\. eTA must be approved, not merely eligible\.  | Brazil is on the eTA\-eligible visa\-required list\. A transit visa \(or visitor visa\) is needed for an international air connection unless the traveller holds an approved eTA\. The eTA needs a temporary stay, and either a Canadian visitor visa held in the past 10 years or a US nonimmigrant visa valid on the eTA application date\. Eligibility alone is not enough\. US permanent residents transit without a visa\. No Brazil TWOV applies\. | An approved eTA is needed only for the eTA alternative to a visa, and only if the Canadian visa or US nonimmigrant visa condition is met\. Whether a traveller needs it depends on individual circumstances\. | unknown | your transit through Canada will last 48 hours or less; you don’t have a valid visitor visa; you’re not eligible for an eTA\. |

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
