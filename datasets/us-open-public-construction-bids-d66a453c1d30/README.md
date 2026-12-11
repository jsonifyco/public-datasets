# Construction Bids: Open US Public Construction Bid Notices

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Public construction bid notices from federal, city and state portals, with agency, notice type, location, classification codes, deadline and notice link\.

[Get the full dataset for free](https://www.jsonify.com/datasets/us-open-public-construction-bids-d66a453c1d30?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 2
- Last published: 2026-12-08T09:21:05.142727Z

## The brief

> I need this data: Public construction bid notices from federal, city and state portals, with agency, notice type, location, classification codes, deadline and notice link\.

Summary from the public dataset description.

## US Open Public Construction Bids / open\_construction\_bids

719 total rows · 50 sampled · Output revision 4
Published: 2026-12-08T09:21:05.142727Z · Producing pipeline version: 2

[CSV sample](outputs/48c207cf80a3/open-construction-bids-270bad7f700d/sample.csv) · [JSON sample](outputs/48c207cf80a3/open-construction-bids-270bad7f700d/sample.json) · [Schema](outputs/48c207cf80a3/open-construction-bids-270bad7f700d/schema.json)

| place\_city | place\_state | naics\_code | psc\_code | nigp\_code | set\_aside | estimated\_value\_usd | row\_key |
| --- | --- | --- | --- | --- | --- | --- | --- |
| None | None | None | None | None | None | None | ecf62ab9a8e4ead83d07304d8011cb9ea84c159f642432b5c1adb9cdac0a3345 |
| None | None | None | None | None | None | None | 41b0643229d497fd36292d127e60df1c286d98eea2b977439163a31a9d03ab4c |
| None | None | None | None | None | None | None | 68b3fbde25b8c318b4b04546d3991128e1c94a8cae730dc75568a13b1771da34 |
| None | None | None | None | None | None | None | 6f57e2c7fef32e3c03b0bb63fccedc2a21e69cca6e7153a7226ed3aef02dde69 |
| None | None | None | None | None | None | None | 6302732f0faa58562a9314f9c8266a910fee7d1a4ceb44fa5b9ba28db7e8123d |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| place\_city | text |
| place\_state | text |
| naics\_code | text |
| psc\_code | text |
| nigp\_code | text |
| set\_aside | text |
| estimated\_value\_usd | double precision |
| row\_key | text |
| source | text |
| notice\_id | text |
| title | text |
| agency | text |
| notice\_type | text |
| posted\_date | text |
| response\_deadline | text |
| status | text |
| notice\_url | text |
| first\_seen\_at | text |
| last\_seen\_at | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["published#95;bids"]
  n1["feeds"]
  n2["enumerate#95;feeds"]
  n3["balance"]
  n4["classify"]
  n5["merge#95;notices"]
  n6["open#95;construction#95;bids"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n0 --> n1
  n0 --> n2
  n0 --> n4
  n0 --> n5
```

- **published\_bids**: Last published construction bids
- **feeds**: Select the specified public sources\.
- **enumerate\_feeds**: Enumerate notices from each publisher\.
- **balance**: Interleave federal and city batches with state bid details\.
- **classify**: Check notice details and construction classifications\.
- **merge\_notices**: Keep bid history and update observed deadlines\.
- **open\_construction\_bids**: sink

## Version history

- 2026-12-04T20:21:32.251437Z: v1: Remember all amendment IDs for each saved federal bid\.
- 2026-12-05T09:42:02.165621Z: v2: Apply the requested deadline\-only fallback and retain valid local December 31 deadlines\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/us-open-public-construction-bids-d66a453c1d30?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
