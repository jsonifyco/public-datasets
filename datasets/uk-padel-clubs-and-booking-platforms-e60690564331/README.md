# UK padel clubs and booking platforms

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Explore UK padel venues, their booking platforms, and published court prices\.

[Get the full dataset for free](https://www.jsonify.com/datasets/uk-padel-clubs-and-booking-platforms-e60690564331?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-12-01T08:59:35.551997Z

## The brief

> I need this data: Explore UK padel venues, their booking platforms, and published court prices\.

Summary from the public dataset description.

## UK padel clubs and booking platforms / venues

24 total rows · 10 sampled · Output revision 2
Published: 2026-12-01T08:59:35.551997Z · Producing pipeline version: 1

[CSV sample](outputs/2ab3e40a4e6f/venues-bc318ecbb352/sample.csv) · [JSON sample](outputs/2ab3e40a4e6f/venues-bc318ecbb352/sample.json) · [Schema](outputs/2ab3e40a4e6f/venues-bc318ecbb352/schema.json)

| venue\_name | address | city | operator | off\_peak\_gbp\_per\_hour | peak\_gbp\_per\_hour | booking\_url | website |
| --- | --- | --- | --- | --- | --- | --- | --- |
| National Tennis Centre Padel | None | None | None | None | None | None | [https://clubspark\.lta\.org\.uk/PadelNTC](<https://clubspark.lta.org.uk/PadelNTC>) |
| EPSOM | 7\-8 Blenheim Road, Epsom, KT19 9BE | Epsom | PADELHUB | None | None | [https://playtomic\.com/clubs/the\-padel\-hub\-kt19\-epsom](<https://playtomic.com/clubs/the-padel-hub-kt19-epsom>) | [https://www\.padelhub\.uk/locations/epsom](<https://www.padelhub.uk/locations/epsom>) |
| PADELHUB FLEET | Unit 3 Beacon Hill, Logistics Park, Fleet GU52 8DY | Fleet | PADELHUB | None | None | [https://playtomic\.com/clubs/the\-padel\-hub\-gu52\-fleet](<https://playtomic.com/clubs/the-padel-hub-gu52-fleet>) | [https://www\.padelhub\.uk/locations/fleet](<https://www.padelhub.uk/locations/fleet>) |
| PADELHUB Reading | Unit 4 Kenavon Drive, Forbury Business Park, Reading, RG1 3DH | Reading | PADELHUB | None | None | [https://playtomic\.com/clubs/the\-padel\-hub\-rg1\-reading](<https://playtomic.com/clubs/the-padel-hub-rg1-reading>) | [https://www\.padelhub\.uk/locations/reading](<https://www.padelhub.uk/locations/reading>) |
| The Padel Club TraffordCity | 15 Trafford Way, Manchester, M41 7JA | Manchester | The Padel Club | 32 | 42 | None | [https://thepadelclub\.co\.uk/club/trafford\-city/](<https://thepadelclub.co.uk/club/trafford-city/>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| venue\_name | text |
| address | text |
| city | text |
| operator | text |
| off\_peak\_gbp\_per\_hour | integer |
| peak\_gbp\_per\_hour | integer |
| booking\_url | text |
| website | text |
| source | jsonb |
| postcode | text |
| padel\_courts | integer |
| indoor\_outdoor | text |
| booking\_platform | text |
| phone | text |
| latitude | double precision |
| longitude | double precision |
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
