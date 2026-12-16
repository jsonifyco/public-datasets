# Construction Bids: Open US Public Construction Bid Notices

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Public construction bid notices from federal, city and state portals, with agency, notice type, location, classification codes, deadline and notice link\.

[Get the full dataset for free](https://www.jsonify.com/datasets/us-open-public-construction-bids-d66a453c1d30?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 2
- Last published: 2026-12-15T09:16:18.999469Z

## The brief

> I need this data: Public construction bid notices from federal, city and state portals, with agency, notice type, location, classification codes, deadline and notice link\.

Summary from the public dataset description.

## US Open Public Construction Bids / open\_construction\_bids

858 total rows · 50 sampled · Output revision 5
Published: 2026-12-15T09:16:18.999469Z · Producing pipeline version: 2

[CSV sample](outputs/48c207cf80a3/open-construction-bids-270bad7f700d/sample.csv) · [JSON sample](outputs/48c207cf80a3/open-construction-bids-270bad7f700d/sample.json) · [Schema](outputs/48c207cf80a3/open-construction-bids-270bad7f700d/schema.json)

| title | agency | response\_deadline | estimated\_value\_usd | place\_city | place\_state | status | notice\_url |
| --- | --- | --- | --- | --- | --- | --- | --- |
| INSTALLATION OF COLD FLUID APPLIED REINFORCED MEMBRANE ROOFING SYSTEM | Design and Construction | None | None | None | None | open | [https://a856\-cityrecord\.nyc\.gov/RequestDetail/20150212023](<https://a856-cityrecord.nyc.gov/RequestDetail/20150212023>) |
| RECONSTRUCTION AND RESTORATION OF LANDMAKRED AND LANDMARK\-QUALITY BUILDINGS | Design and Construction | None | None | None | None | open | [https://a856\-cityrecord\.nyc\.gov/RequestDetail/20150212021](<https://a856-cityrecord.nyc.gov/RequestDetail/20150212021>) |
| INSTALLATION OF STYRENE\-BUTADIENE\-STYRENE \(SBS\) MODIFIED BITUMEN ROOFING SYSTEM | Design and Construction | None | None | None | None | open | [https://a856\-cityrecord\.nyc\.gov/RequestDetail/20150212018](<https://a856-cityrecord.nyc.gov/RequestDetail/20150212018>) |
| FACADE REHABILITATION | Design and Construction | None | None | None | None | open | [https://a856\-cityrecord\.nyc\.gov/RequestDetail/20150302033](<https://a856-cityrecord.nyc.gov/RequestDetail/20150302033>) |
| GENERAL CONSTRUCTION\-MEDIUM PROJECTS | Design and Construction | None | None | None | None | open | [https://a856\-cityrecord\.nyc\.gov/RequestDetail/20150930024](<https://a856-cityrecord.nyc.gov/RequestDetail/20150930024>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| agency | text |
| response\_deadline | text |
| estimated\_value\_usd | double precision |
| place\_city | text |
| place\_state | text |
| status | text |
| notice\_url | text |
| source | text |
| posted\_date | text |
| notice\_type | text |
| set\_aside | text |
| naics\_code | text |
| psc\_code | text |
| nigp\_code | text |
| first\_seen\_at | text |
| last\_seen\_at | text |
| notice\_id | text |
| row\_key | text |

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
