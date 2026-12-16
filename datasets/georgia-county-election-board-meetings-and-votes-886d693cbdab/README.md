# Georgia County Election Board Meetings, Motions and Votes

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Georgia county election board motions and votes\. The dataset covers county board meeting actions; see the coverage and limitations for details\.

[Get the full dataset for free](https://www.jsonify.com/datasets/georgia-county-election-board-meetings-and-votes-886d693cbdab?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 21
- Last published: 2026-11-02T11:10:55.955034Z

## The brief

> I need this data: Georgia county election board motions and votes\. The dataset covers county board meeting actions; see the coverage and limitations for details\.

Summary from the public dataset description.

## Georgia Elections Board Meetings and Votes / meeting\_actions

1,269 total rows · 50 sampled · Output revision 3
Published: 2026-11-02T11:10:55.955034Z · Producing pipeline version: 21

[CSV sample](outputs/02a6e71cfebc/meeting-actions-7c510d42b127/sample.csv) · [JSON sample](outputs/02a6e71cfebc/meeting-actions-7c510d42b127/sample.json) · [Schema](outputs/02a6e71cfebc/meeting-actions-7c510d42b127/schema.json)

| board | county | state | meeting\_date | agenda\_item | motion | outcome | votes\_for |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Board of Voter Registrations and Elections | Forsyth | Georgia | 2026\-09\-01 | X\.A\. Hear challenges to the qualifications of voters — August 26, 2026 Bartelski Challenge | Dismiss the challenge for voter \#19 London Shannon\. | passed | None |
| Board of Voter Registrations and Elections | Gwinnett | Georgia | 2026\-05\-23 | Disposition of challenged/provisional ballots \(attached roll\-call chart\) | Accept challenged/provisional ballot for TIFFANY EBLING \(OP\) | passed | 5 |
| Board of Elections and Registration | Clayton | Georgia | 2026\-05\-12 | 13\. Adjournment of Board Meeting | Adjourn the regular board meeting\. | passed | None |
| Board of Elections and Registration | Clayton | Georgia | 2026\-06\-22 | 10\. Executive Session | Close the regular session at 5:10 PM and convene an executive session to discuss litigation and personnel matters\. | passed | 5 |
| Board of Voter Registrations and Elections | Forsyth | Georgia | 2026\-07\-07 | V\.D\. Special called meeting of June 19, 2026 \(precinct and polling place changes\) | Adopt the June 19, 2026 special called meeting minutes concerning precinct and polling place changes as prepared by staff\. | passed | None |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| board | text |
| county | text |
| state | text |
| meeting\_date | text |
| agenda\_item | text |
| motion | text |
| outcome | text |
| votes\_for | integer |
| votes\_against | integer |
| votes\_abstained | integer |
| checked\_at | text |
| evidence\_quote | text |
| meeting\_location | text |
| meeting\_summary | text |
| meeting\_time | text |
| meeting\_type | text |
| members\_present | jsonb |
| minutes\_status | text |
| minutes\_url | text |
| motion\_number | integer |
| named\_votes | jsonb |
| proposed\_by | text |
| record\_type | text |
| schedule\_url | text |
| seconded\_by | text |
| source\_index\_url | text |
| source\_notes | text |
| video\_timestamp | text |
| video\_url | text |
| vote\_tally\_text | text |
| voting\_record\_status | text |
| record\_id | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["official#95;sources"]
  n1["discover#95;documents"]
  n2["read#95;meetings"]
  n3["reconcile#95;coverage"]
  n4["meeting#95;actions"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
  n3 --> n4
```

- **official\_sources**: Choose official election\-board records for the selected Georgia counties; default to the ten largest by population\.
- **discover\_documents**: Read each county's complete official archive and follow its observed pagination; distinguish minutes, drafts, summaries, cancellations, and pending records\.
- **read\_meetings**: Read each official PDF or DOCX completely and extract actual motions and explicitly named votes, retaining collective tallies separately\.
- **reconcile\_coverage**: Keep all approved meeting motions and flag scheduled meetings whose minutes are not yet posted; reject duplicate action identities\.
- **meeting\_actions**: One row per recorded motion, plus an explicit status row for meetings with no motions or unposted minutes\.

## Version history

- 2026-10-18T17:04:55.230934Z: v1: Added Fulton County elections board meeting tracking for 2026 to date, with recorded motions, tallies, explicitly named votes, official evidence and pending\-minutes flags\.
- 2026-10-18T17:09:30.238620Z: v2: Corrected reading of complex PDF layouts so meeting motions can be collected without scrambling their source evidence\.
- 2026-10-18T17:14:15.103409Z: v3: Corrected recognition of explicitly recorded abstentions so valid named votes no longer stop collection\.
- 2026-10-18T17:54:13.606104Z: v4: Expands 2026 meeting records to Georgia’s ten largest counties, with approved minutes, drafts, summaries and missing\-minute status clearly distinguished\. Corrects the Fulton narrative agreement that was previously counted as a motion\.
- 2026-10-18T18:02:31.485010Z: v5: Read Gwinnett’s voting charts correctly, preserving every recorded decision and each member’s explicitly recorded vote\.
- 2026-10-18T18:10:38.290702Z: v6: Handle both Gwinnett voting\-chart layouts without duplicating group decisions, and include ballot decisions in meeting summaries\.
- 2026-10-18T18:18:04.447793Z: v7: Read merged voting\-chart cells correctly while avoiding duplicate rows for grouped ballot decisions\.
- 2026-10-18T18:20:28.736279Z: v8: Recognize explicitly recorded votes described as “voted in opposition\.”
- 2026-10-18T18:23:40.490376Z: v9: Preserve corroborated source\-date discrepancies and include the entire selected final day for Cobb meetings\.
- 2026-10-18T18:28:20.153353Z: v10: Recognize corroborating primary\-election wording in Cobb’s minutes while preserving source\-date discrepancy notes\.
- 2026-10-18T20:01:42.406796Z: v11: Process fewer meeting documents at once to reduce processing interruptions without reducing coverage\.
- 2026-10-18T20:08:31.905910Z: v12: Reads board\-identifying headers in Word minutes so valid DeKalb records are retained without weakening source checks\.
- 2026-10-18T20:12:24.776077Z: v13: Preserves brief official\-summary approvals as notes when no formal motion or member vote is recorded, while retaining explicit motions\.
- 2026-10-18T20:17:02.845796Z: v14: Corrects reading order for Chatham’s scanned minutes so sidebar labels no longer interrupt verified motion quotations\.
- 2026-10-18T20:28:56.289467Z: v15: Corrects scanned Chatham motions split by page footers or sidebar headings, while retaining exact\-source and named\-vote checks\.
- 2026-10-18T20:35:50.055440Z: v16: Reads scanned motions continuously across page breaks without treating generated page markers as source text\.
- 2026-10-18T20:47:58.313542Z: v17: Keeps Forsyth motions intact across scanned page breaks while preserving named votes and source checks\.
- 2026-10-18T20:54:14.623966Z: v18: Verifies Forsyth canvassing minutes that omit the county name using the official board name, office address and named officers\.
- 2026-10-18T21:05:00.914289Z: v19: Handles misread page numbers and reads longer scanned minutes in full, preserving motions and named votes across every page\.
- 2026-11-02T10:43:10.498889Z: v20: Scanned minutes now have a complete per\-page visual reading fallback when the usual document reader cannot connect\. Existing motion and vote checks remain in place\.
- 2026-11-02T10:50:36.879953Z: v21: Corrects reading of faint stamp bleed\-through on blank reverse pages so complete meeting records can finish updating\. Unreadable meeting information still stops the update\.

## Recorded repairs

- 2026-10-18T18:32:22.830483Z: temporary blocker
- 2026-11-01T21:25:26.780502Z: no change
- 2026-11-01T21:25:42.443702Z: repaired

[Get the full dataset for free](https://www.jsonify.com/datasets/georgia-county-election-board-meetings-and-votes-886d693cbdab?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
