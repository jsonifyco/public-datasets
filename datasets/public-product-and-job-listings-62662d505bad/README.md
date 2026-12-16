# Public Product and Job Listings

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Public product and job listings from approved sources\. Prices, stock and job details reflect saved snapshots and may not match current listings\.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-product-and-job-listings-62662d505bad?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-12-15T17:23:49.976006Z

## The brief

> I need this data: Public product and job listings from approved sources\. Prices, stock and job details reflect saved snapshots and may not match current listings\.

Summary from the public dataset description.

## Public product and job listings / listings

15 total rows · 10 sampled · Output revision 1
Published: 2026-12-15T17:23:49.976006Z · Producing pipeline version: 1

[CSV sample](outputs/ba91b62a7f96/listings-8a836f245cd6/sample.csv) · [JSON sample](outputs/ba91b62a7f96/listings-8a836f245cd6/sample.json) · [Schema](outputs/ba91b62a7f96/listings-8a836f245cd6/schema.json)

| title | facts | source\_url | source\_slug | original\_dataset\_id | original\_dataset\_version |
| --- | --- | --- | --- | --- | --- |
| Nintendo Switch OLED Console – White | \{"brand": "Nintendo", "price": 539, "colour": "White", "market": "AU", "currency": "AUD", "availability": "In stock", "product\_code": "520567"} | [https://www\.jbhifi\.com\.au/products/nintendo\-switch\-console\-oled\-model\-white](<https://www.jbhifi.com.au/products/nintendo-switch-console-oled-model-white>) | jb\_hifi\_au | 670a01a642f7 | 1 |
| Software Engineer | \{"city": "Taipei", "topic": "jobs", "pay\_max": 50000, "pay\_min": 38000, "currency": "TWD", "pay\_period": "Month", "country\_code": "TW", "snapshot\_date": "2026\-12\-15T00:00:00", "employment\_type": "Full\-time"} | [https://www\.104\.com\.tw/job/8us0x](<https://www.104.com.tw/job/8us0x>) | job104 | 96974b5a1661 | 1 |
| Software Engineer \(Data\) | \{"city": "London", "topic": "job", "is\_remote": true, "country\_code": "GB", "snapshot\_date": "2026\-12\-15T00:00:00", "employment\_type": "Permanent"} | [https://www\.welcometothejungle\.com/en/companies/ben\-1/jobs/software\-engineer\-data\_london](<https://www.welcometothejungle.com/en/companies/ben-1/jobs/software-engineer-data_london>) | welcometothejungle | a92e46a24f46 | 1 |
| Ninja Perfect Temperature Jug Kettle | \{"color": "White", "model": "KT200UKWH", "price": 69\.99, "market": "GB", "power\_w": 3000, "currency": "GBP", "capacity\_l": 1\.7, "product\_id": "10269721", "observed\_on": "2026\-12\-15T00:00:00", "availability": "in\_stock"} | [https://www\.currys\.co\.uk/products/ninja\-perfect\-temperature\-kt200ukwh\-jug\-kettle\-white\-10269721\.html](<https://www.currys.co.uk/products/ninja-perfect-temperature-kt200ukwh-jug-kettle-white-10269721.html>) | currys | 3eacdbafd07e | 1 |
| Software Engineer | \{"city": "Bengaluru", "topic": "jobs", "country\_code": "IN", "snapshot\_date": "2026\-12\-15T00:00:00", "employment\_type": "Full\-time", "experience\_max\_years": 6, "experience\_min\_years": 4} | [https://www\.foundit\.in/job/software\-engineer\-idfy\-bengaluru\-bangalore\-70282263](<https://www.foundit.in/job/software-engineer-idfy-bengaluru-bangalore-70282263>) | foundit\_in | 96974b5a1661 | 1 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| facts | jsonb |
| source\_url | text |
| source\_slug | text |
| original\_dataset\_id | text |
| original\_dataset\_version | integer |

## How the pipeline works

```mermaid
flowchart LR
  n0["job#95;snapshots"]
  n1["mixed#95;snapshots"]
  n2["catalogue"]
  n3["product#95;examples"]
  n4["select#95;listings"]
  n5["listings"]
  n4 --> n5
  n0 --> n4
  n1 --> n4
  n2 --> n4
  n3 --> n4
```

- **job\_snapshots**: Verified snapshots worksheet
- **mixed\_snapshots**: Verified snapshots worksheet
- **catalogue**: Verified catalogue snapshots worksheet
- **product\_examples**: Verified examples worksheet
- **select\_listings**: Select the approved examples from the four saved worksheets, keeping public listing facts and source references\.
- **listings**: One representative verified public listing per approved source\.

## Version history

- 2026-12-15T17:23:27.779805Z: v1: Combine one approved product or job listing per source into a single table with original facts and snapshot provenance\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-product-and-job-listings-62662d505bad?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
