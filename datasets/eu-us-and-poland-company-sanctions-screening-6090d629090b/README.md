# EU, US and Poland Company Sanctions Screening

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Company sanctions screening against EU, US OFAC and Polish national sanctions sources\.

[Get the full dataset for free](https://www.jsonify.com/datasets/eu-us-and-poland-company-sanctions-screening-6090d629090b?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-11-27T09:37:45.861406Z

## The brief

> I need this data: Company sanctions screening against EU, US OFAC and Polish national sanctions sources\.

Summary from the public dataset description.

## Company Sanctions Screening / screenings

3 total rows · 3 sampled · Output revision 4
Published: 2026-11-27T09:37:45.861406Z · Producing pipeline version: 1

[CSV sample](outputs/3fbfd82ef2f0/screenings-bf33fa3c864f/sample.csv) · [JSON sample](outputs/3fbfd82ef2f0/screenings-bf33fa3c864f/sample.json) · [Schema](outputs/3fbfd82ef2f0/screenings-bf33fa3c864f/schema.json)

| company\_name | jurisdiction | match\_count | screening\_result | checked\_at | source\_updated | coverage | review\_note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Sberbank | Poland | 0 | no\_list\_match\_found | 2026\-11\-27T09:35:02\.393528\+00:00 | \{"page\_publication": "Lista osób i podmiotów objętych sankcjami 169\.0 03\.11\.2026 10:13 Jakub Kolasiński"} | Polish MSWiA national company sanctions table, excluding entries with a removal date\. Names matched using exact, fuzzy &gt;=85 and whole\-name containment; mentions only in grounds do not count\. | Name screening only, not identity confirmation or legal clearance\. No match does not mean not sanctioned\. Ownership/control, country\-wide, sectoral and trade/export restrictions outside these lists are not assessed\. Review identifiers and applicable law before acting\. |
| Sberbank | EU | 1 | name\_match\_requires\_identity\_review | 2026\-11\-27T09:35:05\.312963\+00:00 | \{"generation\_date": "2026\-11\-27T09:52:33\.411\+01:00"} | EU consolidated financial sanctions \(asset\-freeze\) entities and aliases; exact, fuzzy &gt;=85, and whole\-name containment matching\. | Name screening only, not identity confirmation or legal clearance\. No match does not mean not sanctioned\. Ownership/control, country\-wide, sectoral and trade/export restrictions outside these lists are not assessed\. Review identifiers and applicable law before acting\. |
| Sberbank | US | 92 | possible\_matches\_require\_review | 2026\-11\-27T09:35:09\.870962\+00:00 | \{"sdn": "SDN List last updated on: 11/23/2026 12:32:46 PM", "non\_sdn": "Non\-SDN List last updated on: 11/4/2026 12:33:06 PM"} | US OFAC SDN and non\-SDN entity search, including source alias results, minimum source score 85\. Non\-SDN restrictions vary by list and programme\. | Name screening only, not identity confirmation or legal clearance\. No match does not mean not sanctioned\. Ownership/control, country\-wide, sectoral and trade/export restrictions outside these lists are not assessed\. Review identifiers and applicable law before acting\. |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| company\_name | text |
| jurisdiction | text |
| match\_count | integer |
| screening\_result | text |
| checked\_at | text |
| source\_updated | jsonb |
| coverage | text |
| review\_note | text |
| source\_url | text |
| matches | jsonb |

## How the pipeline works

```mermaid
flowchart LR
  n0["prepare"]
  n1["screen"]
  n2["prepare#95;details"]
  n3["identity#95;details"]
  n4["assemble"]
  n5["screenings"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
```

- **prepare**: Validate the company name and prepare separate EU, US and Polish checks\.
- **screen**: Check company names and aliases against current EU financial sanctions and US OFAC SDN and non\-SDN lists, and the Polish national sanctions list\. Keep possible matches separate from exact names\.
- **prepare\_details**: Group US name matches by their official entity identifier for identity evidence lookup\.
- **identity\_details**: Read official OFAC aliases, identifiers, addresses and restriction details once per matched entity\.
- **assemble**: Attach verified identity evidence to every US name match and preserve all three jurisdiction results\.
- **screenings**: One screening result per jurisdiction, with all candidate matches and review limitations\.

## Version history

- 2026-11-27T09:26:34.793071Z: v1: Added company\-name screening across EU, US and Polish government sanctions lists with official evidence and clear review outcomes\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/eu-us-and-poland-company-sanctions-screening-6090d629090b?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
