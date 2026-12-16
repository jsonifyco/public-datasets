# DACH Coaching Companies

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.



[Get the full dataset for free](https://www.jsonify.com/datasets/dach-coaching-companies-036620ce72e4?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-12-10T20:02:39.963307Z

## DACH Coaching Companies / companies

16 total rows · 10 sampled · Output revision 2
Published: 2026-12-10T20:02:39.963307Z · Producing pipeline version: Unknown

[CSV sample](outputs/9c4a72945393/companies-1701cfb023a1/sample.csv) · [JSON sample](outputs/9c4a72945393/companies-1701cfb023a1/sample.json) · [Schema](outputs/9c4a72945393/companies-1701cfb023a1/schema.json)

| company\_name | website | country | source\_url | city | target\_clients | coaching\_focus | digital\_ai\_signal |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FRIEDERBARTH GmbH | [https://friederbarth\.de/](<https://friederbarth.de/>) | DE | [https://friederbarth\.de/coaching](<https://friederbarth.de/coaching>) | Hamburg | Both | \["Individual coaching", "Role transition coaching", "Conflict coaching", "Change coaching", "Leadership development"\] | Online coaching |
| mpw Beratungsteam AG | [http://mpw\.ch/](<http://mpw.ch/>) | CH | [http://mpw\.ch/files/318r\_mpw\_Produkteblatt\_DE\_Management\_Development\_Trainings\.pdf](<http://mpw.ch/files/318r_mpw_Produkteblatt_DE_Management_Development_Trainings.pdf>) | Zürich | Corporate/B2B | \["Career coaching", "Leadership development"\] | Not found on checked pages |
| Swiss Resilience Hub AG | [https://sr\-hub\.ch/](<https://sr-hub.ch/>) | CH | [https://sr\-hub\.ch/wp\-content/uploads/2025/12/SRH\_staerkende\_Angebote\_2026\.pdf](<https://sr-hub.ch/wp-content/uploads/2025/12/SRH_staerkende_Angebote_2026.pdf>) | Zürich | Both | \["Leadership coaching", "Individual coaching", "Resilience coaching", "Team resilience development"\] | Digital programme |
| Laganda GmbH | [https://laganda\.de/](<https://laganda.de/>) | DE | [https://laganda\.de/leistungen/sport/](<https://laganda.de/leistungen/sport/>) | Stuttgart | Both | \["Team development", "Leadership development", "Mental performance coaching", "Sports performance coaching"\] | Online coaching |
| ABIS Consulting | [https://www\.abis\-consulting\.de/](<https://www.abis-consulting.de/>) | DE | [https://www\.abis\-consulting\.de/fileadmin/user\_upload/Flyer/Flyer\_ABIS\_Fuehrungskraefteentwicklung\.pdf](<https://www.abis-consulting.de/fileadmin/user_upload/Flyer/Flyer_ABIS_Fuehrungskraefteentwicklung.pdf>) | Leipzig | Both | \["Business coaching", "Executive coaching", "Leadership development", "Career coaching"\] | Not found on checked pages |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| company\_name | text |
| website | text |
| country | text |
| source\_url | text |
| city | text |
| target\_clients | text |
| coaching\_focus | jsonb |
| digital\_ai\_signal | text |
| digital\_ai\_evidence\_quote | text |
| digital\_ai\_evidence\_url | text |
| size\_signal | text |
| size\_source\_url | text |
| legal\_form | text |
| team\_size\_named | integer |
| managing\_directors | text |
| managing\_directors\_count | integer |
| open\_jobs\_count | text |
| b2b\_evidence | text |
| firm\_score | integer |
| employee\_count\_range | text |
| team\_names | jsonb |
| open\_job\_titles | jsonb |
| legal\_source\_url | text |
| legal\_quote | text |
| practitioners\_source\_url | text |
| practitioners\_quote | text |
| team\_source\_url | text |
| team\_quote | text |
| jobs\_source\_url | text |
| jobs\_quote | text |
| directors\_source\_url | text |
| directors\_quote | text |
| management\_source\_url | text |
| management\_quote | text |
| b2b\_source\_url | text |
| b2b\_quote | text |
| plural\_source\_url | text |
| plural\_quote | text |
| band\_source\_url | text |
| band\_quote | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["plan"]
  n1["directory"]
  n2["select#95;profiles"]
  n3["member#95;detail"]
  n4["select#95;sites"]
  n5["screen#95;company"]
  n6["publish#95;companies"]
  n7["companies"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n6 --> n7
```

- **plan**: Start with public provider and association directories for Germany, Austria and Switzerland\.
- **directory**: Follow public listing pages and collect provider sites or links to their member profiles\.
- **select\_profiles**: Remove repeated directory discoveries and mix the countries and association types before checking profiles\.
- **member\_detail**: Resolve the public member profile to the website of the coaching business it represents\.
- **select\_sites**: Consolidate repeated website hosts while retaining each business’s best association citation\.
- **screen\_company**: Verify the business, its programmes, audiences, size and digital offers on the public provider site\.
- **publish\_companies**: Save distinct companies, putting corporate coaching providers and documented teams first\.
- **companies**: sink

## Version history

- 2026-12-07T17:22:07.109423Z: v1: Require sourced size and city for every company while ranking corporate providers first\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/dach-coaching-companies-036620ce72e4?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
