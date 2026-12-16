# Indian Buybacks and Share\-Price Returns

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Indian buyback notices, approval evidence, closing\-price observations and price\-only returns\.

[Get the full dataset for free](https://www.jsonify.com/datasets/indian-buybacks-and-share-price-returns-b5cc3468e4a1?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 4
- Last published: 2026-12-14T08:24:37.330096Z

## The brief

> I need this data: Indian buyback notices, approval evidence, closing\-price observations and price\-only returns\.

Summary from the public dataset description.

## Indian buybacks and share\-price returns / buybacks

47 total rows · 10 sampled · Output revision 7
Published: 2026-12-14T08:24:37.330096Z · Producing pipeline version: 4

[CSV sample](outputs/9c4054b2382e/buybacks-fa1bd4b88902/sample.csv) · [JSON sample](outputs/9c4054b2382e/buybacks-fa1bd4b88902/sample.json) · [Schema](outputs/9c4054b2382e/buybacks-fa1bd4b88902/schema.json)

| company\_name | nse\_symbol | buyback\_price\_inr | buyback\_size\_inr\_cr | close\_pre\_intimation | close\_approval | close\_30d | close\_60d |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Responsive Industries Limited | RESPONIND | None | None | 169\.440002 | None | None | None |
| Sukhjit Starch &amp; Chemicals Limited | SUKHJITS | 250 | 45 | 138\.050003 | 178\.940002 | None | None |
| Medplus Health Services Limited | MEDPLUS | 750 | 130 | 598\.049988 | 604\.599976 | 603\.799988 | None |
| Welspun Living Limited | WELSPUNLIV | 175 | 252 | 133\.800003 | 141\.020004 | 138\.539993 | 164\.539993 |
| Garware Technical Fibres Limited | GARFIBRES | 680 | 110 | 634\.650024 | 641\.150024 | 665\.5 | 725\.299988 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| company\_name | text |
| nse\_symbol | text |
| buyback\_price\_inr | double precision |
| buyback\_size\_inr\_cr | double precision |
| close\_pre\_intimation | double precision |
| close\_approval | double precision |
| close\_30d | double precision |
| close\_60d | double precision |
| close\_90d | double precision |
| pct\_pre\_intimation\_to\_approval | double precision |
| pct\_approval\_to\_30d | double precision |
| pct\_approval\_to\_60d | double precision |
| pct\_approval\_to\_90d | double precision |
| intimation\_filing\_url | text |
| source\_filing\_url | text |
| price\_source\_url | text |
| intimation\_date | text |
| meeting\_date | text |
| approval\_date | text |
| price\_date\_pre\_intimation | text |
| price\_date\_approval | text |
| price\_date\_30d | text |
| price\_date\_60d | text |
| price\_date\_90d | text |
| method | text |
| status | text |
| notice\_description | text |
| approval\_evidence | text |
| price\_basis | text |
| price\_notes | text |
| isin | text |
| checked\_on | text |
| notice\_key | text |
| event\_id | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["discover"]
  n1["verify"]
  n2["events"]
  n3["prices"]
  n4["buybacks"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
  n3 --> n4
```

- **discover**: Find buyback board\-meeting notices filed since the selected start date, merging duplicate PDF and XBRL notices and retaining previously tracked events\.
- **verify**: Read the matching NSE board outcome and verify buyback terms, using BSE filing searches when the NSE document is unavailable\.
- **events**: Merge postponed or repeated notices that point to the same approved buyback, retaining the earliest filing date\.
- **prices**: Get NSE daily closes or Yahoo Finance NSE prices, select the required trading dates and calculate price\-only percentage returns\.
- **buybacks**: One row per buyback, with exchange filings, dated INR closing prices and price\-only percentage returns\.

## Version history

- 2026-11-15T10:27:01.048193Z: v1: Track Indian buyback notices, verify board approval terms and calculate dated stock\-price returns through 90 days\.
- 2026-11-15T10:36:46.060400Z: v2: Combine preliminary and final board decisions for the same buyback, preserving its earliest intimation date and recalculating returns\.
- 2026-11-16T08:07:07.250497Z: v3: Checks the company named in each filing before using buyback details\. Unrelated filings and older approvals no longer stop updates to current notices\.
- 2026-11-23T08:13:33.404528Z: v4: Recovers company identity from filing covers when older reports contain no matching buyback\. Retries a malformed reading once while retaining strict checks\.

## Recorded repairs

- 2026-11-16T08:02:48.376637Z: no change
- 2026-11-16T08:04:28.002785Z: no change
- 2026-11-16T08:07:18.723836Z: repaired
- 2026-11-16T08:12:27.643663Z: repaired
- 2026-11-23T08:05:01.521611Z: no change
- 2026-11-23T08:06:35.586502Z: no change
- 2026-11-23T08:17:01.156214Z: repaired
- 2026-11-23T08:24:54.627521Z: repaired

[Get the full dataset for free](https://www.jsonify.com/datasets/indian-buybacks-and-share-price-returns-b5cc3468e4a1?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
