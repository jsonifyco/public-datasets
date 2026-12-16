# Unicorn Factory Lisboa Startup Portfolio: Websites, Taglines and Pricing

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Directory of Unicorn Factory Lisboa startup portfolio records, with listed websites, homepage taglines, pricing evidence and website availability statuses\.

[Get the full dataset for free](https://www.jsonify.com/datasets/unicorn-factory-lisboa-startup-portfolio-81b2a4675212?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 2
- Last published: 2026-10-12T15:41:47.150674Z

## The brief

> I want to build a pipeline: A list of all startups on [https://unicornfactorylisboa\.com/portfolio/](<https://unicornfactorylisboa.com/portfolio/>) \-\- go to each website and find name, tagline, pricing information too\.

Original request to Jason.

## Unicorn Factory Lisboa startups / startups

502 total rows · 50 sampled · Output revision 2
Published: 2026-10-12T15:41:47.150674Z · Producing pipeline version: 2

[CSV sample](outputs/c0d257d8a9fc/startups-eef5aa92dccb/sample.csv) · [JSON sample](outputs/c0d257d8a9fc/startups-eef5aa92dccb/sample.json) · [Schema](outputs/c0d257d8a9fc/startups-eef5aa92dccb/schema.json)

| name | tagline | website | pricing\_information | pricing\_status | alive | portfolio\_url | website\_name |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Grupo MHS | An electric vehicle | [https://www\.mariabike\.com/en](<https://www.mariabike.com/en>) | None | not\_found\_on\_checked\_pages | True | [https://unicornfactorylisboa\.com/portfolio/9/](<https://unicornfactorylisboa.com/portfolio/9/>) | Maria Bike |
| Mixrift | XR Gaming Studio \- Dublin &amp; Bucharest | [https://www\.mixrift\.com/about](<https://www.mixrift.com/about>) | None | not\_found\_on\_checked\_pages | True | [https://unicornfactorylisboa\.com/portfolio/14/](<https://unicornfactorylisboa.com/portfolio/14/>) | MIXRIFT |
| Grafema | AI that executes your B2B prospecting | [https://www\.grafema\.xyz/](<https://www.grafema.xyz/>) | None | not\_found\_on\_checked\_pages | True | [https://unicornfactorylisboa\.com/portfolio/9/](<https://unicornfactorylisboa.com/portfolio/9/>) | Grafema |
| ANNEA | The brain for RENEWABLES | [http://www\.annea\.ai](<http://www.annea.ai>) | None | not\_found\_on\_checked\_pages | True | [https://unicornfactorylisboa\.com/portfolio/2/](<https://unicornfactorylisboa.com/portfolio/2/>) | ANNEA |
| Grenaa Games | None | [https://www\.grenaagames\.com](<https://www.grenaagames.com>) | None | not\_found\_on\_checked\_pages | True | [https://unicornfactorylisboa\.com/portfolio/9/](<https://unicornfactorylisboa.com/portfolio/9/>) | Grenaa Games |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| name | text |
| tagline | text |
| website | text |
| pricing\_information | text |
| pricing\_status | text |
| alive | boolean |
| portfolio\_url | text |
| website\_name | text |
| website\_status | text |
| checked\_urls | jsonb |
| pricing\_source\_urls | jsonb |
| notes | text |
| checked\_at | text |
| startup\_id | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["pages"]
  n1["directory"]
  n2["validate#95;directory"]
  n3["website#95;details"]
  n4["startups"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
  n3 --> n4
```

- **pages**: Read the portfolio's current pagination and enumerate every directory page\.
- **directory**: Parse every startup card on each portfolio page and preserve the listed company website\.
- **validate\_directory**: Validate unique portfolio identities before visiting websites; never silently discard repeated pages\.
- **website\_details**: Visit each official homepage and relevant linked pricing pages; extract evidence\-backed taglines and prices, retaining unavailable sites with explicit status\.
- **startups**: One row per portfolio startup, with official website tagline, pricing evidence, and explicit availability statuses\.

## Version history

- 2026-10-12T11:18:58.351833Z: v1: Build the complete Unicorn Factory Lisboa portfolio collection with official website taglines, pricing evidence and clear missing\-data statuses\.
- 2026-10-12T14:11:43.103133Z: v2: Added an alive true/false field indicating whether each startup’s homepage is accessible\. Website accessibility is separate from company identity and operating status\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/unicorn-factory-lisboa-startup-portfolio-81b2a4675212?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
