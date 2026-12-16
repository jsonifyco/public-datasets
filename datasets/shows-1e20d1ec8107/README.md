# Short\-Drama Shows Dataset

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

A published dataset of 25,079 short\-drama show records, with episode, genre, view, availability, chart, and in\-app cost fields\.

[Get the full dataset for free](https://www.jsonify.com/datasets/shows-1e20d1ec8107?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-11-02T11:11:52.020991Z

## The brief

> I need this data: A published dataset of 25,079 short\-drama show records, with episode, genre, view, availability, chart, and in\-app cost fields\.

Summary from the public dataset description.

## Shows / Shows

25,079 total rows · 50 sampled · Output revision 4
Published: 2026-11-02T11:11:52.020991Z · Producing pipeline version: 1

[CSV sample](outputs/803ba2d00b25/shows-e714ae21d3b4/sample.csv) · [JSON sample](outputs/803ba2d00b25/shows-e714ae21d3b4/sample.json) · [Schema](outputs/803ba2d00b25/shows-e714ae21d3b4/schema.json)

| show\_name | app | original\_title | name\_locale | cover\_url | genres | total\_episodes | free\_episodes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Meant for Your Love | DramaBox | None | US | [https://hwztchapter\.dramaboxdb\.com/data/cppartner/4x2/42x0/420x0/42000022263/42000022263\.jpg?t=1784888527857](<https://hwztchapter.dramaboxdb.com/data/cppartner/4x2/42x0/420x0/42000022263/42000022263.jpg?t=1784888527857>) | \["Secret Crush", "Love After Breakup", "Redemption", "Modern", "Romance", "BG"\] | 60 | 9 |
| The World's Deadliest Body Guard | ReelShort | None | US | [https://v\-img\.crazymaplestudios\.com/v\-images/book\_cover\_batch/204200150000007566/5d310bcc\-aa2c\-4021\-8a27\-597b33291116\.jpg](<https://v-img.crazymaplestudios.com/v-images/book_cover_batch/204200150000007566/5d310bcc-aa2c-4021-8a27-597b33291116.jpg>) | \["Action"\] | 60 | 7 |
| Gila, Hebat Banget si Putri | DramaBox | None | ID | [https://hwztchapter\.dramaboxdb\.com/data/cppartner/4x2/42x0/420x0/42000001968/42000001968\.jpg?t=1766370524561](<https://hwztchapter.dramaboxdb.com/data/cppartner/4x2/42x0/420x0/42000001968/42000001968.jpg?t=1766370524561>) | \["Pembalikan Identitas", "Serangan Balik", "Balas Dendam", "Keluarga", "Keadilan", "Favorit Grup"\] | 64 | 9 |
| Virei a Rainha do Submundo | FreeReels | None | BR | [https://static\-v1\.mydramawave\.com/vt/prod/cover/7994496e\-8c40\-43c7\-ba4f\-92601d772e6b\.jpg?image\_process=quality,85/resize,w\_600/format,webp](<https://static-v1.mydramawave.com/vt/prod/cover/7994496e-8c40-43c7-ba4f-92601d772e6b.jpg?image_process=quality,85/resize,w_600/format,webp>) | \["Vingança", "Destino"\] | 39 | 7 |
| Perpisahan di Atas Awan | ReelShort | None | ID | [https://v\-img\.crazymaplestudios\.com/v\-images/book\_cover\_batch/504000150000006703/41abc431\-819d\-4af2\-9c83\-1850f496c1b5\.jpg](<https://v-img.crazymaplestudios.com/v-images/book_cover_batch/504000150000006703/41abc431-819d-4af2-9c83-1850f496c1b5.jpg>) | \["Perceraian"\] | 56 | 8 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| show\_name | text |
| app | text |
| original\_title | text |
| name\_locale | text |
| cover\_url | text |
| genres | jsonb |
| total\_episodes | integer |
| free\_episodes | integer |
| release\_date | text |
| displayed\_views | text |
| approximate\_views | integer |
| views\_locale | text |
| views\_observed\_on | text |
| views\_note | text |
| unlock\_model | text |
| coins\_per\_episode | integer |
| coins\_to\_finish | integer |
| cost\_note | text |
| conflicting\_cost\_observations | boolean |
| cost\_locales | text |
| cost\_observed\_on | text |
| cost\_observations | jsonb |
| available\_locales | jsonb |
| localised\_details | jsonb |
| chart\_list\_appearances | integer |
| chart\_appearances | jsonb |
| first\_seen | text |
| last\_seen | text |
| observed\_on | text |
| name\_observed\_on | text |
| data\_note | text |
| source\_title\_id | text |
| show\_key | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["charts"]
  n1["economics"]
  n2["localisations"]
  n3["catalogue"]
  n4["assemble"]
  n5["Shows"]
  n4 --> n5
  n0 --> n4
  n1 --> n4
  n2 --> n4
  n3 --> n4
  n3 --> n4
  n0 --> n4
  n1 --> n4
  n2 --> n4
```

- **charts**: Saved discovery lists and positions\.
- **economics**: Saved coin requirements and their caveats\.
- **localisations**: Saved locale\-specific titles, genres and views\.
- **catalogue**: Saved show metadata\.
- **assemble**: Combine the latest saved title details into one readable row per app and source show, preserving locale\-specific views and cost caveats\.
- **Shows**: One viewer\-friendly row per app and source show, from the latest saved observations\.

## Version history

- 2026-11-02T11:10:15.340887Z: v1: Create Shows, a viewer\-friendly overview of every saved short drama with names, views, episode details, localisations, list appearances and coin requirements\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/shows-1e20d1ec8107?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
