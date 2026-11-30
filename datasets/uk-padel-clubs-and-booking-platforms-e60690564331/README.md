# UK padel clubs and booking platforms

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Explore UK padel venues, their booking platforms, and published court prices\.

[Get the full dataset for free](https://www.jsonify.com/datasets/uk-padel-clubs-and-booking-platforms-e60690564331?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-11-30T16:11:25.661683Z

## The brief

> I need this data: Explore UK padel venues, their booking platforms, and published court prices\.

Summary from the public dataset description.

## UK padel clubs and booking platforms / venues

25 total rows · 10 sampled · Output revision 1
Published: 2026-11-30T16:11:25.661683Z · Producing pipeline version: 1

[CSV sample](outputs/2ab3e40a4e6f/venues-bc318ecbb352/sample.csv) · [JSON sample](outputs/2ab3e40a4e6f/venues-bc318ecbb352/sample.json) · [Schema](outputs/2ab3e40a4e6f/venues-bc318ecbb352/schema.json)

| venue\_name | operator | address | city | postcode | latitude | longitude | padel\_courts |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Game4Padel \| Parkside Padel Club \- The Green Quarter | Game4Padel | Parkside Yards Padel Club, The Green Quarter 1 Seva Drive Southall UB1 1GH | London | UB1 1GH | None | None | 3 |
| The Padel Hub Reading | PADELHUB | Unit 4 Kenavon Drive, Forbury Business Park, Reading, RG1 3DH | Reading | RG1 3DH | None | None | None |
| The Padel Club TraffordCity | The Padel Club | 15 Trafford Way, Manchester, M41 7JA | Manchester | M41 7JA | None | None | 11 |
| Barn Elms Sports Centre | None | Queen Elizabeth Walk, SW13 0DG, London | London | SW13 0DG | 51\.47581504 | \-0\.23159085 | 1 |
| Game4Padel \| Crystal Palace | Game4Padel | Ledrington Road, SE19 2BB, London | London | SE19 2BB | None | None | 2 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| venue\_name | text |
| operator | text |
| address | text |
| city | text |
| postcode | text |
| latitude | double precision |
| longitude | double precision |
| padel\_courts | integer |
| indoor\_outdoor | text |
| booking\_platform | text |
| booking\_url | text |
| website | text |
| phone | text |
| off\_peak\_gbp\_per\_hour | integer |
| peak\_gbp\_per\_hour | integer |
| source | jsonb |
| collected\_at | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["discover"]
  n1["verify#95;venue"]
  n2["merge"]
  n3["venues"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

- **discover**: Find club pages from current operator directories and public booking listings\.
- **verify\_venue**: Verify open UK padel venues, booking links and publicly listed venue facts\.
- **merge**: Merge only corroborated matches and retain all source links\.
- **venues**: Current verified UK padel venue sample\.

## Version history

- 2026-11-30T16:08:59.904875Z: v1: Protect the saved venue directory when no venues can be verified\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/uk-padel-clubs-and-booking-platforms-e60690564331?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
