# AGV &amp; AMR robotics vendor landscape

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

A dataset of AGV and AMR robotics vendors, products, and signals, with public source excerpts\.

[Get the full dataset for free](https://www.jsonify.com/datasets/agv-amr-robotics-vendor-landscape-ffd45a709421?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-12-15T18:10:19.917828Z

## The brief

> I need this data: A dataset of AGV and AMR robotics vendors, products, and signals, with public source excerpts\.

Summary from the public dataset description.

## AGV &amp; AMR robotics vendor landscape / vendors

182 total rows · 50 sampled · Output revision 2
Published: 2026-12-15T18:10:19.917828Z · Producing pipeline version: Unknown

[CSV sample](outputs/60980fdf44d8/vendors-e5812a10ae5b/sample.csv) · [JSON sample](outputs/60980fdf44d8/vendors-e5812a10ae5b/sample.json) · [Schema](outputs/60980fdf44d8/vendors-e5812a10ae5b/schema.json)

| vendor\_name | website | hq\_country | hq\_city | founded\_year | robot\_categories | max\_payload\_kg | target\_industries |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ABB | [https://new\.abb\.com/](<https://new.abb.com/>) | Switzerland | Zurich | None | \["AMR", "tugger"\] | 1500 | \["manufacturing", "automotive", "logistics"\] |
| Addverb | [https://addverb\.com/](<https://addverb.com/>) | India | None | 2016 | \["AMR", "autonomous forklift", "G2P/shelf\-to\-person"\] | 1500 | \["e\-commerce", "pharmaceuticals", "automotive and tyre", "consumer goods"\] |
| Agile Robots | [https://agile\-robots\.com/](<https://agile-robots.com/>) | Germany | Munich | 2018 | \["AGV", "AMR"\] | None | \["production", "logistics"\] |
| AgileX Robotics | [https://agilex\.ai/](<https://agilex.ai/>) | China | Dongguan | 2016 | \["AMR"\] | 150 | \["Manufacturing &amp; Assembly", "Warehouses &amp; Distribution Centers", "Maintenance Depots &amp; Service Facilities", "Industrial Parks &amp; Large Campuses"\] |
| AGILOX | [https://agilox\.net/](<https://agilox.net/>) | Austria | Neukirchen bei Lambach | 2017 | \["AMR", "autonomous forklift"\] | 1500 | \["production"\] |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| vendor\_name | text |
| website | text |
| hq\_country | text |
| hq\_city | text |
| founded\_year | bigint |
| robot\_categories | jsonb |
| max\_payload\_kg | double precision |
| target\_industries | jsonb |
| employee\_band | text |
| parent\_company | text |
| source\_url | text |
| evidence\_quote | text |

## AGV &amp; AMR robotics vendor landscape / products

336 total rows · 50 sampled · Output revision 2
Published: 2026-12-15T18:10:19.917828Z · Producing pipeline version: Unknown

[CSV sample](outputs/60980fdf44d8/products-0a3e27b8ca81/sample.csv) · [JSON sample](outputs/60980fdf44d8/products-0a3e27b8ca81/sample.json) · [Schema](outputs/60980fdf44d8/products-0a3e27b8ca81/schema.json)

| product\_name | vendor\_name | robot\_type | payload\_kg | max\_speed\_m\_s | navigation | launch\_or\_announce\_date | product\_url |
| --- | --- | --- | --- | --- | --- | --- | --- |
| AMR T702 | ABB | tugger | None | None | Visual SLAM | None | [https://new\.abb\.com/products/robotics/autonomous\-mobile\-robots/products/flexley\-tug](<https://new.abb.com/products/robotics/autonomous-mobile-robots/products/flexley-tug>) |
| Flexley Mover P603 | ABB | AMR | 1500 | 2 | Visual SLAM | None | [https://new\.abb\.com/news/detail/127073/prsrl\-abb\-introduces\-most\-compact\-ai\-powered\-amr\-for\-payloads\-up\-to\-1500\-kg](<https://new.abb.com/news/detail/127073/prsrl-abb-introduces-most-compact-ai-powered-amr-for-payloads-up-to-1500-kg>) |
| Dash | Addverb | assembly line robot | None | None | None | None | [https://addverb\.com/automated\-warehouse\-robots/mobile\-robots](<https://addverb.com/automated-warehouse-robots/mobile-robots>) |
| Dynamo | Addverb | AMR | 1500 | 1\.5 | LiDAR\-based navigation, SLAM | None | [https://addverb\.com/automated\-warehouse\-robots/mobile\-robots](<https://addverb.com/automated-warehouse-robots/mobile-robots>) |
| FlowT | Addverb | autonomous forklift | None | None | LiDAR | None | [https://addverb\.com/automated\-warehouse\-robots/mobile\-robots](<https://addverb.com/automated-warehouse-robots/mobile-robots>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| product\_name | text |
| vendor\_name | text |
| robot\_type | text |
| payload\_kg | double precision |
| max\_speed\_m\_s | double precision |
| navigation | text |
| launch\_or\_announce\_date | text |
| product\_url | text |
| evidence\_quote | text |

## AGV &amp; AMR robotics vendor landscape / signals

72 total rows · 10 sampled · Output revision 2
Published: 2026-12-15T18:10:19.917828Z · Producing pipeline version: Unknown

[CSV sample](outputs/60980fdf44d8/signals-c1d2c1df9eab/sample.csv) · [JSON sample](outputs/60980fdf44d8/signals-c1d2c1df9eab/sample.json) · [Schema](outputs/60980fdf44d8/signals-c1d2c1df9eab/schema.json)

| headline | vendor\_name | signal\_type | date | counterparty | source\_url | evidence\_quote |
| --- | --- | --- | --- | --- | --- | --- |
| Unbox Robotics partners with BUDDE Group to expand in Europe | Unbox Robotics | partnership | 2026\-12\-02 | BUDDE Group | [https://unboxrobotics\.com/newsroom/unbox\-robotics\-expands\-presence\-in\-europe\-partners\-with\-budde\-group\-to\-automate\-warehouses](<https://unboxrobotics.com/newsroom/unbox-robotics-expands-presence-in-europe-partners-with-budde-group-to-automate-warehouses>) | Unbox Robotics has partnered with BUDDE Group, one of Europe's leading intralogistics technology companies, to strengthen its European presence |
| Zowell deploys multidirectional AGV forklift at major aluminum profile manufacturer | Zowell | customer deployment | 2026\-11\-30 | None | [https://www\.zowellforklifts\.com/news\_nc1](<https://www.zowellforklifts.com/news_nc1>) | Recently, ZOWELL successfully deployed its multidirectional AGV forklift at a major aluminum profile manufacturer\. |
| Doog exhibits THOUZER at ROBODEX Nagoya 2026 | Doog Inc\. | trade\-show exhibitor | 2026\-11\-25 | None | [https://doog\-inc\.com/en/information/exhibition/25\-27\-november\-2026\-robodex\-nagoya\-2026](<https://doog-inc.com/en/information/exhibition/25-27-november-2026-robodex-nagoya-2026>) | Doog will exhibit at ROBODEX Nagoya from November 25 to 27\. Please visit us at Booth N23\-68\. |
| Exotec helps Fnac Darty increase logistics capacity ahead of Black Friday | Exotec | customer deployment | 2026\-11\-25 | Fnac Darty | [https://www\.exotec\.com/news/a\-successful\-launch\-for\-exotec\-in\-north\-america/](<https://www.exotec.com/news/a-successful-launch-for-exotec-in-north-america/>) | Exotec Helps Fnac Darty Increase Logistics Capacity Ahead of Black Friday |
| PAL Robotics joins ROBOT2026 in Barcelona as Silver Sponsor | PAL Robotics | trade\-show exhibitor | 2026\-11\-18 | None | [https://pal\-robotics\.com/event/robot\-2026/](<https://pal-robotics.com/event/robot-2026/>) | PAL Robotics is joining ROBOT2026, the 9th Iberian Robotics Conference, taking place from November 18 to 20 in Barcelona\. |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| headline | text |
| vendor\_name | text |
| signal\_type | text |
| date | text |
| counterparty | text |
| source\_url | text |
| evidence\_quote | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["prospects"]
  n1["public#95;pages"]
  n2["check"]
  n3["combine"]
  n4["tables"]
  n5["vendors#95;rows"]
  n6["vendors"]
  n7["products#95;rows"]
  n8["products"]
  n9["signals#95;rows"]
  n10["signals"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n5 --> n6
  n7 --> n8
  n9 --> n10
  n4 --> n7
  n4 --> n9
  n4 --> n5
```

- **prospects**: Check a global shortlist of potential robotics suppliers against their own public materials\.
- **public\_pages**: Read product specifications, company profiles, announcements and selected exhibition or careers pages\.
- **check**: Keep only identifiable mobile robot suppliers and trace short quotations back to the public pages\.
- **combine**: Remove repeated supplier names, models and events and keep each record linked to a supplier\.
- **tables**: Separate the vendor index, product specifications and recent signals\.
- **vendors\_rows**: Prepare verified vendors with original quotations\.
- **vendors**: sink
- **products\_rows**: Prepare verified products with original quotations\.
- **products**: sink
- **signals\_rows**: Prepare verified signals with original quotations\.
- **signals**: sink

## Version history

- 2026-12-15T16:54:21.917063Z: v1: Add sourced vendors, models and activity with regional coverage and normalize metric tonne and pound loads, excluding towing\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/agv-amr-robotics-vendor-landscape-ffd45a709421?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
