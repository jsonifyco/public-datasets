# Google US Paid Search

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Google US paid search dataset covering text ads and Shopping listings\.

[Get the full dataset for free](https://www.jsonify.com/datasets/google-us-weekly-paid-search-9accf80e8757?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 4
- Last published: 2026-12-04T17:57:05.520561Z

## The brief

> I need this data: Google US paid search dataset covering text ads and Shopping listings\.

Summary from the public dataset description.

## Google US paid search observations / text\_ads

327 total rows · 50 sampled · Output revision 6
Published: 2026-12-04T17:57:05.520561Z · Producing pipeline version: 4

[CSV sample](outputs/53ce068c513e/text-ads-74d560e8a207/sample.csv) · [JSON sample](outputs/53ce068c513e/text-ads-74d560e8a207/sample.json) · [Schema](outputs/53ce068c513e/text-ads-74d560e8a207/schema.json)

| advertiser\_domain | collected\_at | description | display\_url | headline | keyword | position\_block | position\_rank |
| --- | --- | --- | --- | --- | --- | --- | --- |
| chicagotribune\.com | 2026\-11\-24T14:11:08\.164789\+00:00 | We Compared TurboBlaze 6 QT Air Fryer 9\-in\-1 vs Air Fryer 9\-in\-1 vs\.\.\. Read more | [https://reviews\.chicagotribune\.com](<https://reviews.chicagotribune.com>) › air\_fryers | 5 Best Air Fryers 2026 \- There's One Clear Winner Now | air fryer | top | 1 |
| amazon\.com | 2026\-11\-24T14:17:03\.831646\+00:00 | Shop the official VIOFO store for 4K dash cams with Sony STARVIS 2 sensors\. Read more | [https://www\.amazon\.com](<https://www.amazon.com>) › viofo › dash\-cam | Best Dash Cam Official Site \- VIOFO Black Friday Deals | dash cam | top | 2 |
| consumerchoicereport\.com | 2026\-11\-24T14:15:35\.839766\+00:00 | Compare 2026's Top 5 Weighted Blankets\. Test Results, Rankings &amp; Clear Winner\. Read more | [https://www\.consumerchoicereport\.com](<https://www.consumerchoicereport.com>) | Top 5 Weighted Blankets \(2026\) \- Don't Waste Your Money | weighted blanket | top | 1 |
| flexispot\.com | 2026\-11\-16T14:01:22\.423085\+00:00 | Alternate between sitting and standing to boost productivity and reduce daily\.\.\. | [https://www\.flexispot\.com](<https://www.flexispot.com>) | FlexiSpot Standing Desks \- Black Friday Sale | standing desk | top | 3 |
| amazon\.com | 2026\-12\-04T17:54:00\.036567\+00:00 | Find deals and compare prices on weighted blanket at Amazon\.com | [https://www\.amazon\.com](<https://www.amazon.com>) | Low Prices Weighted Blanket \- Shop Weighted Blanket on\.\.\. | weighted blanket | top | 3 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| advertiser\_domain | text |
| collected\_at | text |
| description | text |
| display\_url | text |
| headline | text |
| keyword | text |
| position\_block | text |
| position\_rank | bigint |
| sitelinks\_offers\_text | text |

## Google US paid search observations / shopping\_ads

733 total rows · 50 sampled · Output revision 6
Published: 2026-12-04T17:57:05.520561Z · Producing pipeline version: 4

[CSV sample](outputs/53ce068c513e/shopping-ads-21f812a8c390/sample.csv) · [JSON sample](outputs/53ce068c513e/shopping-ads-21f812a8c390/sample.json) · [Schema](outputs/53ce068c513e/shopping-ads-21f812a8c390/schema.json)

| collected\_at | currency | keyword | merchant | original\_price | price | product\_title | rank |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2026\-12\-04T17:52:32\.840337\+00:00 | USD | yoga mat | DICK'S Sporting Goods | None | 24\.99 | Gaiam 10mm Fitness Mat, Purple | 8 |
| 2026\-11\-14T21:19:58\.249590\+00:00 | USD | air fryer | Kroger | None | 34\.99 | Chefman TurboFry Touch 6\-Quart Easy\-View Air Fryer \- Thanksgiving Essentials | 7 |
| 2026\-11\-14T21:46:39\.759306\+00:00 | USD | carry on luggage | NOBL Travel | None | 289 | Silver Carry On Luggage \- 20\.5" Best Multi Functional Carry On Suitcase with Polycarbonate Shell &amp; Battery Charger with Capacity 35L by NOBL Travel | 1 |
| 2026\-12\-04T17:33:10\.078158\+00:00 | USD | standing desk | ModernMate | None | 269 | 48\-Inch Electric Standing Desk with Drawers \| ModernMate | 8 |
| 2026\-11\-24T14:18:14\.089841\+00:00 | USD | portable power station | UDPower | None | 579\.99 | 1200W Portable power Station for Camping \| 1200W Solar Generator for RV Camping | 6 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| collected\_at | text |
| currency | text |
| keyword | text |
| merchant | text |
| original\_price | double precision |
| price | double precision |
| product\_title | text |
| rank | integer |
| rating | double precision |
| review\_count | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["keywords"]
  n1["collect"]
  n2["tables"]
  n3["text#95;ads"]
  n4["shopping#95;ads"]
  n0 --> n1
  n1 --> n2
  n2 --> n4
  n2 --> n3
```

- **keywords**: Use the fixed list of twenty US English search terms\.
- **collect**: Read the first Google US desktop results page and retain only marked paid text and Shopping ads\.
- **tables**: Separate paid text ads from paid Shopping listings\.
- **text\_ads**: One paid text ad per keyword and collection\.
- **shopping\_ads**: One paid Shopping listing per keyword and collection\.

## Version history

- 2026-11-14T21:18:08.531796Z: v1: Create weekly historical Google US paid\-search observations for the twenty requested keywords, with separate text and Shopping tables\.
- 2026-11-14T21:27:20.750584Z: v2: Check a second US desktop search when an ad category is absent, improving keyword coverage while keeping existing observations\.
- 2026-11-14T21:37:27.157497Z: v3: Correct US location handling, collect keywords sequentially, and recover blocked or incomplete captures with a bounded second attempt\.
- 2026-11-16T14:12:27.405556Z: v4: Keep successfully collected ads when checking a second page capture for a missing ad category\.

## Recorded repairs

- 2026-11-16T14:06:09.304962Z: no change
- 2026-11-16T14:06:32.078655Z: repaired
- 2026-11-16T14:09:59.699018Z: no change
- 2026-11-16T14:12:38.704940Z: repaired
- 2026-11-16T14:17:16.483454Z: no change
- 2026-11-16T14:18:57.367948Z: repaired
- 2026-11-16T14:22:20.514671Z: no change
- 2026-11-16T14:22:26.927111Z: repaired
- 2026-11-16T14:24:43.338371Z: repaired
- 2026-11-23T14:04:41.051648Z: no change
- 2026-11-23T14:08:27.421824Z: no change
- 2026-11-23T14:08:34.122818Z: repaired
- 2026-11-23T14:10:56.216946Z: no change
- 2026-11-23T14:14:04.826196Z: no change
- 2026-11-23T14:23:17.277093Z: repair failed
- 2026-11-23T14:25:03.083689Z: temporary blocker
- 2026-11-23T14:25:28.487076Z: temporary blocker
- 2026-11-23T14:26:17.724637Z: no change
- 2026-11-23T14:31:02.354938Z: temporary blocker
- 2026-11-24T14:06:41.373777Z: no change
- 2026-11-24T14:08:35.795823Z: repaired
- 2026-11-24T14:20:54.298512Z: no change
- 2026-11-24T14:21:12.451363Z: repaired
- 2026-11-24T14:23:36.700506Z: repaired
- 2026-11-30T14:05:05.691616Z: no change
- 2026-11-30T14:05:38.020851Z: repaired
- 2026-11-30T14:08:52.664315Z: no change
- 2026-11-30T14:11:07.105083Z: repaired
- 2026-11-30T14:14:17.893972Z: no change
- 2026-11-30T14:16:45.609178Z: repair failed
- 2026-12-01T14:17:26.783592Z: no change
- 2026-12-01T14:17:45.750563Z: repaired
- 2026-12-01T14:28:40.810519Z: no change
- 2026-12-01T14:30:01.889689Z: repaired
- 2026-12-01T14:31:43.006167Z: no change
- 2026-12-01T14:33:51.615813Z: no change
- 2026-12-01T14:37:07.860554Z: no change
- 2026-12-02T14:38:03.605133Z: no change
- 2026-12-02T14:40:21.910173Z: temporary blocker
- 2026-12-03T17:16:58.333969Z: no change
- 2026-12-03T17:17:44.478930Z: repaired
- 2026-12-03T17:20:24.733478Z: repaired
- 2026-12-03T17:21:06.774835Z: repaired
- 2026-12-03T17:27:07.741645Z: repaired
- 2026-12-03T17:28:52.553545Z: repaired
- 2026-12-04T17:30:06.793377Z: no change
- 2026-12-04T17:31:53.231865Z: repaired
- 2026-12-04T17:44:16.106603Z: repaired
- 2026-12-04T17:49:53.817163Z: repaired
- 2026-12-04T17:50:08.800911Z: repaired
[More history on the dataset page](https://www.jsonify.com/datasets/google-us-weekly-paid-search-9accf80e8757#history)

[Get the full dataset for free](https://www.jsonify.com/datasets/google-us-weekly-paid-search-9accf80e8757?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
