# US Data Centers: Virginia, Texas, Arizona, Georgia and Ohio

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

US data center facility and campus listings from Datacenters\.com, with source\-linked locations and directory\-reported capacity and dates where available\.

[Get the full dataset for free](https://www.jsonify.com/datasets/us-data-centers-five-state-sample-dfb1295a7834?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 14
- Last published: 2026-12-14T08:39:43.108312Z

## The brief

> I need this data: US data center facility and campus listings from Datacenters\.com, with source\-linked locations and directory\-reported capacity and dates where available\.

Summary from the public dataset description.

## US Data Centers • Five\-State Sample / facilities

125 total rows · 50 sampled · Output revision 11
Published: 2026-12-14T08:39:43.108312Z · Producing pipeline version: 14

[CSV sample](outputs/128b421e373a/facilities-3c5ca5554a2f/sample.csv) · [JSON sample](outputs/128b421e373a/facilities-3c5ca5554a2f/sample.json) · [Schema](outputs/128b421e373a/facilities-3c5ca5554a2f/schema.json)

| facility\_name | city | directory\_power\_capacity\_mw | operator | power\_capacity\_mw | state | street\_address | source\_url |
| --- | --- | --- | --- | --- | --- | --- | --- |
| West US 3\-Arizona | El Mirage | None | Microsoft Azure | None | Arizona | 12901 West Olive Avenue, El Mirage, AZ 85335, USA | [https://www\.datacenters\.com/microsoft\-azure\-west\-us\-3\-arizona](<https://www.datacenters.com/microsoft-azure-west-us-3-arizona>) |
| 45259 Sterling | Sterling | None | Amazon AWS | None | Virginia | 45259 West Severn Way, Sterling, VA, USA | [https://www\.datacenters\.com/amazon\-aws\-45259\-sterling](<https://www.datacenters.com/amazon-aws-45259-sterling>) |
| Columbus 1 Data Center | Columbus | None | Cogent Communications | None | Ohio | 240 N 5th St, Columbus, OH, USA | [https://www\.datacenters\.com/cogent\-communications\-columbus\-1](<https://www.datacenters.com/cogent-communications-columbus-1>) |
| CIN5 Cincinnati North Cincinnati Data Center | Lebanon | 14 | CyrusOne | 14 | Ohio | 401 Kingsview Drive, Lebanon, OH, USA | [https://www\.datacenters\.com/cyrusone\-cin5\-cincinnati\-north\-cincinnati](<https://www.datacenters.com/cyrusone-cin5-cincinnati-north-cincinnati>) |
| DataBank ATL1 Data Center | Atlanta | 5\.4 | DataBank | 5\.4 | Georgia | 760 W Peachtree St NW, Atlanta, GA, USA | [https://www\.datacenters\.com/databank\-databank\-atl1](<https://www.datacenters.com/databank-databank-atl1>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| facility\_name | text |
| city | text |
| directory\_power\_capacity\_mw | double precision |
| operator | text |
| power\_capacity\_mw | double precision |
| state | text |
| street\_address | text |
| source\_url | text |
| status | text |
| opened\_or\_announced\_year | integer |
| year\_type | text |
| power\_evidence | text |
| status\_evidence | text |
| year\_evidence | text |
| checked\_at | text |
| capacity\_scope | text |
| year\_match\_evidence | text |
| year\_research\_note | text |
| year\_source\_url | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["selected#95;facilities"]
  n1["dated#95;facilities"]
  n2["states"]
  n3["discover"]
  n4["details"]
  n5["validate"]
  n6["capacity#95;review"]
  n7["year#95;sources"]
  n8["dated#95;panel"]
  n9["date#95;identity#95;audit"]
  n10["explicit#95;capacity#95;audit"]
  n11["opening#95;event#95;audit"]
  n12["evidence#95;checks"]
  n13["facilities"]
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n6 --> n7
  n7 --> n8
  n8 --> n9
  n9 --> n10
  n10 --> n11
  n11 --> n12
  n12 --> n13
  n0 --> n2
  n1 --> n2
  n0 --> n5
  n1 --> n8
```

- **selected\_facilities**: Optional previously validated facility snapshot for evidence updates; unbound runs rediscover the normal five\-state sample\.
- **dated\_facilities**: Optional saved facility snapshot for revalidating date identity without repeating discovery or research\.
- **states**: Choose the five requested states for a balanced public facility sample\.
- **discover**: Read the first directory page in each state and discover distinct street\-addressed business locations for a balanced sample\.
- **details**: Read each facility page for its actual city, stated total MW capacity and explicitly described lifecycle dates and status\.
- **validate**: Check unique source pages and distinct addresses, all five states and the exact requested balanced sample before replacing the saved snapshot\.
- **capacity\_review**: Recheck source capacity scope and contradictions, preserve the stated directory figure, and reject construction\-only opening years\.
- **year\_sources**: Find and verify explicit opening or announcement years on confidently matched public second\-source facility or press pages\.
- **dated\_panel**: Reuse a saved complete panel when only date identity needs rechecking\.
- **date\_identity\_audit**: Require exact address or operator\-specific facility identity before retaining a secondary\-source year\.
- **explicit\_capacity\_audit**: Withhold canonical capacity when the facility description explicitly contradicts its directory total power\.
- **opening\_event\_audit**: Distinguish a dated actual\-opening announcement from the initial announcement of a future project\.
- **evidence\_checks**: Check year/source consistency and retain the full requested five\-state panel for an ordinary refresh\.
- **facilities**: Source\-backed five\-state public data center facility sample, with secondary\-source year evidence and capacity scope notes\.

## Version history

- 2026-11-17T14:38:21.648369Z: v1: Create a balanced public five\-state facility sample with source\-backed capacity and lifecycle fields, ready for weekly refreshes\.
- 2026-11-17T15:23:45.246026Z: v2: Add cited second\-source opening and announcement years and capacity scope notes\. Remove construction\-only opening dates and flag conflicting or implausible power figures\.
- 2026-11-17T15:32:16.785620Z: v3: Fixed capacity comparisons that stopped the update when evidence came from separate passages\. Source statements remain quoted exactly\.
- 2026-11-17T15:55:46.801897Z: v4: Exclude public\-tour and groundbreaking\-only dates from opening or original announcement years\.
- 2026-11-17T15:58:53.460799Z: v5: Preserved date provenance when refreshing saved facilities and excluded publication timestamps from opening\-year evidence\.
- 2026-11-17T16:01:57.374443Z: v6: Made capacity checks require complete scope and conflict evidence before accepting a result\.
- 2026-11-17T16:20:11.364028Z: v7: Corrected cross\-operator facility\-name matches and added a final physical\-identity check for every secondary\-source year\.
- 2026-11-17T16:26:59.811585Z: v8: Withhold usable capacity when explicit facility total\-power statements contradict the directory figure, retaining both figures in the scope note\.
- 2026-11-17T16:33:05.729173Z: v9: Recognize another explicit facility\-total wording so CIN3 capacity is withheld on its 1 versus 1\.7 MW source conflict\.
- 2026-11-23T08:44:47.863925Z: v10: The weekly refresh now retries unreadable answers during opening and announcement date research\. It still requires the same source evidence before saving a date\.
- 2026-11-23T09:13:56.678174Z: v11: Corrected opening\-event classification and added a check for directory capacity exceeding an explicitly stated facility maximum\. Conflicting capacity stays blank while the original directory figure is preserved\.
- 2026-12-07T08:16:22.735642Z: v12: The capacity check can now continue when the extraction includes an extra empty note\.
- 2026-12-08T08:17:23.555526Z: v13: Ignore extra blank capacity fields\.
- 2026-12-14T08:31:29.189847Z: v14: Ignore extra blank fields during opening\-year checks so they no longer stop the weekly update\.

## Recorded repairs

- 2026-11-23T08:01:27.179153Z: no change
- 2026-11-23T08:02:05.238126Z: repaired
- 2026-11-23T08:42:38.959539Z: no change
- 2026-11-23T08:51:08.286865Z: repaired
- 2026-11-23T08:51:16.805339Z: repaired
- 2026-11-23T09:05:32.833537Z: repaired
- 2026-11-23T09:08:04.243607Z: no change
- 2026-11-23T09:20:34.486955Z: repaired
- 2026-11-23T09:21:26.334018Z: repaired
- 2026-12-07T08:13:11.586502Z: no change
- 2026-12-07T08:13:37.251397Z: repaired
- 2026-12-07T08:14:15.037796Z: no change
- 2026-12-07T08:16:29.690961Z: repaired
- 2026-12-07T08:18:12.680713Z: no change
- 2026-12-07T08:20:08.693949Z: repair failed
- 2026-12-08T08:14:38.972962Z: no change
- 2026-12-08T08:17:32.710814Z: repaired
- 2026-12-08T08:44:27.651222Z: repaired
- 2026-12-14T08:27:51.792760Z: no change
- 2026-12-14T08:31:39.722284Z: repaired
- 2026-12-14T08:40:50.746085Z: repaired

[Get the full dataset for free](https://www.jsonify.com/datasets/us-data-centers-five-state-sample-dfb1295a7834?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
