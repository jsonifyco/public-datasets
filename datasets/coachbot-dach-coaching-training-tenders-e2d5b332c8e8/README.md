# DACH Coaching and Training Tenders

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Public coaching, leadership development, training and e\-learning tender notices in Germany, Austria and Switzerland\.

[Get the full dataset for free](https://www.jsonify.com/datasets/coachbot-dach-coaching-training-tenders-e2d5b332c8e8?action=get) — CSV or JSON · Email required

- Refresh: daily
- Active pipeline version: 7
- Last published: 2026-12-10T08:01:41.362486Z

## The brief

> I need this data: Public coaching, leadership development, training and e\-learning tender notices in Germany, Austria and Switzerland\.

Summary from the public dataset description.

## Coachbot \| DACH Coaching &amp; Training Tenders / Tenders

319 total rows · 50 sampled · Output revision 10
Published: 2026-12-10T08:01:41.362486Z · Producing pipeline version: 7

[CSV sample](outputs/adb23efa953e/tenders-7e626c78fe5c/sample.csv) · [JSON sample](outputs/adb23efa953e/tenders-7e626c78fe5c/sample.json) · [Schema](outputs/adb23efa953e/tenders-7e626c78fe5c/schema.json)

| buyer | category | country | cpv\_codes | currency | deadline\_date | estimated\_value | notice\_url |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Deutsche Gesellschaft für Internationale Zusammenarbeit \(GIZ\) GmbH | training &amp; L&amp;D | DE | \["65300000"\] | None | None | None | [https://oeffentlichevergabe\.de/ui/de/search/details?noticeId=25877440&amp;noticeVersion=1](<https://oeffentlichevergabe.de/ui/de/search/details?noticeId=25877440&amp;noticeVersion=1>) |
| Bundesagentur für Arbeit, Regionales Einkaufszentrum Nord | coaching | DE | \["80400000"\] | None | None | None | [https://oeffentlichevergabe\.de/ui/de/search/details?noticeId=81e13dcb\-38c8\-4be3\-96d9\-c0e2e6d55fbc&amp;noticeVersion=01](<https://oeffentlichevergabe.de/ui/de/search/details?noticeId=81e13dcb-38c8-4be3-96d9-c0e2e6d55fbc&amp;noticeVersion=01>) |
| Ärztekammer für Wien | e\-learning | AT | \["72000000", "80000000", "80320000", "80420000", "80520000", "80530000"\] | None | 2026\-10\-23 | None | [https://ted\.europa\.eu/de/notice/\-/detail/663380\-2026](<https://ted.europa.eu/de/notice/-/detail/663380-2026>) |
| Die Autobahn GmbH des Bundes | training &amp; L&amp;D | DE | \["80500000"\] | None | None | None | [https://oeffentlichevergabe\.de/ui/de/search/details?noticeId=25966602&amp;noticeVersion=2](<https://oeffentlichevergabe.de/ui/de/search/details?noticeId=25966602&amp;noticeVersion=2>) |
| BVC Behörde für Finanzen und Bezirke | training &amp; L&amp;D | DE | \["79414000", "79430000", "79633000"\] | None | 2026\-12\-08 | None | [https://ted\.europa\.eu/de/notice/\-/detail/774414\-2026](<https://ted.europa.eu/de/notice/-/detail/774414-2026>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| buyer | text |
| category | text |
| country | text |
| cpv\_codes | jsonb |
| currency | text |
| deadline\_date | text |
| estimated\_value | double precision |
| notice\_url | text |
| published\_date | text |
| short\_description | text |
| title | text |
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

## Recorded repairs

- 2026-12-08T19:01:56.411512Z: no change
- 2026-12-08T19:02:05.689498Z: repaired
- 2026-12-08T19:30:24.245309Z: repaired

[Get the full dataset for free](https://www.jsonify.com/datasets/coachbot-dach-coaching-training-tenders-e2d5b332c8e8?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
