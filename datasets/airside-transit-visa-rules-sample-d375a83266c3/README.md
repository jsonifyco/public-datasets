# Airside Transit Visa Rules

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Information on transit visa rules, electronic travel authorisations and document exemptions for airport and passport combinations\.

[Get the full dataset for free](https://www.jsonify.com/datasets/airside-transit-visa-rules-sample-d375a83266c3?action=get) — CSV or JSON · Email required

- Refresh: daily
- Active pipeline version: 3
- Last published: 2026-12-15T06:15:57.770433Z

## The brief

> I need this data: Information on transit visa rules, electronic travel authorisations and document exemptions for airport and passport combinations\.

Summary from the public dataset description.

## Airside transit visa rules sample / main

205 total rows · 50 sampled · Output revision 21
Published: 2026-12-15T06:15:57.770433Z · Producing pipeline version: 3

[CSV sample](outputs/b9cd40da5261/main-0d6e4079e367/sample.csv) · [JSON sample](outputs/b9cd40da5261/main-0d6e4079e367/sample.json) · [Schema](outputs/b9cd40da5261/main-0d6e4079e367/schema.json)

| passport\_nationality | transit\_country | airside\_transit\_visa\_required | hub\_airports | conditions\_exemptions | max\_transit\_hours | source\_url | supporting\_source\_urls |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Kenya | South Korea | not required | Seoul Incheon \(ICN\) | Incheon Airport international airside connection without Korean immigration clearance\. Korean embassy C\-3\-10 guidance explicitly permits all nationalities other than ordinary passports of Egypt, Sudan, Syria and Yemen to transit without a visa if they will not clear immigration at Incheon\. The separate 30\-day Tourist/Transit B\-2 entry scheme and its excluded\-country list do not govern this airside result\. No numeric airside layover maximum is stated on the cited C\-3\-10 page\. |  | [https://overseas\.mofa\.go\.kr/sg\-en/brd/m\_2444/view\.do?seq=761494](<https://overseas.mofa.go.kr/sg-en/brd/m_2444/view.do?seq=761494>) | [https://overseas\.mofa\.go\.kr/us\-seattle\-en/brd/m\_23042/view\.do?seq=40&amp;page=1](<https://overseas.mofa.go.kr/us-seattle-en/brd/m_23042/view.do?seq=40&amp;page=1>) |
| Bangladesh | Hong Kong SAR | required | Hong Kong International \(HKG\) | Ordinary passport: a valid HKSAR visa is required even in direct airside transit\. The official nationality table’s starred remarks override the usual direct\-airside exception\. The ^/※ remark applies to all nationals except diplomatic/official passport holders; this sample is not a diplomatic/official passport\. |  | [https://www\.immd\.gov\.hk/eng/services/visas/visit\-transit/visit\-visa\-entry\-permit\.html](<https://www.immd.gov.hk/eng/services/visas/visit-transit/visit-visa-entry-permit.html>) |  |
| China | Türkiye | not required | Istanbul Airport \(IST\) | Remain within Istanbul Airport’s international transit lounge; do not clear Turkish immigration\. The general MFA FAQ says no transit visa is required without leaving the transit lounge\. Entry into Türkiye or an airport change requires separate entry eligibility\. No numeric airside limit is stated in the FAQ\. |  | [https://www\.mfa\.gov\.tr/frequently\-asked\-questions\.en\.mfa](<https://www.mfa.gov.tr/frequently-asked-questions.en.mfa>) |  |
| China | Hong Kong SAR | conditional | Hong Kong International \(HKG\) | PRC ordinary passport, travelling through Hong Kong to/from another country or territory\. ImmD states PRC passport holders may be granted seven days on each landing without a prior entry permit, provided normal immigration requirements are met, including destination entry facilities and confirmed onward booking\. This is transit, not a visit solely to Hong Kong or travel that fails the third\-country/territory itinerary test\. The seven\-day landing concession is not presented as a maximum airside layover\. |  | [https://www\.immd\.gov\.hk/eng/services/visas/overseas\-chinese\-entry\-arrangement\.html](<https://www.immd.gov.hk/eng/services/visas/overseas-chinese-entry-arrangement.html>) |  |
| Egypt | Netherlands | not required | Amsterdam Schiphol \(AMS\) | Ordinary passport; non\-Schengen arrival and onward destination outside Schengen; remain within the international transit area\. Nationality is absent from both the EU common ATV list and the country\-specific additional ATV list\. No airport transit visa is required for this airside scenario\. Entering Schengen, an airport change or a domestic/Schengen connection requires separate entry eligibility\. |  | [https://home\-affairs\.ec\.europa\.eu/policies/schengen/visa\-policy/applying\-schengen\-visa\_en](<https://home-affairs.ec.europa.eu/policies/schengen/visa-policy/applying-schengen-visa_en>) | [https://home\-affairs\.ec\.europa\.eu/document/download/b4c96db2\-f9ff\-4fba\-8106\-89a52c9c4121\_en?filename=annex\_7a\_atv\_common\_list\_en\.pdf](<https://home-affairs.ec.europa.eu/document/download/b4c96db2-f9ff-4fba-8106-89a52c9c4121_en?filename=annex_7a_atv_common_list_en.pdf>) \| [https://home\-affairs\.ec\.europa\.eu/document/download/7337515c\-60a1\-4510\-b639\-80de714f543e\_en?filename=Annex\-7B\_en\.pdf](<https://home-affairs.ec.europa.eu/document/download/7337515c-60a1-4510-b639-80de714f543e_en?filename=Annex-7B_en.pdf>) \| [https://eur\-lex\.europa\.eu/legal\-content/EN/TXT/?uri=CELEX%3A02009R0810\-20240611](<https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A02009R0810-20240611>) \| [https://www\.netherlandsworldwide\.nl/visa\-the\-netherlands/visa\-required](<https://www.netherlandsworldwide.nl/visa-the-netherlands/visa-required>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| passport\_nationality | text |
| transit\_country | text |
| airside\_transit\_visa\_required | text |
| hub\_airports | text |
| conditions\_exemptions | text |
| max\_transit\_hours | text |
| source\_url | text |
| supporting\_source\_urls | text |
| evidence\_excerpt | text |
| source\_last\_updated | text |
| checked\_at | text |
| verification\_status | text |
| changed\_at | text |
| current\_conditions\_exemptions | text |
| electronic\_authorisation\_notes | text |
| esta\_or\_eta\_required | text |
| exempt\_with\_residence\_permit | text |
| exempt\_with\_valid\_canada\_visa | text |
| exempt\_with\_valid\_japan\_visa | text |
| exempt\_with\_valid\_schengen\_visa | text |
| exempt\_with\_valid\_uk\_visa | text |
| exempt\_with\_valid\_us\_visa | text |
| exemption\_notes | text |
| live\_evidence | jsonb |
| new\_value | jsonb |
| old\_value | jsonb |
| residence\_permit\_issuing\_countries | jsonb |
| source | text |
| source\_check\_complete | boolean |
| source\_checks | jsonb |
| source\_content\_hashes | jsonb |
| unresolved\_reason | text |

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
