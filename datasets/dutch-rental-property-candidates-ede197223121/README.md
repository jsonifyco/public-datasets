# Dutch Rental Property Candidates

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Dutch rental property candidates with rents in EUR, property details, source observations, and cost\-ambiguity flags\. The published dataset contains 299 rental listing candidates\.

[Get the full dataset for free](https://www.jsonify.com/datasets/dutch-rental-property-candidates-ede197223121?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-11-16T10:31:45.634983Z

## The brief

> I need this data: Dutch rental property candidates with rents in EUR, property details, source observations, and cost\-ambiguity flags\. The published dataset contains 299 rental listing candidates\.

Summary from the public dataset description.

## Dutch rental property candidates / rentals

299 total rows · 50 sampled · Output revision 1
Published: 2026-11-16T10:31:45.634983Z · Producing pipeline version: 1

[CSV sample](outputs/8dc04f188e90/rentals-14788a425070/sample.csv) · [JSON sample](outputs/8dc04f188e90/rentals-14788a425070/sample.json) · [Schema](outputs/8dc04f188e90/rentals-14788a425070/schema.json)

| city | monthly\_rent\_eur | bedrooms | street | service\_costs\_eur | url | source\_urls | source |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Utrecht | 2250 | 2 | Hartingstraat 250 | None | [https://www\.pararius\.com/apartment\-for\-rent/utrecht/cc856d52/hartingstraat](<https://www.pararius.com/apartment-for-rent/utrecht/cc856d52/hartingstraat>) | \["[https://www\.pararius\.com/apartment\-for\-rent/utrecht/cc856d52/hartingstraat](<https://www.pararius.com/apartment-for-rent/utrecht/cc856d52/hartingstraat>)"\] | Pararius |
| Utrecht | 1950 | 2 | Piet Heinstraat 1 A | 40 | [https://www\.pararius\.com/apartment\-for\-rent/utrecht/be7c364c/piet\-heinstraat](<https://www.pararius.com/apartment-for-rent/utrecht/be7c364c/piet-heinstraat>) | \["[https://www\.pararius\.com/apartment\-for\-rent/utrecht/be7c364c/piet\-heinstraat](<https://www.pararius.com/apartment-for-rent/utrecht/be7c364c/piet-heinstraat>)"\] | Pararius |
| The Hague | 810 | None | Medemblikstraat | None | [https://www\.pararius\.com/studio\-for\-rent/den\-haag/40eaaf64/medemblikstraat](<https://www.pararius.com/studio-for-rent/den-haag/40eaaf64/medemblikstraat>) | \["[https://www\.pararius\.com/studio\-for\-rent/den\-haag/40eaaf64/medemblikstraat](<https://www.pararius.com/studio-for-rent/den-haag/40eaaf64/medemblikstraat>)"\] | Pararius |
| Rotterdam | 727 | None | Berkelselaan | None | [https://www\.pararius\.com/room\-for\-rent/rotterdam/bbc44c0d/berkelselaan](<https://www.pararius.com/room-for-rent/rotterdam/bbc44c0d/berkelselaan>) | \["[https://www\.pararius\.com/room\-for\-rent/rotterdam/bbc44c0d/berkelselaan](<https://www.pararius.com/room-for-rent/rotterdam/bbc44c0d/berkelselaan>)"\] | Pararius |
| Rotterdam | 1850 | 2 | Nieuwe Binnenweg | 50 | [https://www\.pararius\.com/apartment\-for\-rent/rotterdam/e955fe72/nieuwe\-binnenweg](<https://www.pararius.com/apartment-for-rent/rotterdam/e955fe72/nieuwe-binnenweg>) | \["[https://www\.pararius\.com/apartment\-for\-rent/rotterdam/e955fe72/nieuwe\-binnenweg](<https://www.pararius.com/apartment-for-rent/rotterdam/e955fe72/nieuwe-binnenweg>)"\] | Pararius |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| city | text |
| monthly\_rent\_eur | double precision |
| bedrooms | integer |
| street | text |
| service\_costs\_eur | double precision |
| url | text |
| source\_urls | jsonb |
| source | text |
| sources | jsonb |
| source\_listings | jsonb |
| listing\_type | text |
| advertised\_living\_area\_m2 | double precision |
| size\_m2 | double precision |
| size\_basis | text |
| rooms | integer |
| neighbourhood | text |
| postcode | text |
| available\_from | text |
| furnishing | text |
| energy\_label | text |
| rent\_inclusions | text |
| rent\_conflict | boolean |
| rent\_basis\_unclear | boolean |
| cost\_evidence | text |
| letting\_agent | text |
| listed\_date | text |
| days\_online | integer |
| match\_basis | text |
| collected\_at | text |
| listing\_id | text |
| property\_id | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["saved"]
  n1["prepare"]
  n2["rentals"]
  n1 --> n2
  n0 --> n1
  n0 --> n1
```

- **saved**: Read the existing saved snapshot without contacting sources\.
- **prepare**: Preserve the saved fields, correct documented QA issues where applicable, and sort for public reading\.
- **rentals**: Saved sample records with original observation dates\.

## Version history

- 2026-11-16T10:31:16.690909Z: v1: Publish a neutral saved rental sample with documented QA corrections\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/dutch-rental-property-candidates-ede197223121?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
