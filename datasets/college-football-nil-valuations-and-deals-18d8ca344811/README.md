# On3 college football NIL valuations and deals dataset

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Explore On3 college football NIL valuations and reported player deals, with player, school, position, class, follower and deal details where available\. Export to CSV, JSON, Excel or Google Sheets\.

[Get the full dataset for free](https://www.jsonify.com/datasets/college-football-nil-valuations-and-deals-18d8ca344811?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 3
- Last published: 2026-12-14T08:10:10.298848Z

## The brief

> I need this data: Explore On3 college football NIL valuations and reported player deals, with player, school, position, class, follower and deal details where available\. Export to CSV, JSON, Excel or Google Sheets\.

Summary from the public dataset description.

## College Football NIL Valuations and Deals / valuations

500 total rows · 50 sampled · Output revision 7
Published: 2026-12-14T08:10:10.298848Z · Producing pipeline version: 3

[CSV sample](outputs/760e3739ff27/valuations-950174dc721f/sample.csv) · [JSON sample](outputs/760e3739ff27/valuations-950174dc721f/sample.json) · [Schema](outputs/760e3739ff27/valuations-950174dc721f/schema.json)

| player | nil\_valuation\_usd | rank | school | position | class | profile\_url | source\_url |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Nico Iamaleava | 2000000 | 31 | UCLA | QB | RedShirt Junior | [https://www\.on3\.com/rivals/nico\-iamaleava\-145284/nil/](<https://www.on3.com/rivals/nico-iamaleava-145284/nil/>) | [https://www\.on3\.com/nil/rankings/player/college/football/](<https://www.on3.com/nil/rankings/player/college/football/>) |
| Williams Nwaneri | 1000000 | 91 | Nebraska | EDGE | RedShirt Sophomore | [https://www\.on3\.com/rivals/williams\-nwaneri\-147169/nil/](<https://www.on3.com/rivals/williams-nwaneri-147169/nil/>) | [https://www\.on3\.com/nil/rankings/player/college/football/](<https://www.on3.com/nil/rankings/player/college/football/>) |
| Marcel Reed | 3000000 | 15 | Texas A&amp;M | QB | RedShirt Junior | [https://www\.on3\.com/rivals/marcel\-reed\-82333/nil/](<https://www.on3.com/rivals/marcel-reed-82333/nil/>) | [https://www\.on3\.com/nil/rankings/player/college/football/](<https://www.on3.com/nil/rankings/player/college/football/>) |
| Trevor Goosby | 1500000 | 62 | Texas | OT | Senior | [https://www\.on3\.com/rivals/trevor\-goosby\-148200/nil/](<https://www.on3.com/rivals/trevor-goosby-148200/nil/>) | [https://www\.on3\.com/nil/rankings/player/college/football/](<https://www.on3.com/nil/rankings/player/college/football/>) |
| Kevin Jennings | 3000000 | 14 | SMU | QB | RedShirt Senior | [https://www\.on3\.com/rivals/kevin\-jennings\-149795/nil/](<https://www.on3.com/rivals/kevin-jennings-149795/nil/>) | [https://www\.on3\.com/nil/rankings/player/college/football/](<https://www.on3.com/nil/rankings/player/college/football/>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| player | text |
| nil\_valuation\_usd | integer |
| rank | integer |
| school | text |
| position | text |
| class | text |
| profile\_url | text |
| source\_url | text |
| social\_followers | integer |
| capture\_date | text |
| snapshot\_key | text |

## College Football NIL Valuations and Deals / deals

495 total rows · 50 sampled · Output revision 7
Published: 2026-12-14T08:10:10.298848Z · Producing pipeline version: 3

[CSV sample](outputs/760e3739ff27/deals-146879387a6c/sample.csv) · [JSON sample](outputs/760e3739ff27/deals-146879387a6c/sample.json) · [Schema](outputs/760e3739ff27/deals-146879387a6c/schema.json)

| player | brand | reported\_value\_usd | reported\_value\_text | deal\_type | school | deal\_date | source\_url |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Arch Manning | Humann | None | None | Advertising campaign | Texas | 2026\-10\-06 | [https://www\.on3\.com/news/texas\-qb\-arch\-manning\-mother\-star\-in\-new\-humann\-commercial/](<https://www.on3.com/news/texas-qb-arch-manning-mother-star-in-new-humann-commercial/>) |
| Colin Simmons | Dodge Ram Trucks | None | None | Advertising campaign | Texas | 2026\-09\-12 | [https://www\.on3\.com/news/colin\-simmons\-signs\-nil\-deal\-with\-dodge\-ram\-trucks/](<https://www.on3.com/news/colin-simmons-signs-nil-deal-with-dodge-ram-trucks/>) |
| Arch Manning | Raising Cane's | None | None | Advertising campaign | Texas | 2025\-06\-27 | [https://www\.on3\.com/nil/news/arch\-manning\-stars\-raising\-canes\-commercial\-garrett\-nussmeier\-family\-members\-archie\-cooper\-nil\-deal\-passing\-academy/](<https://www.on3.com/nil/news/arch-manning-stars-raising-canes-commercial-garrett-nussmeier-family-members-archie-cooper-nil-deal-passing-academy/>) |
| Jaylen Mbakwe | Collegiate Legends | None | None | Merchandise and licensing | Alabama | 2024\-12\-05 | [https://www\.on3\.com/news/jaylen\-mbakwe\-alabama\-nil\-deal\-collegiate\-legends\-custom\-action\-figure/](<https://www.on3.com/news/jaylen-mbakwe-alabama-nil-deal-collegiate-legends-custom-action-figure/>) |
| Julian Lewis | Starbucks | None | None | Endorsement | Colorado | 2025\-09\-04 | [https://www\.on3\.com/nil/news/julian\-lewis\-colorado\-qb\-inks\-nil\-deal\-starbucks\-buffaloes/](<https://www.on3.com/nil/news/julian-lewis-colorado-qb-inks-nil-deal-starbucks-buffaloes/>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| player | text |
| brand | text |
| reported\_value\_usd | text |
| reported\_value\_text | text |
| deal\_type | text |
| school | text |
| deal\_date | text |
| source\_url | text |
| date\_basis | text |
| report\_date | text |
| deal\_evidence | text |
| capture\_date | text |
| snapshot\_key | text |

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
