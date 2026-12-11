# On3 college football NIL valuations and deals dataset

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Explore On3 college football NIL valuations and reported player deals, with player, school, position, class, follower and deal details where available\. Export to CSV, JSON, Excel or Google Sheets\.

[Get the full dataset for free](https://www.jsonify.com/datasets/college-football-nil-valuations-and-deals-18d8ca344811?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 3
- Last published: 2026-12-07T08:09:08.156515Z

## The brief

> I need this data: Explore On3 college football NIL valuations and reported player deals, with player, school, position, class, follower and deal details where available\. Export to CSV, JSON, Excel or Google Sheets\.

Summary from the public dataset description.

## College Football NIL Valuations and Deals / valuations

400 total rows · 50 sampled · Output revision 6
Published: 2026-12-07T08:09:08.156515Z · Producing pipeline version: 3

[CSV sample](outputs/760e3739ff27/valuations-950174dc721f/sample.csv) · [JSON sample](outputs/760e3739ff27/valuations-950174dc721f/sample.json) · [Schema](outputs/760e3739ff27/valuations-950174dc721f/schema.json)

| capture\_date | class | nil\_valuation\_usd | player | position | profile\_url | rank | school |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2026\-11\-23 | RedShirt Junior | 2000000 | Nico Iamaleava | QB | [https://www\.on3\.com/rivals/nico\-iamaleava\-145284/nil/](<https://www.on3.com/rivals/nico-iamaleava-145284/nil/>) | 31 | UCLA |
| 2026\-11\-30 | RedShirt Sophomore | 1000000 | Williams Nwaneri | EDGE | [https://www\.on3\.com/rivals/williams\-nwaneri\-147169/nil/](<https://www.on3.com/rivals/williams-nwaneri-147169/nil/>) | 91 | Nebraska |
| 2026\-11\-22 | RedShirt Junior | 3000000 | Marcel Reed | QB | [https://www\.on3\.com/rivals/marcel\-reed\-82333/nil/](<https://www.on3.com/rivals/marcel-reed-82333/nil/>) | 15 | Texas A&amp;M |
| 2026\-11\-23 | Senior | 1500000 | Trevor Goosby | OT | [https://www\.on3\.com/rivals/trevor\-goosby\-148200/nil/](<https://www.on3.com/rivals/trevor-goosby-148200/nil/>) | 62 | Texas |
| 2026\-11\-22 | RedShirt Senior | 3000000 | Kevin Jennings | QB | [https://www\.on3\.com/rivals/kevin\-jennings\-149795/nil/](<https://www.on3.com/rivals/kevin-jennings-149795/nil/>) | 14 | SMU |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| capture\_date | text |
| class | text |
| nil\_valuation\_usd | integer |
| player | text |
| position | text |
| profile\_url | text |
| rank | integer |
| school | text |
| snapshot\_key | text |
| social\_followers | integer |
| source\_url | text |

## College Football NIL Valuations and Deals / deals

395 total rows · 50 sampled · Output revision 6
Published: 2026-12-07T08:09:08.156515Z · Producing pipeline version: 3

[CSV sample](outputs/760e3739ff27/deals-146879387a6c/sample.csv) · [JSON sample](outputs/760e3739ff27/deals-146879387a6c/sample.json) · [Schema](outputs/760e3739ff27/deals-146879387a6c/schema.json)

| brand | capture\_date | date\_basis | deal\_date | deal\_evidence | deal\_type | player | report\_date |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Humann | 2026\-11\-30 | Report publication date | 2026\-10\-06 | Arch Manning and his mother, Ellen Manning \(Heidingsfelder\), starred in a new Humann commercial revealed Tuesday morning\. | Advertising campaign | Arch Manning | 2026\-10\-06 |
| Dodge Ram Trucks | 2026\-11\-30 | Report publication date | 2026\-09\-12 | Colin Simmons signed an NIL deal with Dodge Ram Trucks, according to a release of a commercial on social media Saturday\. | Advertising campaign | Colin Simmons | 2026\-09\-12 |
| Raising Cane's | 2026\-11\-23 | Report publication date | 2025\-06\-27 | Arch Manning and Garrett Nussmeier filmed a commercial as part of an NIL deal with Raising Cane's\. | Advertising campaign | Arch Manning | 2025\-06\-27 |
| Starbucks | 2026\-11\-30 | Report publication date | 2025\-09\-04 | Colorado QB Julian Lewis inks NIL deal with Starbucks | Endorsement | Julian Lewis | 2025\-09\-04 |
| Beats by Dre | 2026\-11\-30 | Report publication date | 2025\-08\-19 | Beats by Dre announced that third class for 'Beats Elite' this morning, featuring some of the best players in the sport ahead of their upcoming seasons\. Alabama WR Ryan Williams, Ohio State S Caleb Downs, Michigan QB Bryce Underwood, Georgia RB Nate Frazie r, Texas LB Colin Simmons, Oregon QB Dante Moore, Florida QB DJ Lagway, Oklahoma QB John Mateer and South Carolina QB LaNorris Sellers are all part of this year's class\. | Advertising campaign | Caleb Downs | 2025\-08\-19 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| brand | text |
| capture\_date | text |
| date\_basis | text |
| deal\_date | text |
| deal\_evidence | text |
| deal\_type | text |
| player | text |
| report\_date | text |
| reported\_value\_text | text |
| reported\_value\_usd | text |
| school | text |
| snapshot\_key | text |
| source\_url | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["list#95;pages"]
  n1["read#95;listings"]
  n2["prioritize#95;articles"]
  n3["verify#95;deals"]
  n4["finalize#95;snapshots"]
  n5["separate"]
  n6["valuations"]
  n7["deals"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n7
  n5 --> n6
```

- **list\_pages**: Choose the newest ten pages of the public On3 deals feed and set the Lisbon capture date\.
- **read\_listings**: Read dated On3 deal article links, keeping only public articles and checking that pagination advanced\.
- **prioritize\_articles**: Remove repeated article links and process the newest published reports first\.
- **verify\_deals**: Read each public deal report and keep explicitly identified current college football players, counterparties and disclosed terms\.
- **finalize\_snapshots**: Keep the latest 100 distinct reported deals and pair them with the live top 100 valuation ranks\.
- **separate**: Separate estimated player valuations from reported deal terms in the same workbook\.
- **valuations**: One player in the top 100 of the public On3 college football valuation rankings on a capture date\.
- **deals**: One publicly reported college football player deal in the recent On3 coverage on a capture date\.

## Version history

- 2026-11-22T09:34:31.671760Z: v1: Adds dated snapshots of On3 college football valuations and publicly reported player deals\. The workbook keeps estimated valuations and reported payments on separate sheets\.
- 2026-11-22T10:43:56.252433Z: v2: Cleans athlete names and excludes recruit\-only deals\. Fills missing schools from public player profiles and normalizes explicitly reported USD payments\.
- 2026-11-30T08:18:17.473866Z: v3: Read On3’s updated ranking layout while matching every printed rank to its player\.

## Recorded repairs

- 2026-11-30T08:14:20.422303Z: no change
- 2026-11-30T08:16:41.963953Z: no change
- 2026-11-30T08:18:44.800513Z: repaired
- 2026-11-30T08:19:24.302877Z: repaired

[Get the full dataset for free](https://www.jsonify.com/datasets/college-football-nil-valuations-and-deals-18d8ca344811?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
