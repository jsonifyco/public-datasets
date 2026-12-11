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

| legal\_form | team\_size\_named | managing\_directors | managing\_directors\_count | open\_jobs\_count | b2b\_evidence | firm\_score | employee\_count\_range |
| --- | --- | --- | --- | --- | --- | --- | --- |
| GmbH | 32 | Frieder Barth, Svea Bielert | 2 | None | Unsere glücklichen Kunden Erfahre, wie wir maßgeschneiderte Konzepte entwickeln – individuell abgestimmt auf die Herausforderungen und Anliegen deines Unternehmens\. | 5 | None |
| AG | 28 | None | None | None | Sie möchten Ihren Mitarbeitenden neue Entwicklungsimpulse geben? | 5 | None |
| AG | 20 | Markus Renevey | 1 | None | Wir stärken die Resilienz von Mitarbeitenden, Führungskräften, Jugendlichen, Bürgern – schweizweit und online in 4 Sprachen für KMUs, Grossunternehmen, Behörden\. | 5 | None |
| GmbH | 9 | None | None | None | Wir buchen regelmäßig Laganda mit Michael und seinem Team, um unsere Offsite\-Meetings zu einem unvergesslichen Erlebnis zu machen\. | 5 | None |
| GmbH | 6 | Ulrike Jänicke, Claudia Pfeifer | 2 | None | Gründe für Auftragscoaching Begleitung neuer Führungpositionen Weiterentwicklung ausersehener Potenzialträger Coaching als Bestandteil eines Programms für Führungskräfteentwicklung | 5 | None |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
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
| company\_name | text |
| website | text |
| country | text |
| city | text |
| size\_signal | text |
| size\_source\_url | text |
| coaching\_focus | jsonb |
| target\_clients | text |
| digital\_ai\_signal | text |
| digital\_ai\_evidence\_quote | text |
| digital\_ai\_evidence\_url | text |
| source\_url | text |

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
