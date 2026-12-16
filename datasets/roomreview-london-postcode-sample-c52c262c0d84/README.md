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

| address | price\_per\_month | currency | postcode\_district | url | source | room\_flat\_type | bedrooms |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Flat 2, Caledonian Road, N7 9RN | 3000 | GBP | N7 | [https://www\.zoopla\.co\.uk/to\-rent/details/74804287/](<https://www.zoopla.co.uk/to-rent/details/74804287/>) | Zoopla | Flat | 2 |
| Meath Crescent, Leamore Court E2 | 2250 | GBP | E2 | [https://www\.zoopla\.co\.uk/to\-rent/details/74779205/](<https://www.zoopla.co.uk/to-rent/details/74779205/>) | Zoopla | flat | 2 |
| Finsbury Park N4 | 900 | GBP | N4 | [https://www\.spareroom\.co\.uk/flatshare/london/finsbury\_park/17325262](<https://www.spareroom.co.uk/flatshare/london/finsbury_park/17325262>) | SpareRoom | Double room | None |
| Explorer Court, 5 Newport Avenue, London, E14 | 1500 | GBP | E14 | [https://www\.rightmove\.co\.uk/properties/94753959](<https://www.rightmove.co.uk/properties/94753959>) | Rightmove | Flat | 1 |
| Kimberley Avenue, London, SE15 | 2200 | GBP | SE15 | [https://www\.rightmove\.co\.uk/properties/95512242](<https://www.rightmove.co.uk/properties/95512242>) | Rightmove | House | 2 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| address | text |
| price\_per\_month | double precision |
| currency | text |
| postcode\_district | text |
| url | text |
| source | text |
| room\_flat\_type | text |
| bedrooms | integer |
| bills\_included | boolean |
| available\_from | text |
| availability\_text | text |
| furnished | text |
| agent\_landlord\_type | text |
| listing\_status | text |
| first\_seen | text |
| first\_seen\_meaning | text |
| notes | text |
| evidence | text |
| listing\_id | text |

## RoomReview London postcode snapshot / Districts

20 total rows · 10 sampled · Output revision 5
Published: 2026-11-30T15:59:59.562057Z · Producing pipeline version: 4

[CSV sample](outputs/647aab123053/districts-9e03ae84a741/sample.csv) · [JSON sample](outputs/647aab123053/districts-9e03ae84a741/sample.json) · [Schema](outputs/647aab123053/districts-9e03ae84a741/schema.json)

| postcode\_district | nearest\_station | crime\_count | nearest\_station\_distance\_metres | rental\_rows | crime\_month | crime\_caveat | planning\_rows |
| --- | --- | --- | --- | --- | --- | --- | --- |
| SW11 | Clapham Junction Rail Station | 672 | 715 | 12 | 2026\-09 | Anonymised point counts in approximate district boundary, not a population\-adjusted safety score | 1 |
| W12 | Shepherd's Bush Market Underground Station | 800 | 915 | 12 | 2026\-09 | Anonymised point counts in approximate district boundary, not a population\-adjusted safety score | 24 |
| SE15 | Peckham Rye Rail Station | 771 | 376 | 12 | 2026\-09 | Anonymised point counts in approximate district boundary, not a population\-adjusted safety score | 44 |
| SE1 | Borough Underground Station | 2184 | 295 | 12 | 2026\-09 | Anonymised point counts in approximate district boundary, not a population\-adjusted safety score | 47 |
| N16 | Stoke Newington Rail Station | 538 | 419 | 12 | 2026\-09 | Anonymised point counts in approximate district boundary, not a population\-adjusted safety score | 3 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| postcode\_district | text |
| nearest\_station | text |
| crime\_count | integer |
| nearest\_station\_distance\_metres | integer |
| rental\_rows | integer |
| crime\_month | text |
| crime\_caveat | text |
| planning\_rows | integer |
| planning\_coverage | text |
| latitude | double precision |
| longitude | double precision |
| snapshot\_date | text |
| point\_source | text |
| boundary\_source | text |

## RoomReview London postcode snapshot / Crime by category

280 total rows · 50 sampled · Output revision 5
Published: 2026-11-30T15:59:59.562057Z · Producing pipeline version: 4

[CSV sample](outputs/647aab123053/crime-by-category-d9720c8787a4/sample.csv) · [JSON sample](outputs/647aab123053/crime-by-category-d9720c8787a4/sample.json) · [Schema](outputs/647aab123053/crime-by-category-d9720c8787a4/schema.json)

| category\_name | postcode\_district | crime\_count | month | url | source | geography\_basis | snapshot\_date |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Criminal damage and arson | N16 | 1 | 2026\-09 | [https://data\.police\.uk/api/crimes\-street/all\-crime](<https://data.police.uk/api/crimes-street/all-crime>) | police\.uk | District polygon from Wikipedia London postal district KML; anonymised police locations | 2026\-11\-07 |
| Bicycle theft | E1 | 37 | 2026\-09 | [https://data\.police\.uk/api/crimes\-street/all\-crime](<https://data.police.uk/api/crimes-street/all-crime>) | police\.uk | District polygon from Wikipedia London postal district KML; anonymised police locations | 2026\-11\-07 |
| Other crime | W12 | 7 | 2026\-09 | [https://data\.police\.uk/api/crimes\-street/all\-crime](<https://data.police.uk/api/crimes-street/all-crime>) | police\.uk | Anonymised street locations within the approximate postcode district polygon from the recorded London district KML; full polygon submitted by POST\. Not a population\-adjusted safety score\. | 2026\-11\-09 |
| Bicycle theft | E3 | 31 | 2026\-09 | [https://data\.police\.uk/api/crimes\-street/all\-crime](<https://data.police.uk/api/crimes-street/all-crime>) | police\.uk | Anonymised street locations within the approximate postcode district polygon from the recorded London district KML; full polygon submitted by POST\. Not a population\-adjusted safety score\. | 2026\-11\-09 |
| Public order | SE5 | 36 | 2026\-09 | [https://data\.police\.uk/api/crimes\-street/all\-crime](<https://data.police.uk/api/crimes-street/all-crime>) | police\.uk | Anonymised street locations within the approximate postcode district polygon from the recorded London district KML; full polygon submitted by POST\. Not a population\-adjusted safety score\. | 2026\-11\-09 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| category\_name | text |
| postcode\_district | text |
| crime\_count | integer |
| month | text |
| url | text |
| source | text |
| geography\_basis | text |
| snapshot\_date | text |
| category | text |

## RoomReview London postcode snapshot / Nearest stations

60 total rows · 10 sampled · Output revision 5
Published: 2026-11-30T15:59:59.562057Z · Producing pipeline version: 4

[CSV sample](outputs/647aab123053/nearest-stations-8a81321fc7c5/sample.csv) · [JSON sample](outputs/647aab123053/nearest-stations-8a81321fc7c5/sample.json) · [Schema](outputs/647aab123053/nearest-stations-8a81321fc7c5/schema.json)

| station\_name | postcode\_district | distance\_metres | rank | url | modes | lines | distance\_basis |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Shepherd's Bush Market Underground Station | W12 | 915 | 1 | [https://api\.tfl\.gov\.uk/StopPoint?lat=51\.50836909146338&amp;lon=\-0\.23958785243902414&amp;stopTypes=NaptanMetroStation%2CNaptanRailStation&amp;radius=3000](<https://api.tfl.gov.uk/StopPoint?lat=51.50836909146338&amp;lon=-0.23958785243902414&amp;stopTypes=NaptanMetroStation%2CNaptanRailStation&amp;radius=3000>) | tube | Circle, Hammersmith &amp; City | Straight\-line distance from postcodes\.io district representative point; nearest station component; hubs consolidated |
| Herne Hill Rail Station | SW2 | 1254 | 1 | [https://api\.tfl\.gov\.uk/StopPoint?lat=51\.4492765880077&amp;lon=\-0\.11978567408123807&amp;stopTypes=NaptanMetroStation%2CNaptanRailStation&amp;radius=3000](<https://api.tfl.gov.uk/StopPoint?lat=51.4492765880077&amp;lon=-0.11978567408123807&amp;stopTypes=NaptanMetroStation%2CNaptanRailStation&amp;radius=3000>) | national\-rail | Southeastern, Thameslink | Straight\-line distance from postcodes\.io district representative point; nearest station component; hubs consolidated |
| Mornington Crescent Underground Station | NW1 | 346 | 1 | [https://api\.tfl\.gov\.uk/StopPoint?lat=51\.53339879746855&amp;lon=\-0\.1438461097046407&amp;stopTypes=NaptanMetroStation%2CNaptanRailStation&amp;radius=3000](<https://api.tfl.gov.uk/StopPoint?lat=51.53339879746855&amp;lon=-0.1438461097046407&amp;stopTypes=NaptanMetroStation%2CNaptanRailStation&amp;radius=3000>) | tube | Northern | Straight\-line distance from postcodes\.io district representative point; nearest station component; hubs consolidated |
| Clapham North Underground Station | SW4 | 706 | 3 | [https://api\.tfl\.gov\.uk/StopPoint?lat=51\.46096101609436&amp;lon=\-0\.13646063197424896&amp;stopTypes=NaptanMetroStation%2CNaptanRailStation&amp;radius=3000](<https://api.tfl.gov.uk/StopPoint?lat=51.46096101609436&amp;lon=-0.13646063197424896&amp;stopTypes=NaptanMetroStation%2CNaptanRailStation&amp;radius=3000>) | tube | Northern | Straight\-line distance from postcodes\.io district representative point; nearest station component; hubs consolidated |
| Devons Road DLR Station | E3 | 740 | 3 | [https://api\.tfl\.gov\.uk/StopPoint?lat=51\.528101626700575&amp;lon=\-0\.02482506972789116&amp;stopTypes=NaptanMetroStation%2CNaptanRailStation&amp;radius=3000](<https://api.tfl.gov.uk/StopPoint?lat=51.528101626700575&amp;lon=-0.02482506972789116&amp;stopTypes=NaptanMetroStation%2CNaptanRailStation&amp;radius=3000>) | dlr | DLR | Straight\-line distance from postcodes\.io district representative point; nearest station component; hubs consolidated |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| station\_name | text |
| postcode\_district | text |
| distance\_metres | integer |
| rank | integer |
| url | text |
| modes | text |
| lines | text |
| distance\_basis | text |
| latitude | double precision |
| longitude | double precision |
| origin\_latitude | double precision |
| origin\_longitude | double precision |
| source | text |
| snapshot\_date | text |
| station\_id | text |

## RoomReview London postcode snapshot / Planning

430 total rows · 50 sampled · Output revision 5
Published: 2026-11-30T15:59:59.562057Z · Producing pipeline version: 4

[CSV sample](outputs/647aab123053/planning-21cc30509578/sample.csv) · [JSON sample](outputs/647aab123053/planning-21cc30509578/sample.json) · [Schema](outputs/647aab123053/planning-21cc30509578/schema.json)

| description | address | council | date | reference | status | date\_type | url |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Change of use of existing HMO \(Sui Generis\) to C1 Serviced Apartments \(retrospective\) | 46, Kendal Street, W2 2BU | Westminster | 2026\-11\-12 | 26/07730/FULL | Application Under Consideration | validated | [https://planningdata\.london\.gov\.uk/api\-guest/applications/\_source/Westminster\-26\_07730\_FULL](<https://planningdata.london.gov.uk/api-guest/applications/_source/Westminster-26_07730_FULL>) |
| Tree works in accordance with the submitted schedule dated 27\.11\.2025 \- High Priority Works | London Zoo, Outer Circle, NW1 4RY | Westminster | 2026\-11\-27 | 25/09386/TCA | No Objection to Proposal \(OBS only\) | validated | [https://planningdata\.london\.gov\.uk/api\-guest/applications/\_source/Westminster\-25\_09386\_TCA](<https://planningdata.london.gov.uk/api-guest/applications/_source/Westminster-25_09386_TCA>) |
| To install a Cat ladder and edge protection to a section of first floor pitched roof to the north elevation of Block D of Camberwell School of Arts\. | 61\-65 Camberwell School Of Arts And Crafts, 61, 65, Peckham Road, SE5 8UF | Southwark | 2026\-11\-18 | 26/AP/3268 | Application Under Consideration | validated | [https://planningdata\.london\.gov\.uk/api\-guest/applications/\_source/Southwark\-26\_AP\_3268](<https://planningdata.london.gov.uk/api-guest/applications/_source/Southwark-26_AP_3268>) |
| Notification for prior approval of the change of use of the first floor of no\. 14 Moscow Road from Class E to one self\-contained residential unit \(Class C3\) under the Town and Country Planning \(General Permitted Development\) \(England\) Order 2015 \(as amended\) | 14, Moscow Road, W2 4BT | Westminster | 2026\-11\-10 | 26/07646/P3JPA | Application Under Consideration | validated | [https://planningdata\.london\.gov\.uk/api\-guest/applications/\_source/Westminster\-26\_07646\_P3JPA](<https://planningdata.london.gov.uk/api-guest/applications/_source/Westminster-26_07646_P3JPA>) |
| Display of illuminated and non\-illuminated signs to the exterior of the building comprising Sign A, two pictorial signs with brackets, linolites and drop panels; Sign B, one signwritten house name; Sign C, two signwritten secondary text signs; and Sign H, one signwritten house number\. | Duke Of York, 47, 48, Borough Road, SE1 1DR | Southwark | 2026\-11\-10 | 26/AP/2294 | Application Under Consideration | validated | [https://planningdata\.london\.gov\.uk/api\-guest/applications/\_source/Southwark\-26\_AP\_2294](<https://planningdata.london.gov.uk/api-guest/applications/_source/Southwark-26_AP_2294>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| description | text |
| address | text |
| council | text |
| date | text |
| reference | text |
| status | text |
| date\_type | text |
| url | text |
| postcode\_district | text |
| first\_seen | text |
| description\_truncated | boolean |

## RoomReview London postcode snapshot / Coverage

160 total rows · 50 sampled · Output revision 5
Published: 2026-11-30T15:59:59.562057Z · Producing pipeline version: 4

[CSV sample](outputs/647aab123053/coverage-523487a5de21/sample.csv) · [JSON sample](outputs/647aab123053/coverage-523487a5de21/sample.json) · [Schema](outputs/647aab123053/coverage-523487a5de21/schema.json)

| postcode\_district | data\_type | status | source | source\_url | rows | snapshot\_date | notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| N1 | rentals | partial | Rightmove | [https://www\.rightmove\.co\.uk/property\-to\-rent/N1\.html](<https://www.rightmove.co.uk/property-to-rent/N1.html>) | 4 | 2026\-11\-30 | 95239185: Current price or availability unconfirmed; 94623813: No verified primary advert evidence; 95266620: Current price or availability unconfirmed |
| SW2 | crime categories | collected | police\.uk | [https://data\.police\.uk/api/crimes\-street/all\-crime](<https://data.police.uk/api/crimes-street/all-crime>) | 14 | 2026\-11\-09 | September 2026; 14 categories including measured zeros within approximate full KML district polygon\. Anonymised locations, not a safety ranking\. |
| E1 | rentals | partial | SpareRoom | [https://www\.spareroom\.co\.uk/flatshare/london/london\_e1](<https://www.spareroom.co.uk/flatshare/london/london_e1>) | 4 | 2026\-11\-30 | 18513236: Room price basis unconfirmed; 15770868: Room price basis unconfirmed; 2388051: Room price basis unconfirmed; 18490260: Room price basis unconfirmed |
| N7 | planning | checked | GLA | [https://planninglondondatahub\.london\.gov\.uk/](<https://planninglondondatahub.london.gov.uk/>) | 13 | 2026\-11\-30 | New validated applications matched by full postcode\. Missing postcodes cannot be assigned\. |
| E14 | planning | checked | Camden register | [https://opendata\.camden\.gov\.uk/resource/2eiu\-s2cw\.json](<https://opendata.camden.gov.uk/resource/2eiu-s2cw.json>) | 0 | 2026\-11\-30 | New registrations supplement the GLA validation feed\. Matches use address postcodes\. |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| postcode\_district | text |
| data\_type | text |
| status | text |
| source | text |
| source\_url | text |
| rows | integer |
| snapshot\_date | text |
| notes | text |

## RoomReview London postcode snapshot / Changes since 9 Nov

845 total rows · 50 sampled · Output revision 5
Published: 2026-11-30T15:59:59.562057Z · Producing pipeline version: 4

[CSV sample](outputs/647aab123053/changes-since-9-nov-415d731490c3/sample.csv) · [JSON sample](outputs/647aab123053/changes-since-9-nov-415d731490c3/sample.json) · [Schema](outputs/647aab123053/changes-since-9-nov-415d731490c3/schema.json)

| postcode\_district | change\_type | new\_rent\_pcm | old\_rent\_pcm | evidence | source | url | record\_id |
| --- | --- | --- | --- | --- | --- | --- | --- |
| W2 | new advert | 12500 | None | New to the sampled adverts | Zoopla | [https://www\.zoopla\.co\.uk/to\-rent/details/65594912/](<https://www.zoopla.co.uk/to-rent/details/65594912/>) | 65594912 |
| N1 | new planning record | None | None | Validated 2026\-11\-12 | Islington | [https://planningdata\.london\.gov\.uk/api\-guest/applications/\_source/Islington\-P2026\_3016\_OBS](<https://planningdata.london.gov.uk/api-guest/applications/_source/Islington-P2026_3016_OBS>) | P2026/3016/OBS |
| SW2 | inconclusive check | None | 3150 | Current price or availability unconfirmed | Rightmove | [https://www\.rightmove\.co\.uk/properties/95024253](<https://www.rightmove.co.uk/properties/95024253>) | 95024253 |
| SE5 | new planning record | None | None | Validated 2026\-11\-18 | Southwark | [https://planningdata\.london\.gov\.uk/api\-guest/applications/\_source/Southwark\-26\_AP\_3399](<https://planningdata.london.gov.uk/api-guest/applications/_source/Southwark-26_AP_3399>) | 26/AP/3399 |
| E3 | new advert | 3100 | None | New to the sampled adverts | Rightmove | [https://www\.rightmove\.co\.uk/properties/95969331](<https://www.rightmove.co.uk/properties/95969331>) | 95969331 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| postcode\_district | text |
| change\_type | text |
| new\_rent\_pcm | double precision |
| old\_rent\_pcm | double precision |
| evidence | text |
| source | text |
| url | text |
| record\_id | text |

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
