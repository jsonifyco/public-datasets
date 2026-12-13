# STOXX Europe 600 Investor Relations News and Events

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Investor relations news, financial events, and company coverage for the STOXX Europe 600, with source and evidence details\.

[Get the full dataset for free](https://www.jsonify.com/datasets/investor-relations-news-events-european-listed-companies-467ac3494499?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 32
- Last published: 2026-12-13T15:04:43.541631Z

## The brief

> I need this data: Investor relations news, financial events, and company coverage for the STOXX Europe 600, with source and evidence details\.

Summary from the public dataset description.

## European investor relations news and events / News

5,954 total rows · 50 sampled · Output revision 28
Published: 2026-12-13T15:04:43.505854Z · Producing pipeline version: 32

[CSV sample](outputs/5fe0935f4fe3/news-69752f2313b2/sample.csv) · [JSON sample](outputs/5fe0935f4fe3/news-69752f2313b2/sample.json) · [Schema](outputs/5fe0935f4fe3/news-69752f2313b2/schema.json)

| alt\_urls | article\_url | attachments | body\_language | body\_notes | body\_source\_type | body\_source\_url | body\_status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| \[\] | [https://otp\.tools\.investis\.com/clients/uk/taylor\_wimpey1/rns/regulatory\-story\.aspx?cid=229&amp;newsid=2121231](<https://otp.tools.investis.com/clients/uk/taylor_wimpey1/rns/regulatory-story.aspx?cid=229&amp;newsid=2121231>) | \[\] | en | No unambiguous full release PDF could be selected; Substantive release text was not available | None | None | unavailable |
| \[\] | [https://tools\.euroland\.com/tools/PressReleases/GetPressRelease/?ID=8183454&amp;lang=en\-GB&amp;companycode=services](<https://tools.euroland.com/tools/PressReleases/GetPressRelease/?ID=8183454&amp;lang=en-GB&amp;companycode=services>) | \[\] | en | Text recovered, but complete article boundaries or all PDF pages could not be verified | html | [https://tools\.euroland\.com/tools/PressReleases/GetPressRelease/?ID=8183454&amp;lang=en\-GB&amp;companycode=services](<https://tools.euroland.com/tools/PressReleases/GetPressRelease/?ID=8183454&amp;lang=en-GB&amp;companycode=services>) | partial |
| \[\] | [https://otp\.tools\.investis\.com/clients/uk/kerry\_group2/rns/regulatory\-story\.aspx?cid=769&amp;newsid=2120432](<https://otp.tools.investis.com/clients/uk/kerry_group2/rns/regulatory-story.aspx?cid=769&amp;newsid=2120432>) | \[\] | en | No unambiguous full release PDF could be selected; Substantive release text was not available | None | None | unavailable |
| \[\] | [https://otp\.tools\.investis\.com/clients/uk/barclays1/rns/regulatory\-story\.aspx?cid=68&amp;newsid=2122228](<https://otp.tools.investis.com/clients/uk/barclays1/rns/regulatory-story.aspx?cid=68&amp;newsid=2122228>) | \[\] | en | None | html | [https://otp\.tools\.investis\.com/clients/uk/barclays1/rns/regulatory\-story\.aspx?cid=68&amp;newsid=2122228](<https://otp.tools.investis.com/clients/uk/barclays1/rns/regulatory-story.aspx?cid=68&amp;newsid=2122228>) | complete |
| \[\] | [https://www\.orange\.com/en/press\-release/information\-sur\-les\-operations\-effectuees\-dans\-le\-cadre\-dun\-programme\-de\-rachat\-dactions\-hors\-contrat\-de\-liquidite\-517594\-517594](<https://www.orange.com/en/press-release/information-sur-les-operations-effectuees-dans-le-cadre-dun-programme-de-rachat-dactions-hors-contrat-de-liquidite-517594-517594>) | \[\] | en | Text recovered, but complete article boundaries or all PDF pages could not be verified | html | [https://www\.orange\.com/en/press\-release/information\-sur\-les\-operations\-effectuees\-dans\-le\-cadre\-dun\-programme\-de\-rachat\-dactions\-hors\-contrat\-de\-liquidite\-517594\-517594](<https://www.orange.com/en/press-release/information-sur-les-operations-effectuees-dans-le-cadre-dun-programme-de-rachat-dactions-hors-contrat-de-liquidite-517594-517594>) | partial |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| alt\_urls | jsonb |
| article\_url | text |
| attachments | jsonb |
| body\_language | text |
| body\_notes | text |
| body\_source\_type | text |
| body\_source\_url | text |
| body\_status | text |
| body\_text | text |
| company | text |
| content\_hash | text |
| content\_hash\_basis | text |
| content\_hash\_raw | text |
| country | text |
| date\_evidence | text |
| date\_issue | text |
| date\_status | text |
| dedup\_status | text |
| headline | text |
| isin | text |
| item\_type | text |
| item\_type\_raw | text |
| language | text |
| lei | text |
| original\_language\_url | text |
| publication\_date | text |
| publication\_date\_raw | text |
| publication\_datetime | text |
| publication\_time\_raw | text |
| publication\_timezone\_raw | text |
| release\_companies | jsonb |
| source\_ir\_page\_url | text |
| ticker | text |

## European investor relations news and events / Events

3,425 total rows · 50 sampled · Output revision 28
Published: 2026-12-13T15:04:43.505854Z · Producing pipeline version: 32

[CSV sample](outputs/5fe0935f4fe3/events-8d14f6e72de8/sample.csv) · [JSON sample](outputs/5fe0935f4fe3/events-8d14f6e72de8/sample.json) · [Schema](outputs/5fe0935f4fe3/events-8d14f6e72de8/schema.json)

| company | date\_evidence | date\_issue | date\_status | event\_date | event\_date\_raw | event\_name | event\_time |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TAG IMMOBILIEN AG | None | The row appears under the heading 'Publications 2027' and names the item 'Publication of Interim Statement Q3 2027'\. The raw date 11/09/2027 is numeric with both day and month at most 12, so it is ambiguous between November 9 and September 11\. The page uses MM/DD elsewhere \(e\.g\., 05/27/2027, 09/21/2027\), which suggests November 9, but the source has no explicit article metadata or spelled\-out date confirming the format for this entry\. The page's metadata date \(2026\-11\-30\) is the page date, not the event date, so it was not used\. Therefore date\_iso is null\. | ambiguous | None | 11/09/2027 | Publication of Interim Statement Q3 2027 | None |
| ACS | None | The UBS Business Services, Leisure and Transport Conference is listed with the raw date 10/09/2026\. That numeric day/month is ambiguous \(October 9 or September 10\)\. The page has no spelled\-out date and no explicit article metadata resolving the format\. Other rows on the page \(for example 16/09/2026 and 24/11/2026\) suggest day\-first formatting, but that is an inference from neighbouring entries, not explicit confirmation for this item, so the date is left null\. The og:title \('Investor's agenda \- Shareholders &amp; Investors \- Grupo ACS'\) provides no date\. The page lists this under 'Other upcoming events and conferences' with no year heading beyond the 2026 values in the date column\. | ambiguous | None | 10/09/2026 | UBS Business Services, Leisure and Transport Conference | None |
| ASSICURAZIONI GENERALI | 09 Mar 2027 | None | normalized | 2027\-03\-09 | 09 Mar 2027 | Results release | None |
| EURONEXT | Friday 6 November 2026 at 09:00 CET \(Paris time\) / 08:00 GMT \(London time\) | None | normalized | 2026\-11\-06 | Friday 6 November 2026 at 09:00 CET \(Paris time\) / 08:00 GMT \(London time\) | Q3 2026 results analysts call | 09:00:00 |
| FRESENIUS MEDICAL CARE | None | The Berenberg European Conference \(Windsor\) is listed under 'Past events' with the numeric date 12/03/2026\. The year is explicit, but the day/month is ambiguous\. The page uses MM/DD order elsewhere \(e\.g\., 11/24/2026\), but the source has no explicit article metadata or spelled\-out date confirming this entry's day and month, so the ISO date cannot be confirmed\. | ambiguous | None | 12/03/2026 | Berenberg European Conference | None |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| company | text |
| date\_evidence | text |
| date\_issue | text |
| date\_status | text |
| event\_date | text |
| event\_date\_raw | text |
| event\_name | text |
| event\_time | text |
| event\_time\_raw | text |
| event\_type | text |
| isin | text |
| lei | text |
| source\_url | text |
| ticker | text |
| timezone | text |
| timezone\_raw | text |
| webcast\_url | text |

## European investor relations coverage / Coverage

600 total rows · 50 sampled · Output revision 27
Published: 2026-12-13T15:04:43.541631Z · Producing pipeline version: 32

[CSV sample](outputs/6bd88740f6ce/coverage-523487a5de21/sample.csv) · [JSON sample](outputs/6bd88740f6ce/coverage-523487a5de21/sample.json) · [Schema](outputs/6bd88740f6ce/coverage-523487a5de21/schema.json)

| blocked\_sources | company | country | coverage\_status | event\_rows | failure\_reasons | ir\_url | isin |
| --- | --- | --- | --- | --- | --- | --- | --- |
| None | SUBSEA7 | NO | covered | 2 | \["The Regulatory News listing region is empty in the supplied content: the 'Related Content' heading is followed by no dated news items, pagination, or archive links\. The news records appear to be missing from this capture, so no release rows could be extracted\.", "Time limit reached on the news listing", "retained records from completed pages", "The Upcoming events section on this page is abbreviated to '\.\.\.', so the individual upcoming event entries are not shown here and could not be extracted from this source\.", "Body [https://www\.subsea7\.com/en/media/company\-news/2026/Subsea7\_awarded\_contract\_extension\_offshore\_Norway\_Nov\_26\.html](<https://www.subsea7.com/en/media/company-news/2026/Subsea7_awarded_contract_extension_offshore_Norway_Nov_26.html>): Text recovered, but complete article boundaries or all PDF pages could not be verified", "Body [https://www\.subsea7\.com/en/media/company\-news/2026/Subsea7\_awarded\_contract\_offshore\_US\_13\_Nov\_2026\.html](<https://www.subsea7.com/en/media/company-news/2026/Subsea7_awarded_contract_offshore_US_13_Nov_2026.html>): Text recovered, but complete article boundaries or all PDF pages could not be verified", "Body [https://www\.subsea7\.com/en/media/company\-news/2026/Subsea7\_awarded\_contract\_offshore\_Norway\_Nov2026\.html](<https://www.subsea7.com/en/media/company-news/2026/Subsea7_awarded_contract_offshore_Norway_Nov2026.html>): Text recovered, but complete article boundaries or all PDF pages could not be verified", "Body [https://www\.subsea7\.com/en/media/company\-news/2026/Subsea7\_awarded\_contract\_extension\_offshore\_Turkiye\.html](<https://www.subsea7.com/en/media/company-news/2026/Subsea7_awarded_contract_extension_offshore_Turkiye.html>): Text recovered, but complete article boundaries or all PDF pages could not be verified", "Body [https://tools\.euroland\.com/tools/PressReleases/GetPressRelease/?ID=8183501&amp;lang=en\-GB&amp;companycode=services](<https://tools.euroland.com/tools/PressReleases/GetPressRelease/?ID=8183501&amp;lang=en-GB&amp;companycode=services>): No unambiguous full release PDF could be selected / Text recovered, but complete article boundaries or all PDF pages could not be verified", "Body [https://tools\.euroland\.com/tools/PressReleases/GetPressRelease/?ID=8180065&amp;lang=en\-GB&amp;companycode=services](<https://tools.euroland.com/tools/PressReleases/GetPressRelease/?ID=8180065&amp;lang=en-GB&amp;companycode=services>): Text recovered, but complete article boundaries or all PDF pages could not be verified", "Body [https://tools\.euroland\.com/tools/PressReleases/GetPressRelease/?ID=8176122&amp;lang=en\-GB&amp;companycode=services](<https://tools.euroland.com/tools/PressReleases/GetPressRelease/?ID=8176122&amp;lang=en-GB&amp;companycode=services>): Text recovered, but complete article boundaries or all PDF pages could not be verified"\] | [https://www\.subsea7\.com/en/investors\.html](<https://www.subsea7.com/en/investors.html>) | LU0075646355 |
| None | UMG | NL | covered | 2 | \[\] | [https://www\.universalmusic\.com/investors](<https://www.universalmusic.com/investors>) | NL0015000IY2 |
| None | STANDARD CHARTERED | GB | covered | 12 | \["Body [https://www\.sc\.com/en/press\-release/retail\-online\-mobile\-banking\-service\-update/](<https://www.sc.com/en/press-release/retail-online-mobile-banking-service-update/>): No unambiguous full release PDF could be selected / Text recovered, but complete article boundaries or all PDF pages could not be verified", "Body [https://www\.sc\.com/en/press\-release/standard\-chartered\-singapore\-asean\-investor\-seminar/](<https://www.sc.com/en/press-release/standard-chartered-singapore-asean-investor-seminar/>): No unambiguous full release PDF could be selected / Text recovered, but complete article boundaries or all PDF pages could not be verified", "Unresolved item date: Standard Chartered Investor Event 2026", "1 item has unresolved source dates"\] | [https://www\.sc\.com/en/investors/](<https://www.sc.com/en/investors/>) | GB0004082847 |
| None | SGS | CH | covered | 10 | \["Interactive pagination requires site\-specific verification", "Body [https://www\.sgs\.com/en/news/2026/11/sgs\-strengthens\-food\-testing\-business\-in\-north\-america\-with\-agreement\-to\-acquire\-deibel\-laboratories](<https://www.sgs.com/en/news/2026/11/sgs-strengthens-food-testing-business-in-north-america-with-agreement-to-acquire-deibel-laboratories>): Text recovered, but complete article boundaries or all PDF pages could not be verified", "Body [https://www\.sgs\.com/en/news/2026/10/sgs\-announces\-the\-acquisition\-of\-dominios\-electricos](<https://www.sgs.com/en/news/2026/10/sgs-announces-the-acquisition-of-dominios-electricos>): Text recovered, but complete article boundaries or all PDF pages could not be verified", "Body [https://www\.sgs\.com/en/news/2026/10/sgs\-announces\-the\-acquisition\-of\-konatec](<https://www.sgs.com/en/news/2026/10/sgs-announces-the-acquisition-of-konatec>): Text recovered, but complete article boundaries or all PDF pages could not be verified", "Unresolved item date: Capital Markets Event 2026", "1 item has unresolved source dates"\] | [https://www\.sgs\.com/en/investors/investor\-relations](<https://www.sgs.com/en/investors/investor-relations>) | CH1256740924 |
| None | TOTALENERGIES | FR | covered | 7 | \["Time limit reached on the news listing", "retained records from completed pages", "Body [https://totalenergies\.com/newsroom/allemagne\-totalenergies\-et\-rwe\-fusionnent\-trois\-projets\-pour\-creer\-un\-cluster\-eolien\-en\-mer\-de\-5\-gw\-533222/?lang=eng](<https://totalenergies.com/newsroom/allemagne-totalenergies-et-rwe-fusionnent-trois-projets-pour-creer-un-cluster-eolien-en-mer-de-5-gw-533222/?lang=eng>): Text recovered, but complete article boundaries or all PDF pages could not be verified", "Body [https://totalenergies\.com/newsroom/totalenergies\-publie\-une\-nouvelle\-edition\-de\-son\-document\-dinformation\-sur\-les\-droits\-humains\-522650/?lang=eng](<https://totalenergies.com/newsroom/totalenergies-publie-une-nouvelle-edition-de-son-document-dinformation-sur-les-droits-humains-522650/?lang=eng>): Text recovered, but complete article boundaries or all PDF pages could not be verified", "Body [https://totalenergies\.com/newsroom/oil\-gas\-decarbonization\-charter\-reports\-continued\-progress\-as\-signatories\-strengthen\-delivery/?lang=eng](<https://totalenergies.com/newsroom/oil-gas-decarbonization-charter-reports-continued-progress-as-signatories-strengthen-delivery/?lang=eng>): Text recovered, but complete article boundaries or all PDF pages could not be verified", "Body [https://totalenergies\.com/newsroom/totalenergies\-energy\-outlook\-2026\-517258/?lang=eng](<https://totalenergies.com/newsroom/totalenergies-energy-outlook-2026-517258/?lang=eng>): Text recovered, but complete article boundaries or all PDF pages could not be verified", "Body [https://totalenergies\.com/newsroom/malaysia\-totalenergies\-signs\-agreements\-to\-acquire\-operated\-interest\-in\-two\-major\-offshore\-gas\-fields/?lang=eng](<https://totalenergies.com/newsroom/malaysia-totalenergies-signs-agreements-to-acquire-operated-interest-in-two-major-offshore-gas-fields/?lang=eng>): Text recovered, but complete article boundaries or all PDF pages could not be verified", "Body [https://totalenergies\.com/newsroom/totalenergies\-strengthens\-cooperation\-with\-petronas\-sonangol\-and\-oil\-india\-limited\-to\-reduce\-methane\-emissions/?lang=eng](<https://totalenergies.com/newsroom/totalenergies-strengthens-cooperation-with-petronas-sonangol-and-oil-india-limited-to-reduce-methane-emissions/?lang=eng>): Text recovered, but complete article boundaries or all PDF pages could not be verified", "Body [https://totalenergies\.com/newsroom/malaysia\-totalenergies\-approves\-teja\-and\-pepulut\-gas\-development\-to\-supply\-malaysia\-lng/?lang=eng](<https://totalenergies.com/newsroom/malaysia-totalenergies-approves-teja-and-pepulut-gas-development-to-supply-malaysia-lng/?lang=eng>): Text recovered, but complete article boundaries or all PDF pages could not be verified", "Body [https://totalenergies\.com/newsroom/allemagne\-totalenergies\-renforce\-son\-business\-electricite\-avec\-lacquisition\-des\-actifs\-solaires\-denerparc\-533582/?lang=eng](<https://totalenergies.com/newsroom/allemagne-totalenergies-renforce-son-business-electricite-avec-lacquisition-des-actifs-solaires-denerparc-533582/?lang=eng>): Text recovered, but complete article boundaries or all PDF pages could not be verified", "Body [https://totalenergies\.com/newsroom/united\-states\-totalenergies\-strengthens\-its\-partnership\-with\-continental\-resources\-to\-develop\-its\-gas\-production/?lang=eng](<https://totalenergies.com/newsroom/united-states-totalenergies-strengthens-its-partnership-with-continental-resources-to-develop-its-gas-production/?lang=eng>): Text recovered, but complete article boundaries or all PDF pages could not be verified", "Body [https://totalenergies\.com/newsroom/nigeria\-totalenergies\-farms\-down\-40\-interest\-in\-offshore\-block\-opl257/?lang=eng](<https://totalenergies.com/newsroom/nigeria-totalenergies-farms-down-40-interest-in-offshore-block-opl257/?lang=eng>): Text recovered, but complete article boundaries or all PDF pages could not be verified", "Body [https://totalenergies\.com/newsroom/resultats\-du\-troisieme\-trimestre\-2026\-516472/?lang=eng](<https://totalenergies.com/newsroom/resultats-du-troisieme-trimestre-2026-516472/?lang=eng>): Text recovered, but complete article boundaries or all PDF pages could not be verified", "Body [https://totalenergies\.com/newsroom/totalenergies\-decide\-la\-distribution\-dun\-troisieme\-acompte\-sur\-dividende\-de\-090\-euraction\-au\-titre\-de\-lexercice\-2026\-en\-hausse\-de\-59\-par\-rapport\-a\-2025\-516460/?lang=eng](<https://totalenergies.com/newsroom/totalenergies-decide-la-distribution-dun-troisieme-acompte-sur-dividende-de-090-euraction-au-titre-de-lexercice-2026-en-hausse-de-59-par-rapport-a-2025-516460/?lang=eng>): Text recovered, but complete article boundaries or all PDF pages could not be verified", "Body [https://totalenergies\.com/newsroom/united\-states\-totalenergies\-enters\-26\-chevron\-operated\-offshore\-exploration\-blocks\-strengthening\-the\-successful\-us\-partnership\-between\-both\-companies/?lang=eng](<https://totalenergies.com/newsroom/united-states-totalenergies-enters-26-chevron-operated-offshore-exploration-blocks-strengthening-the-successful-us-partnership-between-both-companies/?lang=eng>): Text recovered, but complete article boundaries or all PDF pages could not be verified", "Body [https://totalenergies\.com/newsroom/totalenergies\-renforce\-le\-partage\-de\-la\-valeur\-avec\-ses\-salaries\-et\-le\-soutien\-a\-leur\-pouvoir\-dachat\-denergies\-515500/?lang=eng](<https://totalenergies.com/newsroom/totalenergies-renforce-le-partage-de-la-valeur-avec-ses-salaries-et-le-soutien-a-leur-pouvoir-dachat-denergies-515500/?lang=eng>): Text recovered, but complete article boundaries or all PDF pages could not be verified", "Body [https://totalenergies\.com/newsroom/nigeria\-totalenergies\-completes\-the\-divestment\-of\-its\-oil\-interest\-in\-renaissance\-jv\-formerly\-spdc/?lang=eng](<https://totalenergies.com/newsroom/nigeria-totalenergies-completes-the-divestment-of-its-oil-interest-in-renaissance-jv-formerly-spdc/?lang=eng>): Text recovered, but complete article boundaries or all PDF pages could not be verified", "Body [https://totalenergies\.com/newsroom/etats\-unis\-totalenergies\-etend\-sa\-coentreprise\-avec\-kkr\-avec\-lajout\-dun\-portefeuille\-de\-700\-mw\-de\-renouvelables\-506845/?lang=eng](<https://totalenergies.com/newsroom/etats-unis-totalenergies-etend-sa-coentreprise-avec-kkr-avec-lajout-dun-portefeuille-de-700-mw-de-renouvelables-506845/?lang=eng>): Text recovered, but complete article boundaries or all PDF pages could not be verified", "Body [https://totalenergies\.com/newsroom/azerbaidjan\-totalenergies\-annonce\-la\-decision\-finale\-dinvestissement\-du\-developpement\-full\-field\-dabsheron\-501076/?lang=eng](<https://totalenergies.com/newsroom/azerbaidjan-totalenergies-annonce-la-decision-finale-dinvestissement-du-developpement-full-field-dabsheron-501076/?lang=eng>): Text recovered, but complete article boundaries or all PDF pages could not be verified", "Body [https://totalenergies\.com/newsroom/le\-conseil\-dadministration\-de\-totalenergies\-reaffirme\-la\-pertinence\-de\-la\-strategie\-de\-la\-compagnie\-et\-sa\-confiance\-dans\-la\-gouvernance\-et\-le\-management\-pour\-poursuivre\-sa\-mise\-en\-oeuvre\-500851/?lang=eng](<https://totalenergies.com/newsroom/le-conseil-dadministration-de-totalenergies-reaffirme-la-pertinence-de-la-strategie-de-la-compagnie-et-sa-confiance-dans-la-gouvernance-et-le-management-pour-poursuivre-sa-mise-en-oeuvre-500851/?lang=eng>): Text recovered, but complete article boundaries or all PDF pages could not be verified", "Body [https://totalenergies\.com/newsroom/nigeria\-totalenergies\-launches\-the\-ima\-gas\-development\-to\-supply\-nigeria\-lng\-liquefaction\-plant/?lang=eng](<https://totalenergies.com/newsroom/nigeria-totalenergies-launches-the-ima-gas-development-to-supply-nigeria-lng-liquefaction-plant/?lang=eng>): Text recovered, but complete article boundaries or all PDF pages could not be verified", "Body [https://totalenergies\.com/newsroom/totalenergies\-signs\-an\-agreement\-with\-gip\-on\-african\-energy\-infrastructure\-assets/?lang=eng](<https://totalenergies.com/newsroom/totalenergies-signs-an-agreement-with-gip-on-african-energy-infrastructure-assets/?lang=eng>): Text recovered, but complete article boundaries or all PDF pages could not be verified", "Body [https://totalenergies\.com/newsroom/la\-fondation\-totalenergies\-et\-la\-fondation\-du\-patrimoine\-soutiennent\-la\-sauvegarde\-du\-fort\-boyard\-et\-celebrent\-20\-ans\-dengagement\-au\-service\-du\-patrimoine\-et\-de\-linsertion/?lang=fra](<https://totalenergies.com/newsroom/la-fondation-totalenergies-et-la-fondation-du-patrimoine-soutiennent-la-sauvegarde-du-fort-boyard-et-celebrent-20-ans-dengagement-au-service-du-patrimoine-et-de-linsertion/?lang=fra>): Text recovered, but complete article boundaries or all PDF pages could not be verified", "Body [https://totalenergies\.com/newsroom/une\-majorite\-de\-francais\-58\-se\-disent\-favorables\-a\-une\-transition\-progressive\-a\-horizon\-2040/?lang=fra](<https://totalenergies.com/newsroom/une-majorite-de-francais-58-se-disent-favorables-a-une-transition-progressive-a-horizon-2040/?lang=fra>): Text recovered, but complete article boundaries or all PDF pages could not be verified", "Body [https://totalenergies\.com/newsroom/chine\-totalenergies\-fournira\-900\-000\-tonnes\-de\-gnl\-par\-an\-a\-jiangsu\-guoxin\-group\-pendant\-15\-ans\-517516/?lang=eng](<https://totalenergies.com/newsroom/chine-totalenergies-fournira-900-000-tonnes-de-gnl-par-an-a-jiangsu-guoxin-group-pendant-15-ans-517516/?lang=eng>): Text recovered, but complete article boundaries or all PDF pages could not be verified", "Body [https://totalenergies\.com/newsroom/emirats\-arabes\-unis\-totalenergies\-signe\-un\-accord\-dapprovisionnement\-en\-gaz\-naturel\-liquefie\-dune\-duree\-de\-cinq\-ans\-avec\-adnoc\-gas\-517351/?lang=eng](<https://totalenergies.com/newsroom/emirats-arabes-unis-totalenergies-signe-un-accord-dapprovisionnement-en-gaz-naturel-liquefie-dune-duree-de-cinq-ans-avec-adnoc-gas-517351/?lang=eng>): Text recovered, but complete article boundaries or all PDF pages could not be verified"\] | [https://totalenergies\.com/investors](<https://totalenergies.com/investors>) | FR0000120271 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| blocked\_sources | text |
| company | text |
| country | text |
| coverage\_status | text |
| event\_rows | integer |
| failure\_reasons | jsonb |
| ir\_url | text |
| isin | text |
| lei | text |
| membership\_date | text |
| news\_rows | integer |
| news\_unresolved\_date | integer |
| news\_verified\_in\_window | integer |
| pages\_read | integer |
| platforms | jsonb |
| replaced\_sources | text |
| source\_access\_paths | text |
| source\_access\_status | text |
| ticker | text |
| verification\_notes | jsonb |
| verified\_empty\_as\_of | text |
| verified\_empty\_window\_start | text |

## STOXX Europe 600 constituent directory / main

600 total rows · 50 sampled · Output revision 28
Published: 2026-12-13T15:04:43.517065Z · Producing pipeline version: 32

[CSV sample](outputs/d11f632f0c73/main-0d6e4079e367/sample.csv) · [JSON sample](outputs/d11f632f0c73/main-0d6e4079e367/sample.json) · [Schema](outputs/d11f632f0c73/main-0d6e4079e367/schema.json)

| company | country | discovery\_evidence\_at | discovery\_status | events\_stale | events\_urls | events\_verified\_at | identifier\_status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Naturgy Energy Group | ES | 2026\-11\-21 | Verified | False | \["[https://www\.naturgy\.com/en/shareholders\-and\-investors/financial\-information/quarterly\-results/](<https://www.naturgy.com/en/shareholders-and-investors/financial-information/quarterly-results/>)", "[https://www\.naturgy\.com/en/shareholders\-and\-investors/the\-company/financial\-calendar/](<https://www.naturgy.com/en/shareholders-and-investors/the-company/financial-calendar/>)", "[https://www\.naturgy\.com/en/shareholders\-and\-investors/financial\-information/](<https://www.naturgy.com/en/shareholders-and-investors/financial-information/>)"\] | None | None |
| DE LONGHI | IT | 2026\-11\-02 | Verified | False | \["[https://www\.delonghigroup\.com/en/investor/financial\-calendar](<https://www.delonghigroup.com/en/investor/financial-calendar>)", "[https://www\.delonghigroup\.com/en/investor/investing\-de\-longhi\-group](<https://www.delonghigroup.com/en/investor/investing-de-longhi-group>)"\] | 2026\-11\-23 | Verified |
| NESTLE | CH | 2026\-11\-02 | [https://www\.nestle\.com/investors/pressreleases](<https://www.nestle.com/investors/pressreleases>): Access blocked: HTTP 403 | False | \["[https://www\.nestle\.com/media/mediaeventscalendar](<https://www.nestle.com/media/mediaeventscalendar>)", "[https://www\.nestle\.com/media/mediaeventscalendar/allevents/2026\-full\-year\-results](<https://www.nestle.com/media/mediaeventscalendar/allevents/2026-full-year-results>)", "[https://www\.nestle\.com/media/mediaeventscalendar/allevents/agm\-2027](<https://www.nestle.com/media/mediaeventscalendar/allevents/agm-2027>)", "[https://www\.nestle\.com/media/mediaeventscalendar/allevents/2027\-three\-month\-sales](<https://www.nestle.com/media/mediaeventscalendar/allevents/2027-three-month-sales>)", "[https://www\.nestle\.com/media/mediaeventscalendar/allevents/2026\-nine\-month\-sales](<https://www.nestle.com/media/mediaeventscalendar/allevents/2026-nine-month-sales>)"\] | None | Verified |
| BIOMERIEUX | FR | 2026\-11\-02 | Verified | False | \["[https://www\.biomerieux\.com/corp/en/investors/calendar\-\-\-contact\.html](<https://www.biomerieux.com/corp/en/investors/calendar---contact.html>)", "[https://www\.biomerieux\.com/corp/en/investors\.html](<https://www.biomerieux.com/corp/en/investors.html>)"\] | 2026\-11\-22 | Verified |
| SCHNEIDER ELECTRIC | FR | 2026\-11\-21 | Verified | False | \["[https://www\.se\.com/ww/en/about\-us/investor\-relations/financial\-calendar\-and\-events](<https://www.se.com/ww/en/about-us/investor-relations/financial-calendar-and-events>)", "[https://www\.se\.com/ww/en/about\-us/investor\-relations/individual\-shareholders/annual\-general\-meeting](<https://www.se.com/ww/en/about-us/investor-relations/individual-shareholders/annual-general-meeting>)", "[https://www\.se\.com/ww/en/about\-us/investor\-relations/capital\-markets\-day](<https://www.se.com/ww/en/about-us/investor-relations/capital-markets-day>)", "[https://www\.se\.com/ww/en/about\-us/investor\-relations/](<https://www.se.com/ww/en/about-us/investor-relations/>)"\] | None | Verified |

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
| identifier\_status | text |
| identity\_source\_url | text |
| identity\_verified\_at | text |
| ir\_url | text |
| isin | text |
| isin\_source\_date | text |
| isin\_source\_url | text |
| lei | text |
| lei\_source\_url | text |
| membership\_date | text |
| membership\_source\_url | text |
| news\_stale | boolean |
| news\_urls | jsonb |
| news\_verified\_at | text |
| ric | text |
| ticker | text |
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
