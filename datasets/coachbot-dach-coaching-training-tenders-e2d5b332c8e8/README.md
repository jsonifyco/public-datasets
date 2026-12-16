# DACH Coaching and Training Tenders

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Public coaching, leadership development, training and e\-learning tender notices in Germany, Austria and Switzerland\.

[Get the full dataset for free](https://www.jsonify.com/datasets/coachbot-dach-coaching-training-tenders-e2d5b332c8e8?action=get) — CSV or JSON · Email required

- Refresh: daily
- Active pipeline version: 8
- Last published: 2026-12-15T07:56:28.775196Z

## The brief

> I need this data: Public coaching, leadership development, training and e\-learning tender notices in Germany, Austria and Switzerland\.

Summary from the public dataset description.

## Coachbot \| DACH Coaching &amp; Training Tenders / Tenders

312 total rows · 50 sampled · Output revision 15
Published: 2026-12-15T07:56:28.775196Z · Producing pipeline version: 8

[CSV sample](outputs/adb23efa953e/tenders-7e626c78fe5c/sample.csv) · [JSON sample](outputs/adb23efa953e/tenders-7e626c78fe5c/sample.json) · [Schema](outputs/adb23efa953e/tenders-7e626c78fe5c/schema.json)

| title | buyer | estimated\_value | currency | category | country | cpv\_codes | deadline\_date |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Environment Agency Austria / TRATOLOW II \- Capacity Building for EU ETS, MRVA and carbon pricing 2027 – 2029 | Umweltbundesamt Gesellschaft mit beschränkter Haftung \(UBA\-GmbH\) / Environment Agency Austria | None | None | training &amp; L&amp;D | AT | \["79951000", "80510000", "80540000", "90713000"\] | 2026\-11\-27 |
| Formation des équipes de cuisine des établissements de restauration collective de l’Etat de Vaud en gestion directe | Etat de vaud \- Département de l'agriculture, de la durabilité, du climat et du numérique \- Secrétariat général \- Office cantonal de la durabilité et du climat | None | None | training &amp; L&amp;D | CH | \["80530000"\] | 2027\-02\-02 |
| Abschluss eines Vertrages für Dolmetscherdienste des Gesundheitsreferates München | Landeshauptstadt München, Gesundheitsreferat | 574789\.93 | EUR | training &amp; L&amp;D | DE | \["79540000"\] | None |
| Aufbau\-Fahrsicherheitstraining mit PKWs | Deutscher Bundestag \- Vergabereferat | None | None | training &amp; L&amp;D | DE | \["80410000"\] | 2026\-11\-11 |
| B\.A\.C\.K\. Beruflicher Einstieg, Angebote nutzen, Chancen ergreifen, Kompromisse finden \- Merseburg | Eigenbetrieb für Arbeit \- Jobcenter Saalekreis | None | None | coaching | DE | \["50", "51", "55", "66", "70", "71", "75", "77", "79", "80", "85", "90", "92", "98"\] | None |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| buyer | text |
| estimated\_value | double precision |
| currency | text |
| category | text |
| country | text |
| cpv\_codes | jsonb |
| deadline\_date | text |
| notice\_url | text |
| published\_date | text |
| short\_description | text |
| title\_en | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["verified#95;notices"]
  n1["plan#95;sources"]
  n2["read#95;sources"]
  n3["distinct#95;links"]
  n4["read#95;details"]
  n5["resume#95;verified#95;details"]
  n6["reconcile"]
  n7["prepare#95;readable"]
  n8["sort#95;newest"]
  n9["Tenders"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n6 --> n7
  n7 --> n8
  n8 --> n9
  n0 --> n1
  n0 --> n5
```

- **verified\_notices**: Previously read source notices with their detail fields
- **plan\_sources**: Set the rolling publication window and prepare fresh reads for the public notice sources\.
- **read\_sources**: Read complete TED and USP result pages, Bund matches, and dated German notice archives\.
- **distinct\_links**: Merge repeated search hits before reading the individual notices\.
- **read\_details**: Verify national notice details and fill published dates, offer deadlines, classifications and estimates where stated\.
- **resume\_verified\_details**: Pass the verified detail rows into notice reconciliation\.
- **reconcile**: Keep verified in\-window tender notices and merge confirmed cross\-posts without combining distinct notices or lots\.
- **prepare\_readable**: Translate titles into concise English, write short source\-grounded summaries, and assign one requested category\.
- **sort\_newest**: Sort the saved tender notices by newest publication date first\.
- **Tenders**: sink

## Version history

- 2026-12-08T13:40:43.545152Z: v1: The sample excludes awarded contracts and purchases where training is incidental\. It preserves separately tendered training and uses closing dates from the original public notices\.
- 2026-12-08T14:45:36.891743Z: v2: Exclude Austrian awards from the sample and summarize short TED notices using their published training lots\.
- 2026-12-08T15:39:11.963605Z: v3: Merge the German and European copies of the Göppingen tender and give its English title the vocational training scope stated by the buyer\.
- 2026-12-08T18:51:35.255075Z: v4: Exclude manufacturer\-only instruction and accommodation purchases, preserve genuine training lots and correct tender summaries and deadlines\.
- 2026-12-08T20:21:16.366037Z: v5: Exclude whole\-procurement cancellations and venue\-only bookings, and preserve the linked notice’s date and source\-backed description\.
- 2026-12-08T21:33:19.719349Z: v6: Exclude document\-management and administrative software purchases with bundled user instruction while preserving separately advertised training\.
- 2026-12-08T22:50:07.415724Z: v7: Exclude combined IT development and rollout contracts when the instruction is bundled into implementation\. Retain independently tendered training and e\-learning\.
- 2026-12-12T07:48:26.576024Z: v8: The update expands verified vocational training codes before checking translations and uses the notice text to clarify ambiguous titles\. Successfully verified English titles are reused on refresh\.

## Recorded repairs

- 2026-12-08T19:01:56.411512Z: no change
- 2026-12-08T19:02:05.689498Z: repaired
- 2026-12-08T19:30:24.245309Z: repaired
- 2026-12-12T07:43:35.603265Z: no change
- 2026-12-12T07:43:54.236493Z: repaired
- 2026-12-12T07:44:45.066714Z: no change
- 2026-12-12T07:47:20.193602Z: no change
- 2026-12-12T07:48:33.140607Z: repaired
- 2026-12-12T08:07:24.401362Z: repaired

[Get the full dataset for free](https://www.jsonify.com/datasets/coachbot-dach-coaching-training-tenders-e2d5b332c8e8?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
