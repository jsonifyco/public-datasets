# Public Utilities, Insurance and Telecom Offers

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Public examples of utilities, insurance and telecom offers, with prices, terms and service details where available\.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-utilities-insurance-and-telecom-fa0cb6d8cd06?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-12-15T15:44:04.121061Z

## The brief

> I need this data: Public examples of utilities, insurance and telecom offers, with prices, terms and service details where available\.

Summary from the public dataset description.

## Public utilities insurance and telecom / Examples

44 total rows · 10 sampled · Output revision 1
Published: 2026-12-15T15:44:04.121061Z · Producing pipeline version: 1

[CSV sample](outputs/149ff3366b66/examples-e68ee04dff59/sample.csv) · [JSON sample](outputs/149ff3366b66/examples-e68ee04dff59/sample.json) · [Schema](outputs/149ff3366b66/examples-e68ee04dff59/schema.json)

| title | monthly\_price | currency | advertised\_price | price | price\_per\_28\_days | price\_per\_kwh | off\_peak\_price\_per\_kwh |
| --- | --- | --- | --- | --- | --- | --- | --- |
| NOS 15\-day unlimited mobile data | None | EUR | None | 10 | None | None | None |
| Vodafone CallYa Allnet Flat S | None | EUR | None | None | 9\.99 | None | None |
| Virgin Media M125 Fibre Broadband | None | GBP | 23\.99 | None | None | None | None |
| Movistar Prepago Plus | None | EUR | None | 10 | None | None | None |
| Three 30 GB SIM Lite | None | GBP | 10 | None | None | None | None |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| monthly\_price | double precision |
| currency | text |
| advertised\_price | double precision |
| price | double precision |
| price\_per\_28\_days | double precision |
| price\_per\_kwh | double precision |
| off\_peak\_price\_per\_kwh | double precision |
| maximum\_price\_per\_kwh | integer |
| monthly\_delivery\_charge | double precision |
| additional\_delivery\_price\_per\_kwh | double precision |
| out\_of\_bundle\_price\_per\_minute | double precision |
| standard\_call\_setup\_fee | double precision |
| setup\_fee | integer |
| activation\_fee | integer |
| one\_time\_fee | double precision |
| reward\_card\_value | integer |
| annual\_public\_charging\_voucher | integer |
| source\_url | text |
| source\_category | text |
| provider | text |
| country\_code | text |
| city | text |
| region | text |
| price\_period | text |
| price\_basis | text |
| monthly\_price\_is\_from | boolean |
| price\_is\_starting\_from | boolean |
| minimum\_term\_months | integer |
| plan\_period\_days | integer |
| data\_gb | integer |
| base\_data\_gb | integer |
| promotional\_data\_gb | integer |
| mobile\_data\_gb | jsonb |
| unlimited\_data | boolean |
| prepaid | boolean |
| network\_generation | text |
| download\_mbps | integer |
| average\_download\_mbps | integer |
| typical\_download\_mbps | integer |
| max\_download\_mbps | integer |
| upload\_mbps | integer |
| download\_speed\_basis | text |
| included\_kwh\_monthly | integer |
| home\_charging\_kwh\_per\_month | integer |
| off\_peak\_start\_local | text |
| off\_peak\_end\_local | text |
| hours\_day | text |
| opens\_local | text |
| closes\_local | text |
| accidental\_damage\_cover | boolean |
| windscreen\_repair\_cover | boolean |
| windscreen\_repairs\_included | boolean |
| replacement\_car\_cover | text |
| vehicle\_recovery\_cover | boolean |
| covers\_hail | boolean |
| covers\_falling\_branches | boolean |
| covers\_animal\_collisions | boolean |
| parking\_available | boolean |
| appointments\_available | boolean |
| sponsored\_placement | boolean |
| source\_slug | text |
| original\_dataset\_id | text |
| original\_dataset\_version | integer |

## How the pipeline works

```mermaid
flowchart LR
  n0["snapshot#95;d"]
  n1["snapshot#95;c"]
  n2["snapshot#95;b"]
  n3["snapshot#95;a"]
  n4["select#95;examples"]
  n5["Examples"]
  n4 --> n5
  n0 --> n4
  n1 --> n4
  n2 --> n4
  n3 --> n4
```

- **snapshot\_d**: Approved saved public examples, group 4\.
- **snapshot\_c**: Approved saved public examples, group 3\.
- **snapshot\_b**: Approved saved public examples, group 2\.
- **snapshot\_a**: Approved saved public examples, group 1\.
- **select\_examples**: Select one approved public example per source from the four saved snapshots and keep only the permitted fields\.
- **Examples**: Public telecom, insurance and utility examples with snapshot provenance\.

## Version history

- 2026-12-15T15:43:32.261312Z: v1: Added a one\-time table of approved public utility, insurance and telecom examples from four saved snapshots\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-utilities-insurance-and-telecom-fa0cb6d8cd06?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
