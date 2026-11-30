# RoomReview London Rental Sample

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

London rental sample refreshed on 30 November 2026, with advert and planning changes since 9 November\.

[Get the full dataset for free](https://www.jsonify.com/datasets/roomreview-london-postcode-sample-c52c262c0d84?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 4
- Last published: 2026-11-30T15:59:59.562057Z

## The brief

> I need this data: London rental sample refreshed on 30 November 2026, with advert and planning changes since 9 November\.

Summary from the public dataset description.

## RoomReview London postcode snapshot / Rentals

240 total rows · 50 sampled · Output revision 5
Published: 2026-11-30T15:59:59.562057Z · Producing pipeline version: 4

[CSV sample](outputs/647aab123053/rentals-a324453fe9a4/sample.csv) · [JSON sample](outputs/647aab123053/rentals-a324453fe9a4/sample.json) · [Schema](outputs/647aab123053/rentals-a324453fe9a4/schema.json)

| address | agent\_landlord\_type | availability\_text | available\_from | bedrooms | bills\_included | currency | evidence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Flat 2, Caledonian Road, N7 9RN | agent | Available from 7 December 2026 | 2026\-12\-07 | 2 | None | GBP | Property of the week £3,000 pcm \( £692\.31 pw \) 2 beds 1 bath 1 reception Caledonian Road N7 Bright &amp; Modern 2\-Bedroom Flat with Balcony \| 1st Floor \| Open\-Plan Living \| Caledonian Road Location Harris Brown is \.\.\. Listed on 19th Nov 2026 Balcony Open Plan Call Email |
| Meath Crescent, Leamore Court E2 | agent | Available from 16 December 2026 | 2026\-12\-16 | 2 | None | GBP | Highlight £2,250 pcm \( £519\.23 pw \) 2 beds 2 baths 1 reception 735 sq ft Meath Crescent, Leamore Court E2 Tenure: Leasehold A good sized 2 double bedroom, 2 bathroom apartment on the first floor \(with lift\) of a modern gated \.\.\. Listed on 16th Nov 2026 Call Email |
| Finsbury Park N4 | live\-in landlord | Available now | None | None | True | GBP | FREE TO CONTACT Featured 8 photos Dble Room\+Wi\-Fi\-Arsenal/Clissold park/North London Finsbury Park \(N4\) £900           pcm \- bills inc\. Double room \- Available now Double Room\+Wi\-Fi\-Arsenal/Clissold park/North London\. Available from the  15th  of December     New double bed frame and new\.\.\. Jan live in landlord Save; Lowest verified available offer: £900\.0 pcm |
| Explorer Court, 5 Newport Avenue, London, E14 | agent | Let available date: 17/12/2026 | 2026\-12\-17 | 1 | None | GBP | \| 1/5 £1,500 pcm £346 pw Explorer Court, 5 Newport Avenue, London, E14 Flat 1 1 This modern one bedroom apartment situated on the fourth floor offers a perfect blend of comfort and convenience, located within easy walking distance to Canary Wharf\. Reduced today by Keatons, Bow Reduced today Call 020 8981 7788 Local call rate Save |
| Kimberley Avenue, London, SE15 | agent | Let available date: 04/12/2026 | 2026\-12\-04 | 2 | None | GBP | 1/12 £2,200 pcm £508 pw Kimberley Avenue, London, SE15 House 2 1 A spacious two\-bedroom house for rent in the heart of Nunhead, featuring generous proportions and some private outdoor space\. Reduced today by Truepenny's, Peckham Reduced today Call 020 3963 3555 Local call rate Save |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| address | text |
| agent\_landlord\_type | text |
| availability\_text | text |
| available\_from | text |
| bedrooms | integer |
| bills\_included | boolean |
| currency | text |
| evidence | text |
| first\_seen | text |
| first\_seen\_meaning | text |
| furnished | text |
| listing\_id | text |
| listing\_status | text |
| notes | text |
| postcode\_district | text |
| price\_per\_month | double precision |
| room\_flat\_type | text |
| source | text |
| url | text |

## RoomReview London postcode snapshot / Districts

20 total rows · 10 sampled · Output revision 5
Published: 2026-11-30T15:59:59.562057Z · Producing pipeline version: 4

[CSV sample](outputs/647aab123053/districts-9e03ae84a741/sample.csv) · [JSON sample](outputs/647aab123053/districts-9e03ae84a741/sample.json) · [Schema](outputs/647aab123053/districts-9e03ae84a741/schema.json)

| boundary\_source | crime\_caveat | crime\_count | crime\_month | latitude | longitude | nearest\_station | nearest\_station\_distance\_metres |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [https://en\.wikipedia\.org/w/index\.php?title=Template:Attached\_KML/London\_postal\_district&amp;action=raw](<https://en.wikipedia.org/w/index.php?title=Template:Attached_KML/London_postal_district&amp;action=raw>) | Anonymised point counts in approximate district boundary, not a population\-adjusted safety score | 672 | 2026\-09 | 51\.4687546227899 | \-0\.1628347478716436 | Clapham Junction Rail Station | 715 |
| [https://en\.wikipedia\.org/w/index\.php?title=Template:Attached\_KML/London\_postal\_district&amp;action=raw](<https://en.wikipedia.org/w/index.php?title=Template:Attached_KML/London_postal_district&amp;action=raw>) | Anonymised point counts in approximate district boundary, not a population\-adjusted safety score | 800 | 2026\-09 | 51\.50836909146338 | \-0\.2395878524390241 | Shepherd's Bush Market Underground Station | 915 |
| [https://en\.wikipedia\.org/w/index\.php?title=Template:Attached\_KML/London\_postal\_district&amp;action=raw](<https://en.wikipedia.org/w/index.php?title=Template:Attached_KML/London_postal_district&amp;action=raw>) | Anonymised point counts in approximate district boundary, not a population\-adjusted safety score | 771 | 2026\-09 | 51\.47282487792639 | \-0\.06555648662207367 | Peckham Rye Rail Station | 376 |
| [https://en\.wikipedia\.org/w/index\.php?title=Template:Attached\_KML/London\_postal\_district&amp;action=raw](<https://en.wikipedia.org/w/index.php?title=Template:Attached_KML/London_postal_district&amp;action=raw>) | Anonymised point counts in approximate district boundary, not a population\-adjusted safety score | 2184 | 2026\-09 | 51\.49916188496029 | \-0\.0914379203187253 | Borough Underground Station | 295 |
| [https://en\.wikipedia\.org/w/index\.php?title=Template:Attached\_KML/London\_postal\_district&amp;action=raw](<https://en.wikipedia.org/w/index.php?title=Template:Attached_KML/London_postal_district&amp;action=raw>) | Anonymised point counts in approximate district boundary, not a population\-adjusted safety score | 538 | 2026\-09 | 51\.56252206672605 | \-0\.07662591459074716 | Stoke Newington Rail Station | 419 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| boundary\_source | text |
| crime\_caveat | text |
| crime\_count | integer |
| crime\_month | text |
| latitude | double precision |
| longitude | double precision |
| nearest\_station | text |
| nearest\_station\_distance\_metres | integer |
| planning\_coverage | text |
| planning\_rows | integer |
| point\_source | text |
| postcode\_district | text |
| rental\_rows | integer |
| snapshot\_date | text |

## RoomReview London postcode snapshot / Crime by category

280 total rows · 50 sampled · Output revision 5
Published: 2026-11-30T15:59:59.562057Z · Producing pipeline version: 4

[CSV sample](outputs/647aab123053/crime-by-category-d9720c8787a4/sample.csv) · [JSON sample](outputs/647aab123053/crime-by-category-d9720c8787a4/sample.json) · [Schema](outputs/647aab123053/crime-by-category-d9720c8787a4/schema.json)

| category | category\_name | crime\_count | geography\_basis | month | postcode\_district | snapshot\_date | source |
| --- | --- | --- | --- | --- | --- | --- | --- |
| criminal\-damage\-arson | Criminal damage and arson | 1 | District polygon from Wikipedia London postal district KML; anonymised police locations | 2026\-09 | N16 | 2026\-11\-07 | police\.uk |
| bicycle\-theft | Bicycle theft | 37 | District polygon from Wikipedia London postal district KML; anonymised police locations | 2026\-09 | E1 | 2026\-11\-07 | police\.uk |
| other\-crime | Other crime | 7 | Anonymised street locations within the approximate postcode district polygon from the recorded London district KML; full polygon submitted by POST\. Not a population\-adjusted safety score\. | 2026\-09 | W12 | 2026\-11\-09 | police\.uk |
| bicycle\-theft | Bicycle theft | 31 | Anonymised street locations within the approximate postcode district polygon from the recorded London district KML; full polygon submitted by POST\. Not a population\-adjusted safety score\. | 2026\-09 | E3 | 2026\-11\-09 | police\.uk |
| public\-order | Public order | 36 | Anonymised street locations within the approximate postcode district polygon from the recorded London district KML; full polygon submitted by POST\. Not a population\-adjusted safety score\. | 2026\-09 | SE5 | 2026\-11\-09 | police\.uk |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| category | text |
| category\_name | text |
| crime\_count | integer |
| geography\_basis | text |
| month | text |
| postcode\_district | text |
| snapshot\_date | text |
| source | text |
| url | text |

## RoomReview London postcode snapshot / Nearest stations

60 total rows · 10 sampled · Output revision 5
Published: 2026-11-30T15:59:59.562057Z · Producing pipeline version: 4

[CSV sample](outputs/647aab123053/nearest-stations-8a81321fc7c5/sample.csv) · [JSON sample](outputs/647aab123053/nearest-stations-8a81321fc7c5/sample.json) · [Schema](outputs/647aab123053/nearest-stations-8a81321fc7c5/schema.json)

| distance\_basis | distance\_metres | latitude | lines | longitude | modes | origin\_latitude | origin\_longitude |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Straight\-line distance from postcodes\.io district representative point; nearest station component; hubs consolidated | 915 | 51\.505579 | Circle, Hammersmith &amp; City | \-0\.226375 | tube | 51\.50836909146338 | \-0\.2395878524390241 |
| Straight\-line distance from postcodes\.io district representative point; nearest station component; hubs consolidated | 1254 | 51\.453305 | Southeastern, Thameslink | \-0\.102289 | national\-rail | 51\.4492765880077 | \-0\.1197856740812381 |
| Straight\-line distance from postcodes\.io district representative point; nearest station component; hubs consolidated | 346 | 51\.534679 | Northern | \-0\.138789 | tube | 51\.53339879746855 | \-0\.1438461097046407 |
| Straight\-line distance from postcodes\.io district representative point; nearest station component; hubs consolidated | 706 | 51\.465135 | Northern | \-0\.130016 | tube | 51\.46096101609436 | \-0\.136460631974249 |
| Straight\-line distance from postcodes\.io district representative point; nearest station component; hubs consolidated | 740 | 51\.522667 | DLR | \-0\.017615 | dlr | 51\.52810162670058 | \-0\.02482506972789116 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| distance\_basis | text |
| distance\_metres | integer |
| latitude | double precision |
| lines | text |
| longitude | double precision |
| modes | text |
| origin\_latitude | double precision |
| origin\_longitude | double precision |
| postcode\_district | text |
| rank | integer |
| snapshot\_date | text |
| source | text |
| station\_id | text |
| station\_name | text |
| url | text |

## RoomReview London postcode snapshot / Planning

430 total rows · 50 sampled · Output revision 5
Published: 2026-11-30T15:59:59.562057Z · Producing pipeline version: 4

[CSV sample](outputs/647aab123053/planning-21cc30509578/sample.csv) · [JSON sample](outputs/647aab123053/planning-21cc30509578/sample.json) · [Schema](outputs/647aab123053/planning-21cc30509578/schema.json)

| address | council | date | date\_type | description | description\_truncated | first\_seen | postcode\_district |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 46, Kendal Street, W2 2BU | Westminster | 2026\-11\-12 | validated | Change of use of existing HMO \(Sui Generis\) to C1 Serviced Apartments \(retrospective\) | False | 2026\-11\-30 | W2 |
| London Zoo, Outer Circle, NW1 4RY | Westminster | 2026\-11\-27 | validated | Tree works in accordance with the submitted schedule dated 27\.11\.2025 \- High Priority Works | False | 2026\-11\-30 | NW1 |
| 61\-65 Camberwell School Of Arts And Crafts, 61, 65, Peckham Road, SE5 8UF | Southwark | 2026\-11\-18 | validated | To install a Cat ladder and edge protection to a section of first floor pitched roof to the north elevation of Block D of Camberwell School of Arts\. | False | 2026\-11\-30 | SE5 |
| 14, Moscow Road, W2 4BT | Westminster | 2026\-11\-10 | validated | Notification for prior approval of the change of use of the first floor of no\. 14 Moscow Road from Class E to one self\-contained residential unit \(Class C3\) under the Town and Country Planning \(General Permitted Development\) \(England\) Order 2015 \(as amended\) | False | 2026\-11\-30 | W2 |
| Duke Of York, 47, 48, Borough Road, SE1 1DR | Southwark | 2026\-11\-10 | validated | Display of illuminated and non\-illuminated signs to the exterior of the building comprising Sign A, two pictorial signs with brackets, linolites and drop panels; Sign B, one signwritten house name; Sign C, two signwritten secondary text signs; and Sign H, one signwritten house number\. | False | 2026\-11\-30 | SE1 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| address | text |
| council | text |
| date | text |
| date\_type | text |
| description | text |
| description\_truncated | boolean |
| first\_seen | text |
| postcode\_district | text |
| reference | text |
| status | text |
| url | text |

## RoomReview London postcode snapshot / Coverage

160 total rows · 50 sampled · Output revision 5
Published: 2026-11-30T15:59:59.562057Z · Producing pipeline version: 4

[CSV sample](outputs/647aab123053/coverage-523487a5de21/sample.csv) · [JSON sample](outputs/647aab123053/coverage-523487a5de21/sample.json) · [Schema](outputs/647aab123053/coverage-523487a5de21/schema.json)

| data\_type | notes | postcode\_district | rows | snapshot\_date | source | source\_url | status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| rentals | 95239185: Current price or availability unconfirmed; 94623813: No verified primary advert evidence; 95266620: Current price or availability unconfirmed | N1 | 4 | 2026\-11\-30 | Rightmove | [https://www\.rightmove\.co\.uk/property\-to\-rent/N1\.html](<https://www.rightmove.co.uk/property-to-rent/N1.html>) | partial |
| crime categories | September 2026; 14 categories including measured zeros within approximate full KML district polygon\. Anonymised locations, not a safety ranking\. | SW2 | 14 | 2026\-11\-09 | police\.uk | [https://data\.police\.uk/api/crimes\-street/all\-crime](<https://data.police.uk/api/crimes-street/all-crime>) | collected |
| rentals | 18513236: Room price basis unconfirmed; 15770868: Room price basis unconfirmed; 2388051: Room price basis unconfirmed; 18490260: Room price basis unconfirmed | E1 | 4 | 2026\-11\-30 | SpareRoom | [https://www\.spareroom\.co\.uk/flatshare/london/london\_e1](<https://www.spareroom.co.uk/flatshare/london/london_e1>) | partial |
| planning | New validated applications matched by full postcode\. Missing postcodes cannot be assigned\. | N7 | 13 | 2026\-11\-30 | GLA | [https://planninglondondatahub\.london\.gov\.uk/](<https://planninglondondatahub.london.gov.uk/>) | checked |
| planning | New registrations supplement the GLA validation feed\. Matches use address postcodes\. | E14 | 0 | 2026\-11\-30 | Camden register | [https://opendata\.camden\.gov\.uk/resource/2eiu\-s2cw\.json](<https://opendata.camden.gov.uk/resource/2eiu-s2cw.json>) | checked |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| data\_type | text |
| notes | text |
| postcode\_district | text |
| rows | integer |
| snapshot\_date | text |
| source | text |
| source\_url | text |
| status | text |

## RoomReview London postcode snapshot / Changes since 9 Nov

845 total rows · 50 sampled · Output revision 5
Published: 2026-11-30T15:59:59.562057Z · Producing pipeline version: 4

[CSV sample](outputs/647aab123053/changes-since-9-nov-415d731490c3/sample.csv) · [JSON sample](outputs/647aab123053/changes-since-9-nov-415d731490c3/sample.json) · [Schema](outputs/647aab123053/changes-since-9-nov-415d731490c3/schema.json)

| change\_type | evidence | new\_rent\_pcm | old\_rent\_pcm | postcode\_district | record\_id | source | url |
| --- | --- | --- | --- | --- | --- | --- | --- |
| new advert | New to the sampled adverts | 12500 | None | W2 | 65594912 | Zoopla | [https://www\.zoopla\.co\.uk/to\-rent/details/65594912/](<https://www.zoopla.co.uk/to-rent/details/65594912/>) |
| new planning record | Validated 2026\-11\-12 | None | None | N1 | P2026/3016/OBS | Islington | [https://planningdata\.london\.gov\.uk/api\-guest/applications/\_source/Islington\-P2026\_3016\_OBS](<https://planningdata.london.gov.uk/api-guest/applications/_source/Islington-P2026_3016_OBS>) |
| inconclusive check | Current price or availability unconfirmed | None | 3150 | SW2 | 95024253 | Rightmove | [https://www\.rightmove\.co\.uk/properties/95024253](<https://www.rightmove.co.uk/properties/95024253>) |
| new planning record | Validated 2026\-11\-18 | None | None | SE5 | 26/AP/3399 | Southwark | [https://planningdata\.london\.gov\.uk/api\-guest/applications/\_source/Southwark\-26\_AP\_3399](<https://planningdata.london.gov.uk/api-guest/applications/_source/Southwark-26_AP_3399>) |
| new advert | New to the sampled adverts | 3100 | None | E3 | 95969331 | Rightmove | [https://www\.rightmove\.co\.uk/properties/95969331](<https://www.rightmove.co.uk/properties/95969331>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| change\_type | text |
| evidence | text |
| new\_rent\_pcm | double precision |
| old\_rent\_pcm | double precision |
| postcode\_district | text |
| record\_id | text |
| source | text |
| url | text |

## RoomReview London postcode snapshot / Change counts

7 total rows · 7 sampled · Output revision 5
Published: 2026-11-30T15:59:59.562057Z · Producing pipeline version: 4

[CSV sample](outputs/647aab123053/change-counts-0730074a23aa/sample.csv) · [JSON sample](outputs/647aab123053/change-counts-0730074a23aa/sample.json) · [Schema](outputs/647aab123053/change-counts-0730074a23aa/schema.json)

| change\_type | count |
| --- | --- |
| inconclusive check | 146 |
| rent change | 24 |
| new planning record | 375 |
| unchanged | 43 |
| advert no longer shown | 27 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| change\_type | text |
| count | integer |

## How the pipeline works

```mermaid
flowchart LR
  n0["jobs"]
  n1["live"]
  n2["totals"]
  n3["worksheets"]
  n4["Rentals"]
  n5["Districts"]
  n6["Crime by category"]
  n7["Nearest stations"]
  n8["Planning"]
  n9["Coverage"]
  n10["Changes since 9 Nov"]
  n11["Change counts"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
  n3 --> n11
  n3 --> n10
  n3 --> n9
  n3 --> n6
  n3 --> n5
  n3 --> n7
  n3 --> n8
  n3 --> n4
```

- **jobs**: Prepare checks for the same districts and rental websites as the November sample\.
- **live**: Read logged\-out rental results, verify earlier adverts and collect newly validated planning applications\.
- **totals**: Update each district summary to match the observed sample\.
- **worksheets**: Publish live observations, dated context, verified changes and counts\.
- **Rentals**: Live rental observations with source evidence\.
- **Districts**: One\-off saved districts observations and their documented source coverage\.
- **Crime by category**: One\-off saved crime by category observations and their documented source coverage\.
- **Nearest stations**: One\-off saved nearest stations observations and their documented source coverage\.
- **Planning**: One\-off saved planning observations and their documented source coverage\.
- **Coverage**: One\-off saved coverage observations and their documented source coverage\.
- **Changes since 9 Nov**: Verified changes from the November baseline\.
- **Change counts**: Totals for each change type\.

## Version history

- 2026-11-08T07:58:47.142619Z: v1: Added the missing one\-off pipeline for the collected RoomReview sample\. It validates and republishes the six saved worksheets with their source coverage and planning gaps\.
- 2026-11-08T08:04:53.427825Z: v2: Corrected NW1’s nearest stations by excluding a bus\-only stop and including Euston\. All ten districts now use rail, Underground or DLR services when ranking station hubs\.
- 2026-11-09T12:53:59.756125Z: v3: Expanded the one\-off sample to 240 real rental adverts across twenty London postcode districts, with the same columns and extended crime, station and planning data\. Preserves original observations and records remaining unknown details and planning limitations\.
- 2026-11-30T15:13:33.040320Z: v4: Keep whole\-property rents separate from room rents and record uncertain matches without interrupting collection\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/roomreview-london-postcode-sample-c52c262c0d84?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
