# Last\-Minute Booking\.com Hotel Rates

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Booking\.com hotel offers with stay dates, room details, displayed prices and hotel ratings\. The published dataset contains 240 rows\.

[Get the full dataset for free](https://www.jsonify.com/datasets/241-travel-last-minute-booking-com-hotel-rates-8055aed53e5f?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-11-09T06:14:08.519161Z

## The brief

> I need this data: Booking\.com hotel offers with stay dates, room details, displayed prices and hotel ratings\. The published dataset contains 240 rows\.

Summary from the public dataset description.

## 241\.travel last\-minute hotel rates / rates

240 total rows · 50 sampled · Output revision 4
Published: 2026-11-09T06:14:08.519161Z · Producing pipeline version: 1

[CSV sample](outputs/5b91c807a520/rates-ff24aad2c015/sample.csv) · [JSON sample](outputs/5b91c807a520/rates-ff24aad2c015/sample.json) · [Schema](outputs/5b91c807a520/rates-ff24aad2c015/schema.json)

| hotel\_name | price\_per\_night | currency | city | check\_in | total\_price | hotel\_url | district |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Rosewood Vienna | 564\.8 | EUR | Vienna | 2026\-11\-10 | 1129\.6 | [https://www\.booking\.com/hotel/at/rosewood\-vienna\-wien\.html?checkin=2026\-11\-10&amp;checkout=2026\-11\-12&amp;group\_adults=2&amp;group\_children=0&amp;no\_rooms=1&amp;selected\_currency=EUR](<https://www.booking.com/hotel/at/rosewood-vienna-wien.html?checkin=2026-11-10&amp;checkout=2026-11-12&amp;group_adults=2&amp;group_children=0&amp;no_rooms=1&amp;selected_currency=EUR>) | 01\. Innere Stadt, Vienna |
| Ikonik Lisboa | 435\.07 | EUR | Lisbon | 2026\-11\-11 | 435\.07 | [https://www\.booking\.com/hotel/pt/ikonik\-lisboa\.html?checkin=2026\-11\-11&amp;checkout=2026\-11\-12&amp;group\_adults=2&amp;group\_children=0&amp;no\_rooms=1&amp;selected\_currency=EUR](<https://www.booking.com/hotel/pt/ikonik-lisboa.html?checkin=2026-11-11&amp;checkout=2026-11-12&amp;group_adults=2&amp;group_children=0&amp;no_rooms=1&amp;selected_currency=EUR>) | Parque das Nacoes, Lisbon |
| MACAM Hotel | 267\.92 | EUR | Lisbon | 2026\-11\-09 | 267\.92 | [https://www\.booking\.com/hotel/pt/macam\-lisboa\.html?checkin=2026\-11\-09&amp;checkout=2026\-11\-10&amp;group\_adults=2&amp;group\_children=0&amp;no\_rooms=1&amp;selected\_currency=EUR](<https://www.booking.com/hotel/pt/macam-lisboa.html?checkin=2026-11-09&amp;checkout=2026-11-10&amp;group_adults=2&amp;group_children=0&amp;no_rooms=1&amp;selected_currency=EUR>) | Alcântara, Lisbon |
| Hotel Excelsior Munich | 535\.82 | EUR | Munich | 2026\-11\-10 | 1071\.64 | [https://www\.booking\.com/hotel/de/excelsior\-munchen\.html?checkin=2026\-11\-10&amp;checkout=2026\-11\-12&amp;group\_adults=2&amp;group\_children=0&amp;no\_rooms=1&amp;selected\_currency=EUR](<https://www.booking.com/hotel/de/excelsior-munchen.html?checkin=2026-11-10&amp;checkout=2026-11-12&amp;group_adults=2&amp;group_children=0&amp;no_rooms=1&amp;selected_currency=EUR>) | Ludwigsvorstadt, Munich |
| Grand Hotel Palace Schönbrunn \- operated by Czech Inn | 95 | EUR | Vienna | 2026\-11\-09 | 95 | [https://www\.booking\.com/hotel/at/doubletree\-by\-hilton\-vienna\-schonbrunn\.html?checkin=2026\-11\-09&amp;checkout=2026\-11\-10&amp;group\_adults=2&amp;group\_children=0&amp;no\_rooms=1&amp;selected\_currency=EUR](<https://www.booking.com/hotel/at/doubletree-by-hilton-vienna-schonbrunn.html?checkin=2026-11-09&amp;checkout=2026-11-10&amp;group_adults=2&amp;group_children=0&amp;no_rooms=1&amp;selected_currency=EUR>) | 14\. Penzing, Vienna |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| hotel\_name | text |
| price\_per\_night | double precision |
| currency | text |
| city | text |
| check\_in | text |
| total\_price | double precision |
| hotel\_url | text |
| district | text |
| nights | integer |
| room\_type | text |
| stars | integer |
| review\_score | double precision |
| review\_count | integer |
| breakfast\_included | boolean |
| free\_cancellation | boolean |
| deal\_discount\_badge\_text | text |
| collected\_at | text |
| hotel\_id | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["stay#95;windows"]
  n1["hotel#95;rates"]
  n2["rates"]
  n0 --> n1
  n1 --> n2
```

- **stay\_windows**: Prepare all four cities and six last\-minute stays using each city’s local date, for two adults sharing one room\.
- **hotel\_rates**: Read live Booking\.com hotel search results and verify the city, dates, occupancy, room and EUR prices before retaining a bounded sample\.
- **rates**: Current last\-minute hotel sample\. Total price is Booking\.com’s displayed stay total and can exclude taxes or fees; nightly price is its displayed average\. Null policies mean not explicitly shown\. Deal labels may describe conditional member rates\.

## Version history

- 2026-11-06T19:28:15.530335Z: v1: Add the four\-city Booking\.com last\-minute hotel sample with six stay windows per city, dated EUR prices and deal labels\.

## Recorded repairs

- 2026-11-07T06:06:45.859970Z: no change
- 2026-11-07T06:06:58.310377Z: repaired

[Get the full dataset for free](https://www.jsonify.com/datasets/241-travel-last-minute-booking-com-hotel-rates-8055aed53e5f?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
