# Lisbon Startup Directory

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

A directory of startups associated with Lisbon, with company descriptions, sector and AI tags, location evidence, and source references\.

[Get the full dataset for free](https://www.jsonify.com/datasets/lisbon-startups-e70fafe5848d?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 10
- Last published: 2026-12-07T09:06:48.257171Z

## The brief

> I need this data: A directory of startups associated with Lisbon, with company descriptions, sector and AI tags, location evidence, and source references\.

Summary from the public dataset description.

## Lisbon startups / Startups

908 total rows · 50 sampled · Output revision 8
Published: 2026-12-07T09:06:48.257171Z · Producing pipeline version: 10

[CSV sample](outputs/b51a367da306/startups-076e0331e1fa/sample.csv) · [JSON sample](outputs/b51a367da306/startups-076e0331e1fa/sample.json) · [Schema](outputs/b51a367da306/startups-076e0331e1fa/schema.json)

| startup\_id | name | website | description | sector\_tags | ai\_tag | source\_sector\_labels | location\_status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 5b3aadf915139e7c0b7981cd | Netobra | [https://netobra\.com](<https://netobra.com>) | Empowering the construction industry through resilience and innovation, NETOBRA is your go\-to platform for efficient project management and informed decision\-making | \["Enterprise Software", "Real Estate &amp; Construction"\] | False | \["Construction Tech", "Real Estate", "construction management software"\] | Source lists Lisbon |
| d0908ac9951f2812d087f50f | Meucapital | [https://jcostarodrigues\.com](<https://jcostarodrigues.com>) | Literacia Financeira, Mercados e Notícias | \["Other / Unclear"\] | False | \["Marketing"\] | Source lists Lisbon |
| abe9ea73f830c7fd9f7a2d0f | WeldNote | [https://weldnote\.com](<https://weldnote.com>) | WeldNote is a cloud\-based software application for the management of all welding certifications of a metalworking company\. This leads to a bigger work force, and inefficient traceability of those documents\. As they put more people on the same task, more errors will appear and they company will lose money, either on welding repairs, or just the slower production time\. WeldNote was created with the purpose of aiding in these tasks, allowing your company to save time and money, and guaranteeing the quality of their work, by managing all your welders, PQR, WPS and Welder Certificates | \["Enterprise Software"\] | False | \["Certification", "Cloud", "Cloud\-Based", "Records", "Software &amp; Data"\] | Source lists Lisbon |
| ce4017ba1e360614036ddc08 | Bairro Direct | [https://bairrodirect\.com](<https://bairrodirect.com>) | Bairro Direct partners with e\-commerce brands and retailers to offer innovative micro\-fulfillment solutions, revolutionizing customer interactions with their orders\. By streamlining the fulfillment process, Bairro Direct enhances efficiency and ensures a seamless shopping experience for both businesses and their customers\. | \["Retail &amp; E\-commerce", "Transport &amp; Logistics"\] | False | \["E\-commerce &amp; retail", "Ecommerce", "Ecommerce &amp; Retail"\] | Source lists Lisbon |
| c2d13766cce51bb372da10a5 | Fermatix AI | [https://fermatix\.ai](<https://fermatix.ai>) | Provides licensed private code repositories, SWE\-Bench\-style and terminal benchmarks, enterprise workflow datasets, custom datasets and synthetic data for training and evaluating code LLMs and AI agents\. | \["AI", "Data &amp; Analytics"\] | True | \["AI &amp; MACHINE LEARNING", "Company website: AI/ML product"\] | Source lists Lisbon |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| startup\_id | text |
| name | text |
| website | text |
| description | text |
| sector\_tags | jsonb |
| ai\_tag | boolean |
| source\_sector\_labels | jsonb |
| location\_status | text |
| location\_evidence | jsonb |
| founded\_year | integer |
| sources | jsonb |
| source\_urls | jsonb |
| source\_ids | jsonb |
| possible\_duplicate | boolean |
| observed\_date | text |
| quality\_notes | jsonb |
| founded\_year\_evidence | jsonb |
| founded\_year\_conflict | text |
| municipality | text |
| website\_status | text |
| website\_check\_note | text |
| website\_checked\_date | text |

## Lisbon startups / Programme leads

577 total rows · 50 sampled · Output revision 8
Published: 2026-12-07T09:06:48.257171Z · Producing pipeline version: 10

[CSV sample](outputs/b51a367da306/programme-leads-3868f35eade2/sample.csv) · [JSON sample](outputs/b51a367da306/programme-leads-3868f35eade2/sample.json) · [Schema](outputs/b51a367da306/programme-leads-3868f35eade2/schema.json)

| startup\_id | name | website | description | sector\_tags | ai\_tag | source\_sector\_labels | location\_status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 15d882ecbd6b17a0526f9be7 | CleoCare | [https://cleocare\.pt](<https://cleocare.pt>) | A CleoCare, uma startup portuguesa do sector da saúde, está a redefinir a forma como as mulheres abordam a saúde da mama com uma solução e uma aplicação inteligentes e domésticas concebidas para tornar a deteção precoce mais fácil, rápida e acessível\. O objetivo é ajudar as mulheres a sentirem\-se mais capacitadas e informadas sobre a sua saúde mamária\. | \["Hardware &amp; IoT", "Health &amp; Biotech"\] | False | \[\] | Lisbon programme member; location unconfirmed |
| c10be51c30551f9a4a2ad268 | ivendPay | [https://ivpay\.io](<https://ivpay.io>) | A simple way to start accepting crypto iVendPay is a fintech company specializing in cryptocurrency Point of Sale \(PoS\) solutions\. The company provides a platform that supports multiple cryptocurrencies, allowing merchants to accept a diverse range of digital currencies for their products and services\. This service is designed to simplify payment processes, eliminate exchange rates, and reach new customers globally\. iVendPay serves a variety of clients, including e\-commerce businesses, physical retail stores, and vending machine operators\. The company operates in the global cryptocurrency market and leverages a business model that charges a small fee for crypto processing, ranging from 0\.2% to 1%, with the option to reduce fees using their proprietary IVPAY token\. Revenue is generated through these transaction fees and the sale of their PoS devices and software integrations\. The platform also offers e\-commerce plugins for easy integration, a user\-friendly interface for managing transactions, and Restful API integration to meet diverse business needs\. | \["Blockchain &amp; Crypto", "Fintech"\] | False | \["Fintech"\] | Site not reachable; fewer than two independent sources |
| a2e5de0be9c7fc34238c70d4 | WorkDNA | [https://workdna\.com](<https://workdna.com>) | WorkDNA is on a mission to improve the quality of life for software development teams\. We do this via our platform that collects qualitative feedback, surfaces insights for managers, and guides them towards improving their team’s developer experience\. | \["Enterprise Software"\] | False | \["HRtech"\] | Lisbon programme member; location unconfirmed |
| 1c9fda2adf6e4075ed3829aa | B\-Found | [https://b\-found\.pt](<https://b-found.pt>) | None | \["Other / Unclear"\] | False | \[\] | Site not reachable; fewer than two independent sources |
| 4bf60027c3c67de90b8ff42f | Pack | [https://the\-pack\.ai](<https://the-pack.ai>) | Pack is an AI change management platform that shows companies which skills their people have today, which skills are missing, and what capabilities are needed to achieve their strategic goals\. It helps organisations develop the talent they already have, reduce hiring and training costs, and make sure every role builds the capabilities the business needs\. | \["Data &amp; Analytics", "Enterprise Software", "AI"\] | True | \["AI", "Company website: AI/ML product", "Work Tech"\] | Lisbon programme member; location unconfirmed |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| startup\_id | text |
| name | text |
| website | text |
| description | text |
| sector\_tags | jsonb |
| ai\_tag | boolean |
| source\_sector\_labels | jsonb |
| location\_status | text |
| location\_evidence | jsonb |
| founded\_year | integer |
| sources | jsonb |
| source\_urls | jsonb |
| source\_ids | jsonb |
| possible\_duplicate | boolean |
| observed\_date | text |
| quality\_notes | jsonb |
| founded\_year\_evidence | jsonb |
| founded\_year\_conflict | text |
| municipality | text |
| website\_status | text |
| website\_check\_note | text |
| website\_checked\_date | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["saved#95;decisions"]
  n1["saved#95;leads"]
  n2["saved#95;startups"]
  n3["verify#95;cleanup"]
  n4["location#95;status"]
  n5["Startups"]
  n6["Programme leads"]
  n3 --> n4
  n0 --> n3
  n1 --> n3
  n2 --> n3
  n4 --> n6
  n4 --> n5
  n0 --> n3
  n1 --> n3
  n2 --> n3
```

- **saved\_decisions**: Existing classifications and version four AI decisions matched to current company identifiers\.
- **saved\_leads**: Published programme leads\.
- **saved\_startups**: Published companies\.
- **verify\_cleanup**: Apply only saved exclusions, fixed AI overrides and source\-aware routing, without fetching or classifying anything new\.
- **location\_status**: Route existing companies into their reviewed table\.
- **Startups**: sink
- **Programme leads**: sink

## Version history

- 2026-11-23T19:13:04.452599Z: v1: Adds public directories, university lists, the official startup cohort booklet and verified Seedtable profiles\. The dataset includes sector and AI tags and separates programme leads from Lisbon\-listed startups\.
- 2026-11-23T19:32:56.106269Z: v2: Stops explicit AI denials from triggering AI tags, cleans programme descriptions, and displays accented company names correctly\.
- 2026-11-23T22:03:56.266662Z: v3: Publish the cleanup first with merged companies, cleaned business fields, evidence\-backed founding years and company\-only descriptions\.
- 2026-11-23T22:38:34.627737Z: v4: Begin Stage 2 by merging the supplied Web Summit companies and checking up to 200 pending websites per publication, preserving all other rows for following batches\.
- 2026-11-23T23:13:11.223335Z: v5: Adds the Web Summit company seeds and checks all company websites, with corrected AI tags, company names, duplicate merges and non\-startup removals\. Preserves useful business descriptions while removing personal details\.
- 2026-11-24T02:18:41.022278Z: v6: Verifies programme leads for Lisbon\-area bases and adds Startup Portugal's metropolitan companies\. Reuses recent live website checks, retries unavailable sites with short limits, and corrects AI labels, names, duplicates and specified exclusions\.
- 2026-11-24T02:35:40.041188Z: v7: Preserves company brand styling and checks ecosystem descriptions against structured product fields before publishing them\.
- 2026-11-24T04:07:50.761863Z: v8: Prepares the requested public sources for Stage 4, reuses earlier website checks, and preserves company\-only evidence and accurate website availability statuses\.
- 2026-11-24T04:48:25.512018Z: v9: Company classifications retry incomplete responses in smaller groups\. Stage 3 can finish from its saved research while Stage 4 stays on hold\.
- 2026-11-24T07:05:15.799088Z: v10: Apply the urgent saved\-data cleanup: remove reviewed non\-startups, restore agreed AI values and move insufficiently supported unavailable companies to Programme leads\.

## Recorded repairs

- 2026-11-24T04:30:35.890385Z: no change
- 2026-11-24T04:31:17.969078Z: repaired
- 2026-11-24T04:40:08.773806Z: repaired
- 2026-11-24T04:58:17.743261Z: repaired
- 2026-11-24T05:02:24.383466Z: repaired

[Get the full dataset for free](https://www.jsonify.com/datasets/lisbon-startups-e70fafe5848d?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
