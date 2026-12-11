# GPU cloud pricing data: H100, H200, B200 and A100 hourly rental prices

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

A dataset of published GPU rental prices, including GPU model, purchase terms, price details, provider and source information, and observation dates\. Export to CSV or Google Sheets\.

[Get the full dataset for free](https://www.jsonify.com/datasets/gpu-hourly-rental-prices-312a156bf80f?action=get) — CSV or JSON · Email required

- Refresh: daily
- Active pipeline version: 10
- Last published: 2026-12-06T06:01:56.344900Z

## The brief

> I need this data: A dataset of published GPU rental prices, including GPU model, purchase terms, price details, provider and source information, and observation dates\. Export to CSV or Google Sheets\.

Summary from the public dataset description.

## GPU hourly rental prices / rentals

10,654 total rows · 50 sampled · Output revision 47
Published: 2026-12-06T06:01:56.344900Z · Producing pipeline version: 10

[CSV sample](outputs/48259f4a4570/rentals-14788a425070/sample.csv) · [JSON sample](outputs/48259f4a4570/rentals-14788a425070/sample.json) · [Schema](outputs/48259f4a4570/rentals-14788a425070/schema.json)

| observation\_id | gpu\_model | variant | instance | region | country | purchase\_model | commitment |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2e660bd7564d5b7b1193e8cb344c14cc716505230cb7bef0b794a85d2fc8619e | L40S | NVIDIA L40S with AMD CPU | NVIDIA L40S with AMD CPU | Global list \(region unspecified\) | Global | on\_demand | No fixed term |
| 74274107926ac7fd4aff3d76b7eb162fffd6647622f7c2d1395935f07229fda1 | L40S | NVIDIA L40S with AMD CPU | NVIDIA L40S with AMD CPU | Global list \(region unspecified\) | Global | spot | Interruptible, no fixed term |
| b93c1b67381f654b8e5172906868f753797d3affe1890c6ae74ba16612007c1d | L40S | NVIDIA L40S with Intel CPU | NVIDIA L40S with Intel CPU | Global list \(region unspecified\) | Global | on\_demand | No fixed term |
| 67c98c692febb3f2ff2231a71a0caa1d5dddd342b8bf423484081f642060f11e | L40S | NVIDIA L40S with Intel CPU | NVIDIA L40S with Intel CPU | Global list \(region unspecified\) | Global | spot | Interruptible, no fixed term |
| 61b78074f0364f85121b7ea25b4a5ffbe48f0d676f161088695d0f5e2d21b086 | H100 | NVIDIA HGX H100 | NVIDIA HGX H100 | Global list \(region unspecified\) | Global | on\_demand | No fixed term |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| observation\_id | text |
| gpu\_model | text |
| variant | text |
| instance | text |
| region | text |
| country | text |
| purchase\_model | text |
| commitment | text |
| currency | text |
| price\_basis | text |
| tax\_note | text |
| offer\_note | text |
| evidence\_quote | text |
| provider | text |
| source\_url | text |
| observed\_at | text |
| observed\_date | text |
| price\_status | text |
| price | double precision |
| per\_gpu\_hour | double precision |
| instance\_hour | double precision |
| gpu\_count | integer |

## How the pipeline works

```mermaid
flowchart LR
  n0["history"]
  n1["providers"]
  n2["collect"]
  n3["validate"]
  n4["rentals"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n0 --> n1
  n0 --> n3
```

- **history**: Saved dated GPU observations, reconciled with fresh offers without duplicate daily prices\.
- **providers**: Select the six requested GPU providers and exact H100/B200 model scope\.
- **collect**: Collect official GPU list rates, preserving machine totals, per\-GPU units, regions and purchase commitments\.
- **validate**: Check provider coverage and retain one dated observation per exact GPU offer\.
- **rentals**: Daily official GPU rental prices and scoped non\-listings\.

## Version history

- 2026-10-30T12:34:27.746768Z: v1: Added daily H100/B200 rental data across six providers, including explicit US and UK cloud prices\.
- 2026-10-30T17:10:46.129543Z: v2: Adds six GPU providers and A100, H200, L40S and MI300X coverage\. Completes Azure per\-GPU calculations and standardizes rental commitments while preserving daily price history\.
- 2026-10-30T17:25:49.479475Z: v3: Corrected Google Cloud billing\-column interpretation so unavailable on\-demand prices cannot inherit a Flex\-start rate\.
- 2026-10-30T18:26:24.970423Z: v4: Moved daily duplicate cleanup into every refresh, preserving saved history and normalizing equivalent numbers and commitment labels\.
- 2026-10-30T18:35:38.991961Z: v5: Corrected marketplace country labels and removed unsupported Google Cloud regional assignments in recurring collection and saved\-history reconciliation\.
- 2026-11-05T06:04:59.062177Z: v6: DigitalOcean prices now match exact GPU names directly from each price card, preventing confusion with other accelerator models\.
- 2026-11-07T06:44:44.602092Z: v7: Oracle GPU prices now come directly from its official price catalog matched to its hardware table, avoiding blank page prices and including all seven relevant offers\.
- 2026-11-13T07:05:30.331104Z: v8: Standardized equivalent no\-commitment labels in new and historical GPU observations, retaining source billing wording\.
- 2026-11-14T06:02:57.783359Z: v9: Fixed Google Cloud GPU count reading when pricing tables contain line breaks\. Price coverage and saved history are preserved\.
- 2026-12-03T07:51:45.618273Z: v10: Protect historical dates by merging new observations by ID and rejecting capped runs or loss of earlier observations\.

## Recorded repairs

- 2026-11-05T06:02:34.072908Z: no change
- 2026-11-05T06:04:19.636622Z: no change
- 2026-11-05T06:05:08.340297Z: repaired
- 2026-11-07T06:02:24.283856Z: no change
- 2026-11-07T06:03:10.030480Z: no change
- 2026-11-07T06:03:14.585458Z: repaired
- 2026-11-14T06:01:09.077205Z: no change
- 2026-11-14T06:01:50.319301Z: no change
- 2026-11-14T06:03:13.397269Z: repaired
- 2026-11-14T06:04:33.312784Z: repaired
- 2026-12-07T06:11:37.428153Z: no change
- 2026-12-07T06:11:51.661016Z: repaired
- 2026-12-07T06:12:41.562571Z: repaired
- 2026-12-07T06:15:39.808451Z: repair failed

[Get the full dataset for free](https://www.jsonify.com/datasets/gpu-hourly-rental-prices-312a156bf80f?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
