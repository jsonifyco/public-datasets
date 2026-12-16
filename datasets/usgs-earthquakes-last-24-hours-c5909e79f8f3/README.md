# USGS Earthquakes in the Last 24 Hours

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

USGS earthquake data for the 24 hours before the run, with event time, location, depth, magnitude, place and event link\.

[Get the full dataset for free](https://www.jsonify.com/datasets/usgs-earthquakes-last-24-hours-c5909e79f8f3?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-12-13T11:48:40.020201Z

## The brief

> I need this data: USGS earthquake data for the 24 hours before the run, with event time, location, depth, magnitude, place and event link\.

Summary from the public dataset description.

## USGS earthquakes / earthquakes

192 total rows · 50 sampled · Output revision 1
Published: 2026-12-13T11:48:40.020201Z · Producing pipeline version: 1

[CSV sample](outputs/1daa450cc2a1/earthquakes-70602e3dbd38/sample.csv) · [JSON sample](outputs/1daa450cc2a1/earthquakes-70602e3dbd38/sample.json) · [Schema](outputs/1daa450cc2a1/earthquakes-70602e3dbd38/schema.json)

| place | magnitude | occurred\_utc | depth\_km | event\_url | latitude | longitude | event\_id |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 66 km ESE of Ugashik, Alaska | 2\.3 | 2026\-12\-13T07:32:06\.782\+00:00 | 1\.3 | [https://earthquake\.usgs\.gov/earthquakes/eventpage/aka2026ypqqqv](<https://earthquake.usgs.gov/earthquakes/eventpage/aka2026ypqqqv>) | 57\.396 | \-156\.319 | aka2026ypqqqv |
| 26 km ENE of Ashford, Washington | 0\.44 | 2026\-12\-12T13:41:43\.030\+00:00 | \-0\.69 | [https://earthquake\.usgs\.gov/earthquakes/eventpage/uw714148442](<https://earthquake.usgs.gov/earthquakes/eventpage/uw714148442>) | 46\.8661666666667 | \-121\.721 | uw714148442 |
| 129 km ESE of McCarthy, Alaska | 3\.4 | 2026\-12\-12T15:13:32\.913\+00:00 | 1\.679 | [https://earthquake\.usgs\.gov/earthquakes/eventpage/us7000u5vg](<https://earthquake.usgs.gov/earthquakes/eventpage/us7000u5vg>) | 61\.1924 | \-140\.5607 | us7000u5vg |
| 13 km ENE of Cloverdale, CA | 0\.75 | 2026\-12\-12T21:09:46\.160\+00:00 | 2\.22000002861023 | [https://earthquake\.usgs\.gov/earthquakes/eventpage/nc75477446](<https://earthquake.usgs.gov/earthquakes/eventpage/nc75477446>) | 38\.844165802002 | \-122\.877502441406 | nc75477446 |
| 10 km NW of The Geysers, CA | 0\.48 | 2026\-12\-13T10:52:00\.860\+00:00 | 1\.91999995708466 | [https://earthquake\.usgs\.gov/earthquakes/eventpage/nc75477676](<https://earthquake.usgs.gov/earthquakes/eventpage/nc75477676>) | 38\.8294982910156 | \-122\.851997375488 | nc75477676 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| place | text |
| magnitude | double precision |
| occurred\_utc | text |
| depth\_km | double precision |
| event\_url | text |
| latitude | double precision |
| longitude | double precision |
| event\_id | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["canvas#95;locations"]
  n1["earthquakes"]
  n0 --> n1
```

- **canvas\_locations**: Read the official USGS feed and locate unique earthquakes from the previous day\.
- **earthquakes**: sink

## Version history

- 2026-12-13T11:48:24.512450Z: v1: Collect all earthquake magnitudes in the preceding 24 hours for mapping\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/usgs-earthquakes-last-24-hours-c5909e79f8f3?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
