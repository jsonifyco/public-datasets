# Airside Transit Visa Rules

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Information on transit visa rules, electronic travel authorisations and document exemptions for airport and passport combinations\.

[Get the full dataset for free](https://www.jsonify.com/datasets/airside-transit-visa-rules-sample-d375a83266c3?action=get) — CSV or JSON · Email required

- Refresh: daily
- Active pipeline version: 3
- Last published: 2026-12-02T06:51:29.230012Z

## The brief

> I need this data: Information on transit visa rules, electronic travel authorisations and document exemptions for airport and passport combinations\.

Summary from the public dataset description.

## Airside transit visa rules sample / main

205 total rows · 50 sampled · Output revision 8
Published: 2026-12-02T06:51:29.230012Z · Producing pipeline version: 3

[CSV sample](outputs/b9cd40da5261/main-0d6e4079e367/sample.csv) · [JSON sample](outputs/b9cd40da5261/main-0d6e4079e367/sample.json) · [Schema](outputs/b9cd40da5261/main-0d6e4079e367/schema.json)

| airside\_transit\_visa\_required | changed\_at | checked\_at | conditions\_exemptions | current\_conditions\_exemptions | electronic\_authorisation\_notes | esta\_or\_eta\_required | evidence\_excerpt |
| --- | --- | --- | --- | --- | --- | --- | --- |
| not required | None | 2026\-12\-02T06:30:56\+00:00 | Ordinary passport; non\-Schengen arrival and onward destination outside Schengen; remain within the international transit area\. Nationality is absent from both the EU common ATV list and the country\-specific additional ATV list\. No airport transit visa is required for this airside scenario\. Entering Schengen, an airport change or a domestic/Schengen connection requires separate entry eligibility\. If the airport closes overnight during the connection, French guidance requires a valid short\-stay Schengen visa where applicable\. | Ordinary Egyptian passports are not on the common list and have no French requirement in the national table; the separate rule for Palestinian refugee travel documents does not apply\. No ATV is needed at CDG if both flights are non\-Schengen and the passenger stays in the international zone\. An onward Schengen flight, airport change, landside baggage reclaim or overnight airport closure requires separate entry eligibility, including a short\-stay Schengen visa where applicable\. | No electronic authorisation applies while remaining airside\. | no |  |
| None | None | 2026\-12\-02T06:31:43\+00:00 | Could not verify the DXB airside visa requirement from a live official source that explicitly covers Dubai\. GDRFA confirms 48/96\-hour visas for entering the UAE as a visitor, but this is not an airside rule\. The retrieved GCAA AIP expressly exempts same\-airport transit in its Abu Dhabi section; its Dubai section does not state an equivalent transit\-passenger rule\. Do not generalise Abu Dhabi’s clause to Dubai, or use 48/96\-hour entry\-visa durations as a visa\-free airside limit\. | The 48/96\-hour transit visa is for entry as a visitor; it does not establish the DXB airside rule or time limit\. | No supplied text resolves electronic authorisation for DXB airside transit\. | unknown | This service enables the issuance of a transit visa, allowing a foreign national transiting through the country's airports to enter the country as a visitor and remain for a period not exceeding 48/96 hours |
| required | 2026\-12\-02T06:31:32\+00:00 | 2026\-12\-02T06:31:32\+00:00 | Ordinary passport; non\-Schengen arrival and onward destination outside Schengen; remain within the international transit area\. Category A airport transit visa normally required unless a published document/status exemption applies\. Common exemptions include a valid Schengen uniform visa, national long\-stay visa or residence permit; qualifying residence permits from EU non\-participating states, the Dutch Caribbean, or listed permits from Andorra, Canada, Japan, San Marino or the US; qualifying visas for EU non\-participating states, Canada, Japan, the US or Dutch Caribbean \(including specified used\-visa return journeys\); qualifying EU\-citizen family members, diplomatic passports and qualifying ICAO flight crew\. Article 3\(5\) and national guidance govern exact document eligibility\. An ATV does not authorise Schengen entry\. Baggage reclaim or a connection that crosses the border requires separate Schengen entry eligibility\. German mission guidance lists valid EU/Schengen or EEA visas and qualifying Canadian, Japanese or US visas/residence documents among the exemptions\. | Category A normally required for airside transit at Frankfurt\. Exemptions include valid Schengen uniform or member\-state long\-stay visas, qualifying EU/EEA and Dutch Caribbean visas, and valid qualifying residence permits, including from EU states not fully applying the Visa Code or Schengen acquis\. Article 3\(5\) also exempts qualifying EU citizens’ family members, diplomatic passport holders and eligible flight crew\. An airport transit visa does not permit Schengen entry; baggage reclaim requiring border control or a Schengen onward flight requires separate entry eligibility\. | No electronic travel authorisation applies to this airside connection\. | no | \[Annex 7A\] BANGLADESH; NIGERIA; PAKISTAN\. |
| required | 2026\-12\-02T06:31:32\+00:00 | 2026\-12\-02T06:31:32\+00:00 | Single German airport, remain in its international transit area, onward destination outside Schengen\. Entering Schengen or a connection within Schengen requires separate entry eligibility\. Category A airport transit visa normally required\. Exemptions include valid EU/Schengen visas or national residence permits; specified residence permits from Andorra, Japan, Canada, San Marino or USA; valid EEA, Japanese, Canadian or US visas\. Check exact permit eligibility with the official source\. | Category A normally required for airside transit at Frankfurt or Munich\. Exemptions include valid Schengen uniform or member\-state long\-stay visas, qualifying EU/EEA and Dutch Caribbean visas, and qualifying residence permits\. Article 3\(5\) also exempts qualifying EU citizens’ family members, diplomatic passport holders and eligible flight crew\. An airport transit visa does not permit Schengen entry; baggage reclaim requiring border control or a Schengen onward flight requires separate entry eligibility\. | No electronic travel authorisation applies to this airside connection\. | no | The vast majority of foreign travellers benefit from the “transit privilege”\. |
| not required | None | 2026\-12\-02T06:31:49\+00:00 | Direct transit by air without leaving the airport transit area\. The official table does not impose an airside visa requirement for this ordinary passport\. Entering Hong Kong is a separate question\.  | No visa for direct air transit at HKG without leaving the airport transit area\. If entering Hong Kong, the separate visa\-free visit allowance is up to 90 days\. | No electronic authorisation applies to this direct airside connection\. | no | 62\. \| EGYPT \| 90 Days \| \- |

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
