# STOXX Europe 600 Investor Relations News and Events

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Investor relations news, financial events, and company coverage for the STOXX Europe 600, with source and evidence details\.

[Get the full dataset for free](https://www.jsonify.com/datasets/investor-relations-news-events-european-listed-companies-467ac3494499?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 32
- Last published: 2026-12-15T03:02:35.150141Z

## The brief

> I need this data: Investor relations news, financial events, and company coverage for the STOXX Europe 600, with source and evidence details\.

Summary from the public dataset description.

## European investor relations news and events / News

9,033 total rows · 50 sampled · Output revision 29
Published: 2026-12-15T03:02:35.129316Z · Producing pipeline version: 32

[CSV sample](outputs/5fe0935f4fe3/news-69752f2313b2/sample.csv) · [JSON sample](outputs/5fe0935f4fe3/news-69752f2313b2/sample.json) · [Schema](outputs/5fe0935f4fe3/news-69752f2313b2/schema.json)

| headline | company | publication\_date | article\_url | source\_ir\_page\_url | original\_language\_url | item\_type | country |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TotalEnergies decides the distribution of a third interim dividend of €0\.90/share for fiscal year 2026, an increase of 5\.9% compared to 2025 | TOTALENERGIES | 2026\-10\-29 | [https://totalenergies\.com/newsroom/totalenergies\-decide\-la\-distribution\-dun\-troisieme\-acompte\-sur\-dividende\-de\-090\-euraction\-au\-titre\-de\-lexercice\-2026\-en\-hausse\-de\-59\-par\-rapport\-a\-2025\-516460/?lang=eng](<https://totalenergies.com/newsroom/totalenergies-decide-la-distribution-dun-troisieme-acompte-sur-dividende-de-090-euraction-au-titre-de-lexercice-2026-en-hausse-de-59-par-rapport-a-2025-516460/?lang=eng>) | [https://totalenergies\.com/newsroom/section/communiques\-de\-presse/?lang=eng&amp;topic=all\-themes&amp;pages=2](<https://totalenergies.com/newsroom/section/communiques-de-presse/?lang=eng&amp;topic=all-themes&amp;pages=2>) | [https://totalenergies\.com/newsroom/totalenergies\-decide\-la\-distribution\-dun\-troisieme\-acompte\-sur\-dividende\-de\-090\-euraction\-au\-titre\-de\-lexercice\-2026\-en\-hausse\-de\-59\-par\-rapport\-a\-2025/?lang=fra](<https://totalenergies.com/newsroom/totalenergies-decide-la-distribution-dun-troisieme-acompte-sur-dividende-de-090-euraction-au-titre-de-lexercice-2026-en-hausse-de-59-par-rapport-a-2025/?lang=fra>) | dividend | FR |
| Thales enters into exclusive negotiations to acquire a controlling stake in Lumibird and lay the foundations of a European photonics platform | THALES | 2026\-11\-27 | [https://thales\-group\.prezly\.com/thales\-enters\-into\-exclusive\-negotiations\-to\-acquire\-a\-controlling\-stake\-in\-lumibird\-and\-lay\-the\-foundations\-of\-a\-european\-photonics\-platform](<https://thales-group.prezly.com/thales-enters-into-exclusive-negotiations-to-acquire-a-controlling-stake-in-lumibird-and-lay-the-foundations-of-a-european-photonics-platform>) | [https://thales\-group\.prezly\.com/category/investor\-relations](<https://thales-group.prezly.com/category/investor-relations>) | None | M&amp;A | FR |
| Form 8\.3 \- Prologis, Inc\. | SEGRO | 2026\-11\-16 | [https://otp\.tools\.investis\.com/clients/uk/segro\_plc/rns/regulatory\-story\.aspx?cid=913&amp;newsid=2122854](<https://otp.tools.investis.com/clients/uk/segro_plc/rns/regulatory-story.aspx?cid=913&amp;newsid=2122854>) | [https://otp\.tools\.investis\.com/clients/uk/segro\_plc/rns/regulatory\-news\.aspx?culture=en\-GB](<https://otp.tools.investis.com/clients/uk/segro_plc/rns/regulatory-news.aspx?culture=en-GB>) | None | governance/AGM | GB |
| Form 8\.3 Segro plc | SEGRO | 2026\-11\-11 | [https://otp\.tools\.investis\.com/clients/uk/segro\_plc/rns/regulatory\-story\.aspx?cid=913&amp;newsid=2121663&amp;culture=en\-GB](<https://otp.tools.investis.com/clients/uk/segro_plc/rns/regulatory-story.aspx?cid=913&amp;newsid=2121663&amp;culture=en-GB>) | [https://otp\.tools\.investis\.com/clients/uk/segro\_plc/rns/regulatory\-news\.aspx?culture=en\-GB](<https://otp.tools.investis.com/clients/uk/segro_plc/rns/regulatory-news.aspx?culture=en-GB>) | None | governance/AGM | GB |
| Q3 2026 REVENUE | ESSILORLUXOTTICA | 2026\-10\-20 | [https://www\.essilorluxottica\.com/en/newsroom/press\-releases/q3\-2026\-revenue/](<https://www.essilorluxottica.com/en/newsroom/press-releases/q3-2026-revenue/>) | [https://www\.essilorluxottica\.com/en/newsroom/press\-releases/](<https://www.essilorluxottica.com/en/newsroom/press-releases/>) | None | trading update | FR |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| headline | text |
| company | text |
| publication\_date | text |
| article\_url | text |
| source\_ir\_page\_url | text |
| original\_language\_url | text |
| item\_type | text |
| country | text |
| isin | text |
| ticker | text |
| language | text |
| body\_language | text |
| body\_status | text |
| body\_source\_type | text |
| body\_source\_url | text |
| attachments | jsonb |
| body\_text | text |
| body\_notes | text |
| alt\_urls | jsonb |
| date\_evidence | text |
| date\_issue | text |
| date\_status | text |
| dedup\_status | text |
| item\_type\_raw | text |
| lei | text |
| publication\_date\_raw | text |
| publication\_datetime | text |
| publication\_time\_raw | text |
| publication\_timezone\_raw | text |
| release\_companies | jsonb |
| content\_hash | text |
| content\_hash\_basis | text |
| content\_hash\_raw | text |

## European investor relations news and events / Events

3,297 total rows · 50 sampled · Output revision 29
Published: 2026-12-15T03:02:35.129316Z · Producing pipeline version: 32

[CSV sample](outputs/5fe0935f4fe3/events-8d14f6e72de8/sample.csv) · [JSON sample](outputs/5fe0935f4fe3/events-8d14f6e72de8/sample.json) · [Schema](outputs/5fe0935f4fe3/events-8d14f6e72de8/schema.json)

| event\_name | company | event\_date | ticker | isin | event\_time | timezone | event\_type |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Interim statement Q3 2027 | ACKERMANS &amp; VAN HAAREN | 2027\-11\-25 | ACKB | BE0003764785 | None | None | results |
| FY27 \- Annual Report and Accounts publication \(web version only\) | CIE FINANCIERE RICHEMONT | None | CFR | CH0210483332 | None | None | results |
| Interim report January \- June 2027 | SWEDBANK | 2027\-07\-16 | SWED A | SE0000242455 | None | None | results |
| Media conference/analyst presentation full\-year 2026 results | SIKA | 2027\-02\-19 | SIKA | CH0418792922 | None | None | results |
| Publication second quarter 2027 results | ABN AMRO BANK | None | ABN | NL0011540547 | 07:00:00 | None | results |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| event\_name | text |
| company | text |
| event\_date | text |
| ticker | text |
| isin | text |
| event\_time | text |
| timezone | text |
| event\_type | text |
| source\_url | text |
| webcast\_url | text |
| date\_evidence | text |
| date\_issue | text |
| date\_status | text |
| event\_date\_raw | text |
| event\_time\_raw | text |
| lei | text |
| timezone\_raw | text |

## European investor relations coverage / Coverage

600 total rows · 50 sampled · Output revision 28
Published: 2026-12-15T03:02:35.150141Z · Producing pipeline version: 32

[CSV sample](outputs/6bd88740f6ce/coverage-523487a5de21/sample.csv) · [JSON sample](outputs/6bd88740f6ce/coverage-523487a5de21/sample.json) · [Schema](outputs/6bd88740f6ce/coverage-523487a5de21/schema.json)

| company | country | coverage\_status | ticker | isin | ir\_url | news\_rows | event\_rows |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ACS | ES | covered | ACS | ES0167050915 | [https://www\.grupoacs\.com/accionistas\-e\-inversores](<https://www.grupoacs.com/accionistas-e-inversores>) | 11 | 14 |
| VOLKSWAGEN PREF | DE | covered | VOW3 | DE0007664039 | [https://www\.volkswagen\-group\.com/en/investors\-15766](<https://www.volkswagen-group.com/en/investors-15766>) | 17 | 21 |
| IMPERIAL BRANDS | GB | covered | IMB | GB0004544929 | [https://www\.imperialbrandsplc\.com](<https://www.imperialbrandsplc.com>) | 272 | 4 |
| LUFTHANSA | DE | covered | LHA | DE0008232125 | [https://investor\-relations\.lufthansagroup\.com/en/investor\-relations\.html](<https://investor-relations.lufthansagroup.com/en/investor-relations.html>) | 9 | 2 |
| RHEINMETALL | DE | covered | RHM | DE0007030009 | [https://www\.rheinmetall\.com/en/investor\-relations/overview](<https://www.rheinmetall.com/en/investor-relations/overview>) | 8 | 13 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| company | text |
| country | text |
| coverage\_status | text |
| ticker | text |
| isin | text |
| ir\_url | text |
| news\_rows | integer |
| event\_rows | integer |
| pages\_read | integer |
| membership\_date | text |
| platforms | jsonb |
| failure\_reasons | jsonb |
| blocked\_sources | text |
| lei | text |
| news\_unresolved\_date | integer |
| news\_verified\_in\_window | integer |
| replaced\_sources | text |
| source\_access\_paths | text |
| source\_access\_status | text |
| verification\_notes | jsonb |
| verified\_empty\_as\_of | text |
| verified\_empty\_window\_start | text |

## STOXX Europe 600 constituent directory / main

600 total rows · 50 sampled · Output revision 29
Published: 2026-12-15T03:02:35.135696Z · Producing pipeline version: 32

[CSV sample](outputs/d11f632f0c73/main-0d6e4079e367/sample.csv) · [JSON sample](outputs/d11f632f0c73/main-0d6e4079e367/sample.json) · [Schema](outputs/d11f632f0c73/main-0d6e4079e367/schema.json)

| company | country | discovery\_status | ticker | isin | ric | membership\_date | ir\_url |
| --- | --- | --- | --- | --- | --- | --- | --- |
| BCA GENERALI | IT | Verified | BGN | IT0001031084 | BGN\.MI | 2026\-11\-02 | [https://www\.bancagenerali\.com/en/investors/investor\-contacts](<https://www.bancagenerali.com/en/investors/investor-contacts>) |
| SECURITAS B | SE | Verified | SECU B | SE0000163594 | SECUb\.ST | 2026\-11\-02 | [https://www\.securitas\.com/en/investors/](<https://www.securitas.com/en/investors/>) |
| SACYR | ES | Verified | SCYR | ES0182870214 | SCYR\.MC | 2026\-11\-02 | [https://sacyr\.com/accionistas\-inversores/informacion\-general](<https://sacyr.com/accionistas-inversores/informacion-general>) |
| LINDT &amp; SPRUENGLI P | CH | Verified | LISP | CH0010570767 | LISP\.S | 2026\-11\-02 | [https://www\.lindt\-spruengli\.com/investors/](<https://www.lindt-spruengli.com/investors/>) |
| GRIFOLS | ES | Verified | GRF | ES0171996087 | GRLS\.MC | 2026\-11\-02 | [https://www\.grifols\.com/en/investors](<https://www.grifols.com/en/investors>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| company | text |
| country | text |
| discovery\_status | text |
| ticker | text |
| isin | text |
| ric | text |
| membership\_date | text |
| ir\_url | text |
| membership\_source\_url | text |
| identity\_source\_url | text |
| news\_urls | jsonb |
| events\_urls | jsonb |
| discovery\_evidence\_at | text |
| events\_stale | boolean |
| events\_verified\_at | text |
| identifier\_status | text |
| identity\_verified\_at | text |
| isin\_source\_date | text |
| isin\_source\_url | text |
| lei | text |
| lei\_source\_url | text |
| news\_stale | boolean |
| news\_verified\_at | text |
| ticker\_source\_url | text |
| verified\_at | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["previous#95;coverage"]
  n1["previous#95;events"]
  n2["previous#95;news"]
  n3["recovered#95;discovery"]
  n4["exchange#95;identifier#95;reference"]
  n5["constituents"]
  n6["refresh#95;membership"]
  n7["discover#95;ir"]
  n8["directory#95;ready"]
  n9["collect#95;listings"]
  n10["group#95;issuer#95;details"]
  n11["verify#95;items"]
  n12["deduplicate#95;report"]
  n13["group#95;issuer#95;dates"]
  n14["normalize#95;dates#95;categories"]
  n15["select#95;final#95;empty#95;issuers"]
  n16["recover#95;final#95;empty#95;issuers"]
  n17["reconcile#95;quality"]
  n18["tables"]
  n19["News"]
  n20["Events"]
  n21["main"]
  n22["Coverage"]
  n6 --> n7
  n7 --> n8
  n8 --> n9
  n9 --> n10
  n10 --> n11
  n11 --> n12
  n12 --> n13
  n13 --> n14
  n14 --> n15
  n15 --> n16
  n16 --> n17
  n17 --> n18
  n18 --> n21
  n0 --> n6
  n1 --> n6
  n2 --> n6
  n3 --> n6
  n4 --> n6
  n5 --> n6
  n18 --> n22
  n18 --> n20
  n18 --> n19
  n5 --> n6
  n4 --> n6
  n0 --> n6
  n3 --> n6
  n5 --> n7
  n2 --> n9
  n0 --> n12
  n1 --> n12
  n2 --> n12
  n5 --> n17
  n0 --> n17
  n1 --> n17
  n2 --> n17
```

- **previous\_coverage**: Prior per\-company collection facts used for targeted repairs\.
- **previous\_events**: Previously published events retained during targeted repairs\.
- **previous\_news**: Previously published news retained during targeted repairs\.
- **recovered\_discovery**: Exact partial saved issuer discovery from the stopped collection\. Used only to fill verified company facts, never as the membership universe\.
- **exchange\_identifier\_reference**: Previously resolved official security identifiers for the same dated index membership, used only to fill gaps\.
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
- **select\_final\_empty\_issuers**: Identify issuers for which no in\-window record remains after verification\.
- **recover\_final\_empty\_issuers**: Check independent issuer feeds when all primary items were excluded\.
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
- 2026-12-07T19:29:39.821439Z: v14: News, Events and Coverage use consistent company identifiers\. Coverage distinguishes inconclusive checks, issuer listing refusals and verified empty windows\. The refresh looks for independent official feeds when issuer listings yield no verified records\.
- 2026-12-09T22:38:42.464790Z: v15: Repair the zero\-row issuer batch and protect shared announcements for unselected companies\.
- 2026-12-10T05:00:05.100527Z: v16: Follow official Investis regulatory archive pages and match saved release links without counting tracking variants twice\.
- 2026-12-10T14:46:00.101408Z: v17: Recover official exchange disclosures, verify their bodies and combine corroborated translations while preserving other issuers\.
- 2026-12-10T15:32:36.303262Z: v18: Repair Aviva and argenx listing navigation, matching Aviva’s calendar and webcast entries by their dated event pages\.
- 2026-12-10T16:04:00.820264Z: v19: Follow numbered release archives for Capgemini, CD Projekt, Banco Sabadell and Frontline; support PDF\-only cards and keep the matched quarterly spreadsheet as an attachment\.
- 2026-12-10T17:05:34.901810Z: v20: Follow public investor news archive pages for seven Drupal issuers, preserving page numbers when the publisher links back to the archive root\.
- 2026-12-10T21:28:50.799586Z: v21: Repair numbered archive traversal, verify release details, reconcile matching copies and publish separate verified and unresolved news counts\.
- 2026-12-11T10:31:07.209136Z: v22: Improved five company archives and corrected the Sartorius spreadsheet and duplicate Holcim event\.
- 2026-12-11T11:22:59.685586Z: v23: Check additional official archives for eleven issuers and extract the webcast and reporting dates from Amadeus regulatory notices\.
- 2026-12-11T14:48:47.664564Z: v24: The Investis archives now follow their ordinary next\-page controls when needed\. The collection checks matching regulatory filings directly for their published time, full text and tables before merging new material\.
- 2026-12-11T15:58:16.180630Z: v25: The Sweco and Valeo press readers now follow their public next links and verify the reporting window\. Valeo events with no announced time no longer inherit a calendar widget placeholder\.
- 2026-12-11T16:12:12.655584Z: v26: The Volvo Group press archive now reads releases directly from its dated listing and checks an older page to confirm the reporting window\. Releases still go through article verification before merge\.
- 2026-12-11T16:15:56.675978Z: v27: The Volvo Group press archive reads dated releases through the reporting window\. Matching quarterly\-results announcements shown on the investor homepage and official event page are counted once\.
- 2026-12-11T17:36:55.467025Z: v28: Six press archives now follow public next links through the reporting window, including both Safran pressrooms\. Matching Heidelberg conference entries and UCB event recording links are counted once\.
- 2026-12-11T18:01:48.059348Z: v29: The repair recovers an issuer\-linked Bridgepoint meeting notice and Burberry’s public results summary\. It continues to look for wider official archives when the primary listing is unavailable\.
- 2026-12-11T18:34:08.344345Z: v30: Recover Porsche and Vonovia releases through their public EQS feeds\. Correct confirmed listing dates and combine verified duplicate copies\.
- 2026-12-11T19:03:10.215936Z: v31: Follow official Nordnet and Mowi news archive pages through the date cutoff\. Allow a targeted news refresh to retain the saved Events table\.
- 2026-12-13T14:58:15.952636Z: v32: Collect dated events from three issuer calendars and their linked archives\. Mark Nordnet’s historical coverage incomplete while retaining its verified announcements\.

## Recorded repairs

- 2026-12-07T08:07:55.698662Z: no change
- 2026-12-07T08:08:34.960755Z: no change
- 2026-12-07T08:13:02.277332Z: temporary blocker

[Get the full dataset for free](https://www.jsonify.com/datasets/investor-relations-news-events-european-listed-companies-467ac3494499?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
