# UK Early\-Stage Venture Capital Firms

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

UK early\-stage venture capital firms with investment focus, stages, location, websites and evidence links\.

[Get the full dataset for free](https://www.jsonify.com/datasets/uk-early-stage-venture-capital-firms-28b20bfd56d1?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-11-13T16:00:54.241404Z

## The brief

> I need this data: UK early\-stage venture capital firms with investment focus, stages, location, websites and evidence links\.

Summary from the public dataset description.

## UK early\-stage venture capital firms / main

50 total rows · 10 sampled · Output revision 1
Published: 2026-11-13T16:00:54.241404Z · Producing pipeline version: 1

[CSV sample](outputs/180d7f4cb807/main-0d6e4079e367/sample.csv) · [JSON sample](outputs/180d7f4cb807/main-0d6e4079e367/sample.json) · [Schema](outputs/180d7f4cb807/main-0d6e4079e367/schema.json)

| name | focus | website | evidence\_urls | stages | uk\_location | notes | checked\_date |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Dawn Capital | B2B technology | [https://dawncapital\.com](<https://dawncapital.com>) | [https://dawncapital\.com](<https://dawncapital.com>) | Early stage \(precise rounds not stated\) | London | Website describes investing in early founders and states a London address; precise initial rounds not stated\. | 2026\-11\-12 |
| LocalGlobe | UK and European technology | [https://localglobe\.vc](<https://localglobe.vc>) | [https://localglobe\.vc](<https://localglobe.vc>); [https://ukiz\.co\.uk/investors](<https://ukiz.co.uk/investors>) | Pre\-seed; seed | London | Official website plus UKIZ directory corroboration for location and/or stages\. | 2026\-11\-12 |
| firstminute capital | European technology founders, particularly AI and deep tech | [https://firstminute\.capital](<https://firstminute.capital>) | [https://firstminute\.capital](<https://firstminute.capital>) | Inception; seed | London | London address and investment stage stated on official website\. | 2026\-11\-12 |
| Northstar Ventures | Early\-stage technology, life sciences and climate businesses in the North East | [https://northstarventures\.co\.uk](<https://northstarventures.co.uk>) | [https://northstarventures\.co\.uk](<https://northstarventures.co.uk>); [https://ukiz\.co\.uk/investors](<https://ukiz.co.uk/investors>); [https://seedtable\.com/investors/northstar\-ventures?sector=health](<https://seedtable.com/investors/northstar-ventures?sector=health>) | Pre\-seed; seed | Newcastle upon Tyne | Official site and linked public directory/news evidence\. Broader\-stage mandate where indicated\. | 2026\-11\-12 |
| Oxford Science Enterprises | Deep tech, life sciences, and healthtech | [https://oxfordscienceenterprises\.com](<https://oxfordscienceenterprises.com>) | [https://oxfordscienceenterprises\.com](<https://oxfordscienceenterprises.com>) | Pre\-seed to growth | Oxford | Official website states Oxford base and investment range\. | 2026\-11\-12 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| name | text |
| focus | text |
| website | text |
| evidence\_urls | text |
| stages | text |
| uk\_location | text |
| notes | text |
| checked\_date | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["saved0"]
  n1["prepare"]
  n2["tables"]
  n3["main"]
  n1 --> n2
  n2 --> n3
  n0 --> n1
  n0 --> n1
```

- **saved0**: Read the existing saved worksheet without contacting any sources\.
- **prepare**: Copy the saved sample and sort it for public reading without refreshing sources\.
- **tables**: Keep the saved worksheets separate in the public workbook\.
- **main**: Existing saved sample records\.

## Version history

- 2026-11-13T16:00:43.006315Z: v1: Make the saved sample available for a neutral public page without new collection\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/uk-early-stage-venture-capital-firms-28b20bfd56d1?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
