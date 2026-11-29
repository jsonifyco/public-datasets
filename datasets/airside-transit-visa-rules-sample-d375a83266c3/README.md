# Airside Transit Visa Rules

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Information on transit visa rules, electronic travel authorisations and document exemptions for airport and passport combinations\.

[Get the full dataset for free](https://www.jsonify.com/datasets/airside-transit-visa-rules-sample-d375a83266c3?action=get) — CSV or JSON · Email required

- Refresh: daily
- Active pipeline version: 3
- Last published: 2026-11-29T06:02:06.257909Z

## The brief

> I need this data: Information on transit visa rules, electronic travel authorisations and document exemptions for airport and passport combinations\.

Summary from the public dataset description.

## Airside transit visa rules sample / main

205 total rows · 50 sampled · Output revision 6
Published: 2026-11-29T06:02:06.257909Z · Producing pipeline version: 3

[CSV sample](outputs/b9cd40da5261/main-0d6e4079e367/sample.csv) · [JSON sample](outputs/b9cd40da5261/main-0d6e4079e367/sample.json) · [Schema](outputs/b9cd40da5261/main-0d6e4079e367/schema.json)

| airside\_transit\_visa\_required | changed\_at | checked\_at | conditions\_exemptions | current\_conditions\_exemptions | electronic\_authorisation\_notes | esta\_or\_eta\_required | evidence\_excerpt |
| --- | --- | --- | --- | --- | --- | --- | --- |
| not required | None | 2026\-11\-29T06:01:52\+00:00 | Remain within the Changi international transit area without clearing arrival immigration\. ICA states there are no specific transit requirements; Singapore MFA explicitly says foreigners remaining in Changi’s transit area do not require visas\. Collecting boarding passes or baggage and checking in again through arrival immigration means entry requirements apply instead\. Confirm airline transfer facilities and fulfil destination\-country requirements\. The 96\-hour Visa Free Transit Facility concerns eligible entry into Singapore, not a universal airside\-hour limit\. | No visa is needed when connecting internationally within Changi’s transit area \(Terminals 1–4\) without clearing Singapore arrival immigration\. Confirm with the airline that the transfer can stay airside\. If you must clear immigration to collect a boarding pass or baggage and check in again, Singapore entry and public health requirements apply\. Check the destination’s requirements separately\. | No electronic travel authorisation is needed for this airside connection\. | no | There are no specific requirements to transit through Singapore\. |
| not required | None | 2026\-11\-29T06:01:13\+00:00 | Incheon Airport international airside connection without Korean immigration clearance\. Korean embassy C\-3\-10 guidance explicitly permits all nationalities other than ordinary passports of Egypt, Sudan, Syria and Yemen to transit without a visa if they will not clear immigration at Incheon\. The separate 30\-day Tourist/Transit B\-2 entry scheme and its excluded\-country list do not govern this airside result\. No numeric airside layover maximum is stated on the cited C\-3\-10 page\. | Ordinary Turkish passport holders may connect internationally at Seoul Incheon without a visa if they do not clear Korean immigration\. The separate 30\-day B\-2 transit\-entry scheme does not govern this connection\. | No K\-ETA applies to this connection without immigration clearance\. | no | All other nationalities \(excluding the aforementioned countries\) who will NOT clear through immigration at Incheon Airport may transit without visa\. |
| required | None | 2026\-11\-29T06:01:46\+00:00 | Transit C visa normally required for immediate and continuous transit\. A valid visitor B visa may be used for transit instead, subject to eligibility\. None of the six sampled passport nationalities appears on the retrieved Visa Waiver Program country list\. Do not interpret remaining inside the airport as a visa exemption\. Permanent\-resident, dual\-national and other immigration statuses are outside this ordinary\-passport sample\. No numeric layover maximum is stated in the cited transit guidance\. | Nigeria is not on the U\.S\. Visa Waiver Program list\. At JFK and ATL, immediate and continuous transit requires a C part oftuvisa or a suitable valid U\.S\. visitor \(B\) visa\. Staying in the airport does not waive the visa requirement\. A transit itinerary must be prearranged, with no unreasonable layover\. | ESTA is not available on this passport under the Visa Waiver Program\. | no | If you already have a valid visitor \(B\) visa, you may be able to use it to transit the United States\. |
| required | None | 2026\-11\-29T06:01:20\+00:00 | Single German airport, remain in its international transit area, onward destination outside Schengen\. Entering Schengen or a connection within Schengen requires separate entry eligibility\. Category A airport transit visa normally required\. Exemptions include valid EU/Schengen visas or national residence permits; specified residence permits from Andorra, Japan, Canada, San Marino or USA; valid EEA, Japanese, Canadian or US visas\. Check exact permit eligibility with the official source\. | Category A normally required for airside transit at Frankfurt or Munich\. Exemptions include valid Schengen uniform or member\-state long\-stay visas, qualifying EU/EEA and Dutch Caribbean visas, and qualifying residence permits\. Article 3\(5\) also exempts qualifying EU citizens’ family members, diplomatic passport holders and eligible flight crew\. An airport transit visa does not permit Schengen entry; baggage reclaim requiring border control or a Schengen onward flight requires separate entry eligibility\. | No electronic travel authorisation applies to this airside connection\. | no | The vast majority of foreign travellers benefit from the “transit privilege”\. |
| not required | None | 2026\-11\-29T06:01:13\+00:00 | Incheon Airport international airside connection without Korean immigration clearance\. Korean embassy C\-3\-10 guidance explicitly permits all nationalities other than ordinary passports of Egypt, Sudan, Syria and Yemen to transit without a visa if they will not clear immigration at Incheon\. The separate 30\-day Tourist/Transit B\-2 entry scheme and its excluded\-country list do not govern this airside result\. No numeric airside layover maximum is stated on the cited C\-3\-10 page\. | Ordinary Philippine passport holders may connect internationally at Seoul Incheon without a visa if they do not clear Korean immigration\. The separate 30\-day B\-2 transit\-entry scheme does not govern this connection\. | No K\-ETA applies to this connection without immigration clearance\. | no | All other nationalities \(excluding the aforementioned countries\) who will NOT clear through immigration at Incheon Airport may transit without visa\. |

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
| new\_value | text |
| old\_value | text |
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

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/airside-transit-visa-rules-sample-d375a83266c3?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
