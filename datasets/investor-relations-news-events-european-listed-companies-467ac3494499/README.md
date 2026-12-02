# STOXX Europe 600 Investor Relations News and Events

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Investor relations news, financial calendars and company\-level coverage for the STOXX Europe 600\.

[Get the full dataset for free](https://www.jsonify.com/datasets/investor-relations-news-events-european-listed-companies-467ac3494499?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 13
- Last published: 2026-12-01T13:34:49.352454Z

## The brief

> I need this data: Investor relations news, financial calendars and company\-level coverage for the STOXX Europe 600\.

Summary from the public dataset description.

## European investor relations news and events / News

3,764 total rows · 50 sampled · Output revision 9
Published: 2026-12-01T13:34:49.352454Z · Producing pipeline version: Unknown

[CSV sample](outputs/5fe0935f4fe3/news-69752f2313b2/sample.csv) · [JSON sample](outputs/5fe0935f4fe3/news-69752f2313b2/sample.json) · [Schema](outputs/5fe0935f4fe3/news-69752f2313b2/schema.json)

| company | ticker | isin | country | headline | publication\_date | alt\_urls | item\_type |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Naturgy Energy Group | None | ES0116870314 | ES | Naturgy increases net profit by 5% in the first nine months of 2026 | 2026\-10\-29 | \["[https://www\.naturgy\.com/notas\-de\-prensa/naturgy\-mejora\-su\-beneficio\-neto\-un\-5\-en\-los\-nueve\-primeros\-meses\-de\-2026/](<https://www.naturgy.com/notas-de-prensa/naturgy-mejora-su-beneficio-neto-un-5-en-los-nueve-primeros-meses-de-2026/>)"\] | results |
| HALEON | HLN | GB00BMX86B70 | GB | Transactions in Own Shares | 2026\-11\-09 | \[\] | capital markets/financing |
| BOUYGUES | EN | FR0000120503 | FR | Appointment of Clotilde Solier as Chief Financial Officer of Bouygues Construction | 2026\-09\-03 | \[\] | management change |
| RENTOKIL INITIAL | None | None | GB | Transaction in Own Shares | None | \[\] | capital markets/financing |
| MERCEDES\-BENZ GROUP | None | None | DE | Morgan Stanley voting rights at 0\.4% incl\. voting rights through instruments at 5\.24%\. | 2026\-09\-04 | \[\] | governance/AGM |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| company | text |
| ticker | text |
| isin | text |
| country | text |
| headline | text |
| publication\_date | text |
| alt\_urls | jsonb |
| item\_type | text |
| language | text |
| article\_url | text |
| source\_ir\_page\_url | text |
| original\_language\_url | text |
| body\_text | text |
| body\_source\_url | text |
| body\_source\_type | text |
| body\_status | text |
| body\_notes | text |
| body\_language | text |
| attachments | jsonb |
| content\_hash | text |
| content\_hash\_basis | text |
| publication\_date\_raw | text |
| date\_status | text |
| date\_evidence | text |
| date\_issue | text |
| publication\_time\_raw | text |
| publication\_timezone\_raw | text |
| publication\_datetime | text |
| item\_type\_raw | text |
| content\_hash\_raw | text |
| dedup\_status | text |
| release\_companies | jsonb |

## European investor relations news and events / Events

3,464 total rows · 50 sampled · Output revision 9
Published: 2026-12-01T13:34:49.352454Z · Producing pipeline version: Unknown

[CSV sample](outputs/5fe0935f4fe3/events-8d14f6e72de8/sample.csv) · [JSON sample](outputs/5fe0935f4fe3/events-8d14f6e72de8/sample.json) · [Schema](outputs/5fe0935f4fe3/events-8d14f6e72de8/schema.json)

| company | ticker | isin | event\_name | event\_type | event\_date | event\_time | timezone |
| --- | --- | --- | --- | --- | --- | --- | --- |
| THYSSENKRUPP | None | None | GESCHÄFTSBERICHT 2025/2026 \(Oktober bis September\) | results | None | None | None |
| AVANZA BANK HLDG | None | SE0012454072 | Avanza's Annual General Meeting 2026 | AGM | None | None | None |
| BKW | BKW | CH0130293662 | Annual General Meeting | AGM | 2027\-05\-04 | None | None |
| HOLMEN B | None | None | Annual General Meeting 2026 | AGM | None | None | None |
| INTERCONTINENTAL HOTELS GRP | IHG | GB00BHJYC057 | Q3 Trading Update | results | 2026\-10\-22 | None | None |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| company | text |
| ticker | text |
| isin | text |
| event\_name | text |
| event\_type | text |
| event\_date | text |
| event\_time | text |
| timezone | text |
| webcast\_url | text |
| source\_url | text |
| event\_date\_raw | text |
| date\_status | text |
| date\_evidence | text |
| date\_issue | text |
| event\_time\_raw | text |
| timezone\_raw | text |

## European investor relations coverage / Coverage

600 total rows · 50 sampled · Output revision 8
Published: 2026-12-01T13:33:11.514794Z · Producing pipeline version: Unknown

[CSV sample](outputs/6bd88740f6ce/coverage-523487a5de21/sample.csv) · [JSON sample](outputs/6bd88740f6ce/coverage-523487a5de21/sample.json) · [Schema](outputs/6bd88740f6ce/coverage-523487a5de21/schema.json)

| company | ticker | isin | country | ir\_url | news\_rows | event\_rows | platforms |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ORANGE | ORA | FR0000133308 | FR | [https://www\.orange\.com/en/finance/financial\-and\-extra\-financial\-information](<https://www.orange.com/en/finance/financial-and-extra-financial-information>) | 3 | 3 | \["custom HTML"\] |
| ENTAIN | None | None | GB | [https://www\.entaingroup\.com/investor\-relations/](<https://www.entaingroup.com/investor-relations/>) | 3 | 2 | \["custom HTML"\] |
| MERCK | None | None | DE | [https://www\.emdgroup\.com/en/investors\.html](<https://www.emdgroup.com/en/investors.html>) | 0 | 0 | \[\] |
| BENEFIT SYSTEMS | None | None | PL | [https://www\.benefitsystems\.pl/en/for\-investor](<https://www.benefitsystems.pl/en/for-investor>) | 10 | 1 | \["custom HTML"\] |
| HENNES &amp; MAURITZ B | None | None | SE | [https://hmgroup\.com/investors/](<https://hmgroup.com/investors/>) | 1 | 7 | \["WordPress"\] |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| company | text |
| ticker | text |
| isin | text |
| country | text |
| ir\_url | text |
| news\_rows | integer |
| event\_rows | integer |
| platforms | jsonb |
| pages\_read | integer |
| status | text |
| failure\_reasons | jsonb |
| membership\_date | text |
| status\_reason | text |
| source\_access\_paths | jsonb |
| source\_access\_status | text |
| replaced\_sources | jsonb |
| blocked\_sources | jsonb |

## STOXX Europe 600 constituent directory / main

600 total rows · 50 sampled · Output revision 9
Published: 2026-12-01T13:33:11.856065Z · Producing pipeline version: Unknown

[CSV sample](outputs/d11f632f0c73/main-0d6e4079e367/sample.csv) · [JSON sample](outputs/d11f632f0c73/main-0d6e4079e367/sample.json) · [Schema](outputs/d11f632f0c73/main-0d6e4079e367/schema.json)

| company | country | discovery\_evidence\_at | discovery\_status | events\_stale | events\_urls | events\_verified\_at | identity\_source\_url |
| --- | --- | --- | --- | --- | --- | --- | --- |
| AVOLTA | CH | 2026\-11\-02 | Verified | False | \["[https://www\.avoltaworld\.com/en/investors/investor\-relations\-agenda](<https://www.avoltaworld.com/en/investors/investor-relations-agenda>)", "[https://www\.avoltaworld\.com/en/3Q2026](<https://www.avoltaworld.com/en/3Q2026>)", "[https://www\.avoltaworld\.com/en/AGM2026](<https://www.avoltaworld.com/en/AGM2026>)", "[https://www\.avoltaworld\.com/en/investors](<https://www.avoltaworld.com/en/investors>)"\] | 2026\-11\-22 | [https://www\.six\-group\.com/sheldon/equity\_issuers/v1/equity\_issuers\.csv](<https://www.six-group.com/sheldon/equity_issuers/v1/equity_issuers.csv>) |
| KBC ANCORA | BE | 2026\-11\-02 | Verified | False | \["[https://www\.kbcancora\.be/en/kalender/2026/20260929\_jaarverslag\_beschikbaar](<https://www.kbcancora.be/en/kalender/2026/20260929_jaarverslag_beschikbaar>)", "[https://www\.kbcancora\.be/en/kalender/2026/20261030\_algemene\_vergadering](<https://www.kbcancora.be/en/kalender/2026/20261030_algemene_vergadering>)", "[https://www\.kbcancora\.be/en/kalender/2027/20270129\_halfjaarlijks\_financieel\_verslag](<https://www.kbcancora.be/en/kalender/2027/20270129_halfjaarlijks_financieel_verslag>)", "[https://www\.kbcancora\.be/en/kalender/2027/20270827\_jaarlijks\_communique](<https://www.kbcancora.be/en/kalender/2027/20270827_jaarlijks_communique>)", "[https://www\.kbcancora\.be/en/](<https://www.kbcancora.be/en/>)"\] | 2026\-11\-23 | [https://registers\.esma\.europa\.eu/solr/esma\_registers\_firds/select?q=lei%3A549300I4XZ0RR3ZOSZ55\+AND\+gnr\_cfi\_code%3AES%2A\+AND\+mic%3AXBRU\+AND\+latest\_received\_flag%3A1&amp;rows=10&amp;start=0&amp;wt=json](<https://registers.esma.europa.eu/solr/esma_registers_firds/select?q=lei%3A549300I4XZ0RR3ZOSZ55+AND+gnr_cfi_code%3AES%2A+AND+mic%3AXBRU+AND+latest_received_flag%3A1&amp;rows=10&amp;start=0&amp;wt=json>) |
| LPP | PL | 2026\-11\-02 | Issuer legal name and LEI could not be confirmed by GLEIF; Constituent ISIN not confirmed; Issuer LEI not cross\-verified | False | \["[https://www\.lpp\.com/en/investor\-relations/calendar](<https://www.lpp.com/en/investor-relations/calendar>)", "[https://www\.lpp\.com/en/investor\-relations/materials\-for\-investors/video\-materials/](<https://www.lpp.com/en/investor-relations/materials-for-investors/video-materials/>)", "[https://www\.lpp\.com/en/investor\-relations/](<https://www.lpp.com/en/investor-relations/>)"\] | 2026\-11\-22 | None |
| PIRELLI &amp; C\. S\.P\.A\. | IT | 2026\-11\-02 | Official IR URL not resolved; Verified | True | \["[https://corporate\.pirelli\.com/corporate/en\-ww/investors/events](<https://corporate.pirelli.com/corporate/en-ww/investors/events>)"\] | None | [https://registers\.esma\.europa\.eu/solr/esma\_registers\_firds/select?q=lei%3A815600A0C9AFC1F2A709\+AND\+gnr\_cfi\_code%3AES%2A\+AND\+latest\_received\_flag%3A1&amp;rows=150&amp;wt=json](<https://registers.esma.europa.eu/solr/esma_registers_firds/select?q=lei%3A815600A0C9AFC1F2A709+AND+gnr_cfi_code%3AES%2A+AND+latest_received_flag%3A1&amp;rows=150&amp;wt=json>) |
| QUILTER | GB | 2026\-11\-02 | Verified | False | \["[https://plc\.quilter\.com/investor\-relations/financial\-calendar/](<https://plc.quilter.com/investor-relations/financial-calendar/>)", "[https://plc\.quilter\.com/investor\-relations/](<https://plc.quilter.com/investor-relations/>)"\] | 2026\-11\-23 | [https://data\.fca\.org\.uk/artefacts/FIRDS/FULINS\_E\_20261128\_01of01\.zip](<https://data.fca.org.uk/artefacts/FIRDS/FULINS_E_20261128_01of01.zip>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| company | text |
| country | text |
| discovery\_evidence\_at | text |
| discovery\_status | text |
| events\_stale | boolean |
| events\_urls | jsonb |
| events\_verified\_at | text |
| identity\_source\_url | text |
| identity\_verified\_at | text |
| ir\_url | text |
| isin | text |
| isin\_source\_url | text |
| membership\_date | text |
| membership\_source\_url | text |
| news\_stale | boolean |
| news\_urls | jsonb |
| news\_verified\_at | text |
| ric | text |
| ticker | text |
| ticker\_source\_url | text |
| isin\_source\_date | text |
| lei | text |
| lei\_source\_url | text |
| verified\_at | text |
| identifier\_status | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["previous#95;coverage"]
  n1["previous#95;events"]
  n2["previous#95;news"]
  n3["recovered#95;discovery"]
  n4["constituents"]
  n5["refresh#95;membership"]
  n6["discover#95;ir"]
  n7["directory#95;ready"]
  n8["collect#95;listings"]
  n9["group#95;issuer#95;details"]
  n10["verify#95;items"]
  n11["deduplicate#95;report"]
  n12["group#95;issuer#95;dates"]
  n13["normalize#95;dates#95;categories"]
  n14["reconcile#95;quality"]
  n15["tables"]
  n16["News"]
  n17["Events"]
  n18["main"]
  n19["Coverage"]
  n5 --> n6
  n6 --> n7
  n7 --> n8
  n8 --> n9
  n9 --> n10
  n10 --> n11
  n11 --> n12
  n12 --> n13
  n13 --> n14
  n14 --> n15
  n15 --> n18
  n0 --> n5
  n1 --> n5
  n2 --> n5
  n3 --> n5
  n4 --> n5
  n15 --> n19
  n15 --> n17
  n15 --> n16
  n4 --> n5
  n0 --> n5
  n3 --> n5
  n0 --> n11
  n1 --> n11
  n2 --> n11
```

- **previous\_coverage**: Prior per\-company collection facts used for targeted repairs\.
- **previous\_events**: Previously published events retained during targeted repairs\.
- **previous\_news**: Previously published news retained during targeted repairs\.
- **recovered\_discovery**: Exact partial saved issuer discovery from the stopped collection\. Used only to fill verified company facts, never as the membership universe\.
- **constituents**: STOXX Europe 600 company directory\. Membership is refreshed from the latest public STOXX snapshot; verified IR links are reused\.
- **refresh\_membership**: Validate the saved official membership when requested; otherwise read the latest official STOXX list\.
- **discover\_ir**: Verify official company IR pages, share identifiers, financial news and calendar links using public sources\.
- **directory\_ready**: Finish the company directory before collecting news and events, retaining every unresolved company for the coverage report\.
- **collect\_listings**: Read official IR news and financial calendar pages using shared layout extractors, following relevant pagination and recording failures\.
- **group\_issuer\_details**: Keep related article and event detail requests together so a denial stops later requests to the same site\.
- **verify\_items**: Check article and event details one company at a time per worker, stopping requests to a denied site\.
- **deduplicate\_report**: Keep English translations, reconcile the date window, and produce company\-level coverage and failure reasons\.
- **group\_issuer\_dates**: Keep prior and newly collected dates together by company and carry forward blocked websites\.
- **normalize\_dates\_categories**: Normalize stated dates and categories without making further requests to a website that denied access\.
- **reconcile\_quality**: Combine exact duplicate releases, retain alternative URLs, and calculate coverage statuses from the final records\.
- **tables**: Separate the News and Events workbook from the company input directory and collection coverage report\.
- **News**: Investor and corporate news within the requested lookback window\.
- **Events**: Upcoming financial events and events within the requested lookback window\.
- **main**: STOXX Europe 600 constituent directory used as the collection input\.
- **Coverage**: One row per constituent with collection counts, observed platforms and failure reasons\.

## Version history

- 2026-11-21T16:26:48.492181Z: v1: Added the European IR collection with a refreshed constituent directory, official news and events, language reconciliation, and transparent company coverage\.
- 2026-11-21T23:00:59.773567Z: v2: Reuses healthy saved company discovery and repairs missing or stale fields selectively\. News includes cleaned release text, PDF attachments, source and language provenance, completeness notes and formatting\-stable content hashes\.
- 2026-11-22T14:41:33.484879Z: v3: Reduced memory use when reading large PDFs while retaining complete release text, formatting and edit detection\. Temporary page details are released as collection proceeds\.
- 2026-11-23T09:54:31.416824Z: v4: Stopped the Novartis release archive from expanding the events search and added a date cutoff for verified newest\-first release pages\. The company list can still refresh when its download links load separately\.
- 2026-11-23T20:20:28.673184Z: v5: ASM’s investor calendar now stays in the events search and stops when its event cards repeat or Next is disabled\. Distinct archive pages and upcoming events are still collected\.
- 2026-11-23T21:46:41.965200Z: v6: Stops repeated archive crawls and verifies complete release text against the actual announcement, including a linked full PDF when the HTML is only a summary\.
- 2026-11-24T04:20:23.812263Z: v7: Stopped Getlink’s repeated archive traversal and recovered full release PDFs with standard disclaimer text removed\.
- 2026-11-25T00:52:42.492793Z: v8: Separate publication dates from dates announced in releases, normalize source\-stated times, improve categories and issuer coverage, and keep alternate links for verified duplicates\.
- 2026-11-25T11:31:48.608607Z: v9: Handle malformed news classification replies and classify share repurchase programs as financing\.
- 2026-11-25T13:25:44.853565Z: v10: Verify TotalEnergies event dates from the official calendar and refresh unresolved\-date coverage counts\.
- 2026-11-25T17:03:38.195243Z: v11: Recover Ferrari’s featured and historical financial calendar events from its official corporate site\.
- 2026-11-25T17:07:23.233990Z: v12: Keep binary financial downloads as attachments and exclude a cultural talk from financial events\.
- 2026-11-28T14:29:05.112347Z: v13: Use Coverage to pick up both missing identifiers and saved identifiers still awaiting an official recheck\. Preserve the related release and event fixes\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/investor-relations-news-events-european-listed-companies-467ac3494499?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
