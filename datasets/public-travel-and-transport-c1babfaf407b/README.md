# Public Travel and Transport Examples

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Public travel and transport examples from saved snapshots, with source links and historical offer, schedule, and availability observations\.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-travel-and-transport-c1babfaf407b?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-12-15T15:04:19.117071Z

## The brief

> I need this data: Public travel and transport examples from saved snapshots, with source links and historical offer, schedule, and availability observations\.

Summary from the public dataset description.

## Public travel and transport / Examples

37 total rows · 10 sampled · Output revision 1
Published: 2026-12-15T15:04:19.117071Z · Producing pipeline version: 1

[CSV sample](outputs/1e2b60529cbf/examples-e68ee04dff59/sample.csv) · [JSON sample](outputs/1e2b60529cbf/examples-e68ee04dff59/sample.json) · [Schema](outputs/1e2b60529cbf/examples-e68ee04dff59/schema.json)

| title | price\_amount | advertised\_from\_price | currency | price\_basis | source\_url | example\_type | source\_slug |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Alamo at Miami International Airport | None | None | None | None | [https://m\.qeeq\.com/stores/store\-438394\-supplier\-29](<https://m.qeeq.com/stores/store-438394-supplier-29>) | Rental store | qeeq |
| Enterprise branch at Orlando International | None | None | None | None | [https://www\.enterprise\.com/en/car\-rental\-locations/us/fl/orlando\-international\-airport\-07v1\.html](<https://www.enterprise.com/en/car-rental-locations/us/fl/orlando-international-airport-07v1.html>) | Rental branch | enterprise |
| Locauto office at Milan Malpensa | None | None | None | None | [https://www\.locautorent\.com/en/car\-rental/locations/lombardy/milan/malpensa\-aeroporto\-terminal\-1/](<https://www.locautorent.com/en/car-rental/locations/lombardy/milan/malpensa-aeroporto-terminal-1/>) | Rental branch | locauto |
| Zipcar Boston market | None | None | None | None | [https://www\.zipcar\.com/boston](<https://www.zipcar.com/boston>) | Car\-share market | zipcar |
| Europcar branch at Heathrow | None | None | None | None | [https://www\.europcar\.com/en\-us/places/car\-rental\-united\-kingdom/london/london\-heathrow\-airport](<https://www.europcar.com/en-us/places/car-rental-united-kingdom/london/london-heathrow-airport>) | Rental branch | europcar |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| price\_amount | integer |
| advertised\_from\_price | double precision |
| currency | text |
| price\_basis | text |
| source\_url | text |
| example\_type | text |
| source\_slug | text |
| brand | text |
| model\_year | integer |
| vehicle\_model | text |
| city | text |
| country | text |
| country\_code | text |
| airport\_code | text |
| origin\_city | text |
| destination\_city | text |
| origin\_airport | text |
| destination\_airport | text |
| trip\_type | text |
| cabin | text |
| departure\_date | text |
| return\_date | text |
| start\_date | text |
| end\_date | text |
| travel\_month | text |
| effective\_date | text |
| observed\_date | text |
| departure\_local | text |
| arrival\_local | text |
| flight\_number | text |
| duration\_minutes | integer |
| average\_delay\_minutes | integer |
| announced\_weekly\_flights | integer |
| hotel\_stars | integer |
| guest\_rating | double precision |
| guest\_rating\_scale | integer |
| supplier\_rating | integer |
| room\_count | integer |
| bedrooms | integer |
| max\_guests | integer |
| wifi | boolean |
| pool | boolean |
| indoor\_pool | boolean |
| airport\_shuttle | boolean |
| ride\_hailing | boolean |
| sleeper\_available | boolean |
| hourly\_booking | boolean |
| original\_dataset\_id | text |
| original\_dataset\_version | integer |

## How the pipeline works

```mermaid
flowchart LR
  n0["snapshot#95;3"]
  n1["snapshot#95;2"]
  n2["snapshot#95;1"]
  n3["select#95;examples"]
  n4["Examples"]
  n3 --> n4
  n0 --> n3
  n1 --> n3
  n2 --> n3
```

- **snapshot\_3**: Saved public examples from the Travel Examples worksheet\.
- **snapshot\_2**: Saved public examples from the Examples worksheet\.
- **snapshot\_1**: Saved public examples from the Travel examples worksheet\.
- **select\_examples**: Select the approved examples from the three saved public snapshots, check their values, and retain their origins\.
- **Examples**: Historical public travel and transport examples, one per approved source\.

## Version history

- 2026-12-15T15:03:48.667175Z: v1: Adds one table with 37 public travel and transport examples from three saved snapshots\. Each row identifies its original snapshot\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-travel-and-transport-c1babfaf407b?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
