# DOT Lettings: Highway Construction Bids Across State DOTs

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

DOT lettings from 11 state DOTs in one table: advertised highway construction contracts with letting date, county, route and estimates, updated weekly\.

[Get the full dataset for free](https://www.jsonify.com/datasets/upcoming-us-dot-construction-lettings-556d79272f4f?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 2
- Last published: 2026-12-07T07:04:53.729709Z

## The brief

> I need this data: DOT lettings from 11 state DOTs in one table: advertised highway construction contracts with letting date, county, route and estimates, updated weekly\.

Summary from the public dataset description.

## Upcoming DOT construction lettings / lettings

305 total rows · 50 sampled · Output revision 7
Published: 2026-12-07T07:04:53.729709Z · Producing pipeline version: 2

[CSV sample](outputs/c1a683da98b9/lettings-33ae7094861a/sample.csv) · [JSON sample](outputs/c1a683da98b9/lettings-33ae7094861a/sample.json) · [Schema](outputs/c1a683da98b9/lettings-33ae7094861a/schema.json)

| state | letting\_date | contract\_id | project\_number | description | county | route | district\_or\_region |
| --- | --- | --- | --- | --- | --- | --- | --- |
| IL | 2027\-01\-15 | 176\-46A00 | None | Miscellaneous Bridges in Boone and McHenry Counties \- Replacement of structures on Capron Road, Denny Road, Mill Road, County Line Road and Streit Road crossing over Piscasaw Creek\. Bunker Hill Road in McHenry County \- Replacement of the structures over Drainage Ditch and Rush Creek\. | Boone, McHenry | None | Region 2, District 2 |
| SD | 2026\-11\-18 | 10171 | NH 0018\(261\)263 \(PCN 08G7\) | Unbonded Concrete Overlay, Nonreinforced Portland Cement Concrete Shoulders with Asphalt Shoulders | Gregory, Tripp | US18 | None |
| FL | 2026\-12\-02 | T1950 | 44627415201\(\*\), 45146915201 | The improvements under this project consist of milling and resurfacing, median modifications, sidewalk, curb ramps, and signing and pavement markings on SR 563 from South of SR 539 \(Kathleen Road\) to South of SR 546 \(US 92\) in Polk County\. | POLK | SR 563 \(MLK JR AVE\) | 01 |
| IN | 2026\-12\-09 | R\-46520\-A | 2600003 | TREE REMOVAL AND TRIMMING; VARIOUS COUNTIES \- ALONG VARIOUS ROADS THROUGHOUT THE LAPORTE DISTRICT | Various | None | LaPorte District |
| SD | 2026\-12\-02 | 9973 | P\-B 0248\(16\)173 \(PCN 06NH\) | Structures \(3\-12x9 CIP or Precast RCBC &amp; 4\-12x8 CIP or Precast RCBC\), Approach Grading | Jackson | SD248 | None |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| state | text |
| letting\_date | text |
| contract\_id | text |
| project\_number | text |
| description | text |
| county | text |
| route | text |
| district\_or\_region | text |
| work\_type | text |
| estimate\_low | integer |
| estimate\_high | integer |
| bid\_due\_date | text |
| status | text |
| source\_url | text |
| source\_name | text |
| first\_seen\_date | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["published#95;lettings"]
  n1["states"]
  n2["discover"]
  n3["notice#95;links"]
  n4["read#95;notices"]
  n5["extract#95;contracts"]
  n6["reconcile"]
  n7["lettings"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n6 --> n7
  n0 --> n1
  n0 --> n6
```

- **published\_lettings**: Previously saved contracts for change\-only comparison and original first\-seen dates\.
- **states**: Start with the eleven requested state DOT advertisement sources\.
- **discover**: Find advertised upcoming letting notices, excluding past lettings and tentative forecasts\.
- **notice\_links**: Resolve each letting to its official notices and carry advertised project rows forward\.
- **read\_notices**: Read each notice independently and split documents into small contract\-sized batches\.
- **extract\_contracts**: Extract only source\-stated contract facts, remove personal data, and skip invalid or unreadable items\.
- **reconcile**: Deduplicate by state, letting date and contract identifier, retaining only new or changed source facts\.
- **lettings**: Upcoming advertised highway construction contracts from the requested state DOTs\.

## Version history

- 2026-11-18T08:44:05.950763Z: v1: Creates a hidden upcoming DOT construction letting table with published contract identifiers, source\-backed fields and change\-only updates\.
- 2026-11-18T14:55:38.520737Z: v2: Corrects qualifications deadlines and South Dakota descriptions, restores the missing Colorado project, and prevents Alabama call numbers from being used as contract identifiers\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/upcoming-us-dot-construction-lettings-556d79272f4f?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
