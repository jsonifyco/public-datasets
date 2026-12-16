# European Console Resale Prices

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Console price observations with condition, sale status, model\-matching details, source links and euro\-converted prices\.

[Get the full dataset for free](https://www.jsonify.com/datasets/european-console-resale-prices-8a0b033ae1da?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 9
- Last published: 2026-12-14T10:43:47.454725Z

## The brief

> I need this data: Console price observations with condition, sale status, model\-matching details, source links and euro\-converted prices\.

Summary from the public dataset description.

## European console resale prices / prices

999 total rows · 50 sampled · Output revision 8
Published: 2026-12-14T10:43:47.454725Z · Producing pipeline version: 9

[CSV sample](outputs/100624b69213/prices-fe81f9390ffe/sample.csv) · [JSON sample](outputs/100624b69213/prices-fe81f9390ffe/sample.json) · [Schema](outputs/100624b69213/prices-fe81f9390ffe/schema.json)

| image\_url | title | model | price | currency | price\_eur | condition | sale\_status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [https://images\.sbito\.it/api/v1/sbt\-ads\-images\-pro/images/3a/3a8a29c7\-fa85\-44ba\-bc9f\-86691a748b9d?rule=fullscreen\-1x\-auto](<https://images.sbito.it/api/v1/sbt-ads-images-pro/images/3a/3a8a29c7-fa85-44ba-bc9f-86691a748b9d?rule=fullscreen-1x-auto>) | Sony PS5 Blu\-Ray Edition Console | ps5 825 disc | 580 | EUR | 580 | used | asking |
| [https://images1\.vinted\.net/t/02\_003d1\_3V7JCjMTXWGvRkQ9rDLGgaRp/f800/67078532\.webp?s=e308fa2bea644896e49743255fae64de14e5fdbe](<https://images1.vinted.net/t/02_003d1_3V7JCjMTXWGvRkQ9rDLGgaRp/f800/67078532.webp?s=e308fa2bea644896e49743255fae64de14e5fdbe>) | Ps5 slim,controller ps5 | ps5 slim | 3000 | RON | 560\.84 | used | asking |
| None | Back Market Germany: no verified PS5 offer | PS5 | None | EUR | None | unknown | unavailable |
| None | Back Market Italy: no verified PS5 offer | PS5 | None | EUR | None | unknown | unavailable |
| [https://images1\.vinted\.net/t/02\_01b6a\_gXNHbsdecgPYNvv4GXcjTcQf/f800/7ded4980\.webp?s=55a3fa0b7a479f4fe5c60d7211335b86aaedbc39](<https://images1.vinted.net/t/02_01b6a_gXNHbsdecgPYNvv4GXcjTcQf/f800/7ded4980.webp?s=55a3fa0b7a479f4fe5c60d7211335b86aaedbc39>) | Sony Playstation PS5 console disc version CFI\-1215A low firmware sealed new\! | ps5 original 825 disc | 371 | EUR | 371 | new | asking |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| image\_url | text |
| title | text |
| model | text |
| price | double precision |
| currency | text |
| price\_eur | double precision |
| condition | text |
| sale\_status | text |
| source | text |
| source\_url | text |
| country | text |
| market\_country | text |
| listed\_date | text |
| sold\_or\_removed\_date | text |
| condition\_original | text |
| is\_bundle | boolean |
| best\_offer\_accepted | boolean |
| comparison\_eligible | boolean |
| match\_status | text |
| source\_model\_number | text |
| identity\_evidence | text |
| date\_note | text |
| listed\_date\_text | text |
| image\_status | text |
| image\_urls | jsonb |
| price\_evidence | text |
| fx\_date | text |
| observed\_at | text |
| fx\_units\_per\_eur | double precision |
| match\_key | text |
| observation\_id | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["prepare"]
  n1["discover"]
  n2["expand"]
  n3["read#95;listing"]
  n4["validate"]
  n5["prices"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
```

- **prepare**: Prepare the selected European marketplace searches and read current European Central Bank exchange rates\.
- **discover**: Read each selected marketplace search and find genuine console listings, excluding accessories and wanted ads\.
- **expand**: Keep source identity on each discovered listing so detail reads can be checked and resumed independently\.
- **read\_listing**: Verify the primary console, condition, price and visible dates on each exact listing page\.
- **validate**: Deduplicate listings and require coverage of every selected market before publishing a weekly price observation\.
- **prices**: Weekly exact\-model console asking and sold\-price observations, with source links and EUR conversion\.

## Version history

- 2026-11-05T14:04:45.743497Z: v1: Adds a weekly console\-price demo across European marketplaces, with eBay US sold prices alongside\. Records exact model matches, condition, euro prices and visible dates\.
- 2026-11-05T14:37:30.871629Z: v2: Adds listing photos and standardized condition categories while retaining original condition wording\. Improves larger listing selections so each saved link comes directly from the source\.
- 2026-11-09T10:14:57.377643Z: v3: Fixed Leboncoin console discovery to read listing titles correctly when the search page uses nested labels\.
- 2026-11-09T13:46:54.327557Z: v4: Other markets can now update when Back Market Germany has no verified PS5 offer\. Germany is shown explicitly as unavailable, without a price or comparison eligibility\.
- 2026-11-16T09:45:58.715209Z: v5: Mark missing PS5 prices from Back Market Spain, France, Italy, the Netherlands and Portugal explicitly unavailable, alongside Germany, so other markets can update\.
- 2026-11-23T09:46:01.174735Z: v6: Restored Wallapop PS5 discovery and Amazon console buying options for each country, including prices that were previously missed\.
- 2026-11-30T09:39:07.666905Z: v7: Dutch console searches prioritize advertised asking prices and verify them on the individual listing\.
- 2026-12-07T09:42:58.728108Z: v8: Wallapop Spain now reads PlayStation 5 listing links directly from the marketplace category, including image\-only cards\. Prices are still checked on individual listing pages\.
- 2026-12-14T10:32:30.204470Z: v9: Count ranked console links separately so a corrected list does not interrupt the update\. Retry an unreadable selection once\.

## Recorded repairs

- 2026-11-09T09:59:42.740531Z: no change
- 2026-11-09T10:01:40.675781Z: no change
- 2026-11-09T10:02:58.568740Z: repaired
- 2026-11-16T09:22:24.328520Z: no change
- 2026-11-16T09:23:47.005043Z: no change
- 2026-11-16T09:29:11.328163Z: no change
- 2026-11-16T09:34:00.943406Z: temporary blocker
- 2026-11-16T09:41:39.961307Z: no change
- 2026-11-16T09:46:14.083109Z: repaired
- 2026-11-16T09:46:42.742589Z: repaired
- 2026-11-23T09:27:08.107704Z: no change
- 2026-11-23T09:36:45.440636Z: no change
- 2026-11-23T09:49:20.838919Z: repaired
- 2026-11-23T09:49:26.094597Z: repaired
- 2026-11-23T10:23:17.692216Z: repaired
- 2026-11-30T09:22:41.484164Z: no change
- 2026-11-30T09:39:30.047596Z: repaired
- 2026-11-30T09:48:49.155636Z: repaired
- 2026-12-07T09:29:05.022564Z: no change
- 2026-12-07T09:29:37.691933Z: repaired
- 2026-12-07T09:29:46.836367Z: repaired
- 2026-12-07T09:39:11.534548Z: no change
- 2026-12-07T09:41:56.505548Z: repaired
- 2026-12-07T09:43:08.446214Z: repaired
- 2026-12-07T09:53:54.648843Z: repaired
- 2026-12-14T10:09:10.120952Z: no change
- 2026-12-14T10:10:07.210037Z: no change
- 2026-12-14T10:10:14.071754Z: repaired
- 2026-12-14T10:29:37.823519Z: repaired
- 2026-12-14T10:31:12.189876Z: no change
- 2026-12-14T10:32:39.622523Z: repaired
- 2026-12-14T10:45:40.195679Z: repaired

[Get the full dataset for free](https://www.jsonify.com/datasets/european-console-resale-prices-8a0b033ae1da?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
