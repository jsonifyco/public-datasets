# German Company Register Sample

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

German company register sample with current company details, recent register announcements, and references to register records and PDF evidence\.

[Get the full dataset for free](https://www.jsonify.com/datasets/german-company-register-partnerpal-sample-2d916c5a95b6?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 2
- Last published: 2026-11-25T01:54:26.952360Z

## The brief

> I need this data: German company register sample with current company details, recent register announcements, and references to register records and PDF evidence\.

Summary from the public dataset description.

## German Company Register Sample / companies

100 total rows · 10 sampled · Output revision 2
Published: 2026-11-25T01:54:26.952360Z · Producing pipeline version: 2

[CSV sample](outputs/f2802c8c33f5/companies-1701cfb023a1/sample.csv) · [JSON sample](outputs/f2802c8c33f5/companies-1701cfb023a1/sample.json) · [Schema](outputs/f2802c8c33f5/companies-1701cfb023a1/schema.json)

| company\_name | registered\_address | share\_capital | currency | source\_url | business\_purpose | status | legal\_form |
| --- | --- | --- | --- | --- | --- | --- | --- |
| GWTS Bau GmbH | Obenhauptstraße 7, 22335 Hamburg | 25000 | EUR | [https://www\.handelsregister\.de/rp\_web/welcome\.xhtml](<https://www.handelsregister.de/rp_web/welcome.xhtml>) | Maurerarbeiten, Innen\- und Außenputzarbeiten, Fugenarbeiten, Trockenbau, Spachtelarbeiten, WDVS\-Arbeiten, Garten\- und Landschaftsbau\. | active | Gesellschaft mit beschränkter Haftung |
| Planck Capital UG \(haftungsbeschränkt\) | c/o Embold Technologies GmbH, Ludwigstraße 31, 60327 Frankfurt am Main | 1000 | EUR | [https://www\.handelsregister\.de/rp\_web/welcome\.xhtml](<https://www.handelsregister.de/rp_web/welcome.xhtml>) | Erwerb, das Halten, Verwalten sowie die Veräußerung von Beteiligungen an anderen Unternehmen\. | in liquidation | Gesellschaft mit beschränkter Haftung |
| IVY &amp; Friends Hamburg GmbH &amp; Co\. KG | Gaußstraße 190, 22765 Hamburg | None | EUR | [https://www\.handelsregister\.de/rp\_web/welcome\.xhtml](<https://www.handelsregister.de/rp_web/welcome.xhtml>) | None | active | Kommanditgesellschaft |
| Duftar GmbH | Friedrichstraße 123, 10117 Berlin | 25000 | EUR | [https://www\.handelsregister\.de/rp\_web/welcome\.xhtml](<https://www.handelsregister.de/rp_web/welcome.xhtml>) | Die Erbringung von IT\-Dienstleistungen\., insbesondere die Entwicklung von Software und Webdesign, Systembetreuung und Systemverwaltung sowie der Vertrieb und die Vermittlung von Handel mit Software und Hardwareprodukten\. | active | Gesellschaft mit beschränkter Haftung |
| A\. Eiendom Alt\-Tegel GmbH | c/o Athanor Urban Partners GmbH, Kantstraße 99, 10627 Berlin | 25000 | EUR | [https://www\.handelsregister\.de/rp\_web/welcome\.xhtml](<https://www.handelsregister.de/rp_web/welcome.xhtml>) | Der Erwerb von Grundstücken, grundstückseigenen Rechten und von Geschäftsanteilen an Grundstücksgesellschaften sowie deren Veräußerung, Bewirtschaftung und Verwaltung\. Die Gesellschaft übt keine Tätigkeit gem\. § 34 c Gewerbeordnung aus, insbesondere keine Maklertätigkeit\. | active | Gesellschaft mit beschränkter Haftung |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| company\_name | text |
| registered\_address | text |
| share\_capital | double precision |
| currency | text |
| source\_url | text |
| business\_purpose | text |
| status | text |
| legal\_form | text |
| register\_type | text |
| register\_number | text |
| register\_court | text |
| officers | jsonb |
| latest\_event\_date | text |
| latest\_event\_type | text |
| latest\_event\_summary | text |
| current\_data\_verified | boolean |
| collected\_at | text |
| collection\_notes | jsonb |
| unconfirmed\_fields | jsonb |
| chronological\_checked | boolean |
| chronological\_printout\_evidence | jsonb |
| chronological\_printout\_url | text |
| current\_printout\_evidence | jsonb |
| current\_printout\_url | text |
| has\_recent\_kyb\_change | boolean |
| latest\_announcement\_reference | text |
| latest\_event\_reference | text |
| latest\_event\_source | text |
| recent\_register\_entries | jsonb |
| register\_reference | text |
| company\_id | text |

## German Company Register Sample / register\_events

102 total rows · 50 sampled · Output revision 2
Published: 2026-11-25T01:54:26.952360Z · Producing pipeline version: 2

[CSV sample](outputs/f2802c8c33f5/register-events-516084203f34/sample.csv) · [JSON sample](outputs/f2802c8c33f5/register-events-516084203f34/sample.json) · [Schema](outputs/f2802c8c33f5/register-events-516084203f34/schema.json)

| company\_name | announcement\_summary | event\_date | event\_type | source\_category | source\_url | register\_court | register\_type |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Kyros B AG | Kyros B AG \(Munich\) has filed a list of supervisory board members with the Munich local court register under § 106 AktG\. The filing alone does not state a new appointment or removal\. | 2026\-11\-12 | document\_filing | Submission of new documents | [https://www\.handelsregister\.de/rp\_web/welcome\.xhtml](<https://www.handelsregister.de/rp_web/welcome.xhtml>) | München | HRB |
| Q Elektroservice GmbH | Creditor notice under the Transformation Act for Q Elektroservice GmbH \(Berlin\) regarding a spin\-off: creditors of the participating entities may demand security within six months of the spin\-off's registration if they show their claim is endangered\. Creditors with preferential satisfaction rights from a statutorily protected, state\-supervised cover pool are excluded\. | 2026\-11\-24 | merger\_or\_conversion | Cancellation announcement under the Transformation Act | [https://www\.handelsregister\.de/rp\_web/welcome\.xhtml](<https://www.handelsregister.de/rp_web/welcome.xhtml>) | Berlin \(Charlottenburg\) | HRB |
| vwd TransactionSolutions AG | vwd TransactionSolutions AG \(Frankfurt am Main\) has filed a list of supervisory board members with the commercial register due to a change in the supervisory board's composition\. | 2026\-11\-23 | document\_filing | Submission of new documents | [https://www\.handelsregister\.de/rp\_web/welcome\.xhtml](<https://www.handelsregister.de/rp_web/welcome.xhtml>) | Frankfurt am Main | HRB |
| Treff Hotel Hamburg\-Bergedorf Betriebsgesellschaft mbH | The register court intends to delete the company Treff Hotel Hamburg\-Bergedorf Betriebsgesellschaft mbH ex officio under § 394 FamFG\. The objection period against the intended deletion is set at 3 months\. | 2026\-11\-18 | deletion\_or\_intended\_deletion | Cancellation announcement | [https://www\.handelsregister\.de/rp\_web/welcome\.xhtml](<https://www.handelsregister.de/rp_web/welcome.xhtml>) | Hamburg | HRB |
| XXL Media &amp; Werbung GmbH | The register court intends to delete XXL Media &amp; Werbung GmbH from the commercial register ex officio for lack of assets under § 394 FamFG\. The deadline for objections is set at three months\. | 2026\-11\-21 | deletion\_or\_intended\_deletion | Cancellation announcement | [https://www\.handelsregister\.de/rp\_web/welcome\.xhtml](<https://www.handelsregister.de/rp_web/welcome.xhtml>) | München | HRB |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| company\_name | text |
| announcement\_summary | text |
| event\_date | text |
| event\_type | text |
| source\_category | text |
| source\_url | text |
| register\_court | text |
| register\_type | text |
| register\_number | text |
| verification\_note | text |
| collected\_at | text |
| announcement\_reference | text |
| announcement\_text | text |
| register\_reference | text |
| announcement\_id | text |
| company\_id | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["previous#95;companies"]
  n1["discover"]
  n2["collect#95;current"]
  n3["select#95;complete"]
  n4["collect#95;company"]
  n5["split#95;tables"]
  n6["companies"]
  n7["register#95;events"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n0 --> n1
  n5 --> n6
  n5 --> n7
  n0 --> n1
```

- **previous\_companies**: Previously collected sample; retries incomplete companies and records replacements
- **discover**: Find recent announcements, retain the existing sample for retries, and rank additional same\-court candidates for a useful mix\.
- **collect\_current**: Retrieve current and chronological PDFs slowly; retry transient failures with fresh anonymous sessions and longer pauses\.
- **select\_complete**: Choose up to 100 complete companies across courts, favouring verified recent KYB changes and retaining reasons for replacements\.
- **collect\_company**: Classify each selected company's announcements and join citable references with retained PDF evidence\.
- **split\_tables**: Save one company snapshot and a separate row for each sampled company's recent announcement\.
- **companies**: Current register details for sampled German companies, with explicit unconfirmed\-field flags\.
- **register\_events**: Recent announcements for sampled companies; summaries remain blank if detail access fails\.

## Version history

- 2026-11-24T13:42:28.826313Z: v1: Created a one\-off German company register sample with current company details and a separate announcements table, including explicit missing\-data flags\.
- 2026-11-24T16:55:13.094397Z: v2: Adds meaningful event categories, slower recovery of missing details, complete\-record selection, citable references and retained current/chronological printouts\. Favours companies with verified recent KYB changes\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/german-company-register-partnerpal-sample-2d916c5a95b6?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
