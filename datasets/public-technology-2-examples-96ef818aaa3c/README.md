# Public Technology Examples

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Public technology examples from requested sources, with each example's title, type, source, and associated facts\.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-technology-2-examples-96ef818aaa3c?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 2
- Last published: 2026-12-15T13:44:31.148987Z

## The brief

> I need this data: Public technology examples from requested sources, with each example's title, type, source, and associated facts\.

Summary from the public dataset description.

## Public technology 2 examples / examples

27 total rows · 10 sampled · Output revision 1
Published: 2026-12-15T13:44:31.148987Z · Producing pipeline version: 1

[CSV sample](outputs/551be097751a/examples-c590b3c924c3/sample.csv) · [JSON sample](outputs/551be097751a/examples-c590b3c924c3/sample.json) · [Schema](outputs/551be097751a/examples-c590b3c924c3/schema.json)

| title | source\_url | example\_type | facts | source\_slug |
| --- | --- | --- | --- | --- |
| Paid AI plan 2 | [https://qsse\.ir/pages/price\.php](<https://qsse.ir/pages/price.php>) | Subscription plan | \{"price\_unit": "میلیون تومان", "pricing\_note": "Source amount only; no unit conversion", "feature\_count": 4, "price\_as\_displayed": "۱۰\.۰۰۰", "billing\_period\_months": 12} | qsse |
| Google Books Ngrams 2020 | [https://console\.cloud\.google\.com/marketplace/product/bigquery\-public\-data/google\-books\-ngrams\-2020](<https://console.cloud.google.com/marketplace/product/bigquery-public-data/google-books-ngrams-2020>) | Marketplace dataset | \{"public\_plan\_count": 0, "metadata\_entry\_count": 6} | google\_cloud\_marketplace |
| Vercel Board announcement | [https://vercel\.com/blog/introducing\-vercel\-board](<https://vercel.com/blog/introducing-vercel-board>) | Product article | \{"section": "Blog", "publication\_date": "2026\-11\-18"} | vercel\_blog |
| Chat input | [https://21st\.dev/](<https://21st.dev/>) | Community component | \{"tag\_count": 5, "link\_scope": "Catalog \(individual links contain handles\)", "demo\_number": 9171, "catalogue\_tag": "chat\-input"} | twentyfirst |
| Fluid compute announcement | [https://vercel\.com/blog/introducing\-fluid\-compute](<https://vercel.com/blog/introducing-fluid-compute>) | Product article | \{"section": "Blog", "publication\_date": "2025\-02\-04"} | vercel\_blog |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| source\_url | text |
| example\_type | text |
| facts | jsonb |
| source\_slug | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["select#95;sources"]
  n1["collect#95;examples"]
  n2["prepare#95;examples"]
  n3["examples"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

- **select\_sources**: Select the fifteen requested public technology catalogues\.
- **collect\_examples**: Read the selected public catalogue and keep at most two non\-personal examples\.
- **prepare\_examples**: Exclude coverage notes and sort the verified examples for one saved table\.
- **examples**: Verified public technology examples and selected facts\.

## Version history

- 2026-12-15T13:37:17.540861Z: v1: Collect two verified, non\-personal public technology examples per available source into one table\.
- 2026-12-15T14:05:36.526435Z: v2: Check Google Meet and Microsoft Teams directly instead of requesting unrelated Pipedrive profiles\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-technology-2-examples-96ef818aaa3c?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
