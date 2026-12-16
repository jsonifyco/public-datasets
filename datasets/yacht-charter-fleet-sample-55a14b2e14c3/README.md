# Yacht Charter Fleet Listings and Prices

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Yacht charter fleet sample with listing details and dated weekly search prices for Croatia, Greece and the Balearics\.

[Get the full dataset for free](https://www.jsonify.com/datasets/yacht-charter-fleet-sample-55a14b2e14c3?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 2
- Last published: 2026-11-10T11:15:01.714669Z

## The brief

> I need this data: Yacht charter fleet sample with listing details and dated weekly search prices for Croatia, Greece and the Balearics\.

Summary from the public dataset description.

## Yacht charter fleet sample / yachts

270 total rows · 50 sampled · Output revision 1
Published: 2026-11-10T11:15:01.714669Z · Producing pipeline version: 2

[CSV sample](outputs/c1ae98410c29/yachts-f81c639720fe/sample.csv) · [JSON sample](outputs/c1ae98410c29/yachts-f81c639720fe/sample.json) · [Schema](outputs/c1ae98410c29/yachts-f81c639720fe/schema.json)

| yacht\_name | yacht\_model | weekly\_search\_price\_eur | base\_marina | weekly\_price\_low\_season\_eur | weekly\_price\_high\_season\_eur | url | yacht\_type |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Eftychia 40 | Lagoon 40 | 5491\.00 | Lefkas Marina |  |  | [https://www\.boataround\.com/boat/lagoon\-40\-eftychia\-40?checkIn=2027\-07\-10&amp;checkOut=2027\-07\-17](<https://www.boataround.com/boat/lagoon-40-eftychia-40?checkIn=2027-07-10&amp;checkOut=2027-07-17>) | catamaran |
| Fearless | Jeanneau Sun Odyssey 379 | 2422\.50 | Lefkas Marina |  |  | [https://www\.boataround\.com/boat/jeanneau\-sun\-odyssey\-379\-fearless?checkIn=2027\-07\-10&amp;checkOut=2027\-07\-17](<https://www.boataround.com/boat/jeanneau-sun-odyssey-379-fearless?checkIn=2027-07-10&amp;checkOut=2027-07-17>) | sailboat |
| Ostraco | Lagoon 46 | 8788\.50 | Olympic Marina |  |  | [https://www\.boataround\.com/boat/lagoon\-46\-ostraco?checkIn=2027\-07\-10&amp;checkOut=2027\-07\-17](<https://www.boataround.com/boat/lagoon-46-ostraco?checkIn=2027-07-10&amp;checkOut=2027-07-17>) | catamaran |
| Naoussa | Jeanneau Sun Odyssey 410 | 4122\.50 | Marina Naviera Balear |  |  | [https://www\.boataround\.com/boat/jeanneau\-sun\-odyssey\-410\-naoussa?checkIn=2027\-07\-10&amp;checkOut=2027\-07\-17](<https://www.boataround.com/boat/jeanneau-sun-odyssey-410-naoussa?checkIn=2027-07-10&amp;checkOut=2027-07-17>) | sailboat |
| Sunrise | Lagoon 380 | 4284\.50 | Lefkas Marina |  |  | [https://www\.boataround\.com/boat/lagoon\-380\-sunrise\-2?checkIn=2027\-07\-10&amp;checkOut=2027\-07\-17](<https://www.boataround.com/boat/lagoon-380-sunrise-2?checkIn=2027-07-10&amp;checkOut=2027-07-17>) | catamaran |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| yacht\_name | text |
| yacht\_model | text |
| weekly\_search\_price\_eur | text |
| base\_marina | text |
| weekly\_price\_low\_season\_eur | text |
| weekly\_price\_high\_season\_eur | text |
| url | text |
| yacht\_type | text |
| source\_yacht\_type | text |
| cabins | integer |
| length\_m | double precision |
| area | text |
| country | text |
| island\_or\_region | text |
| city | text |
| charter\_company | text |
| marketplace | text |
| check\_in | text |
| check\_out | text |
| captured\_date | text |
| source\_price\_basis | text |
| vat\_excluded | boolean |
| price\_notes | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["plan"]
  n1["collect"]
  n2["validate"]
  n3["yachts"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

- **plan**: Select the same Croatia, Greece, Mallorca and Ibiza searches used for the sample\.
- **collect**: Open a fresh public marketplace search and read its bounded result pages with current rental prices\.
- **validate**: Check distinct listings and preserve the sample's fields and pricing caveats before saving\.
- **yachts**: Public yacht charter fleet sample and dated rental search prices\.

## Version history

- 2026-11-10T11:11:27.642465Z: v1: Added a saved collector for the yacht charter sample with the same fields and dated rental prices\.
- 2026-11-10T11:14:15.921577Z: v2: Improved access to later result pages so the full one\-off sample can be saved\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/yacht-charter-fleet-sample-55a14b2e14c3?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
