# Candy Crush Ads Across Meta, TikTok and Google

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

367 individually checked Candy Crush ads from public Meta, TikTok and Google libraries, with creative details, dates and published reach where available\.

[Get the full dataset for free](https://www.jsonify.com/datasets/candy-crush-ads-across-meta-tiktok-and-google-9486d45e1a1d?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-11-17T12:40:57.744992Z

## The brief

> I need this data: 367 individually checked Candy Crush ads from public Meta, TikTok and Google libraries, with creative details, dates and published reach where available\.

Summary from the public dataset description.

## Candy Crush Ads Across Meta, TikTok and Google / ads

367 total rows · 50 sampled · Output revision 1
Published: 2026-11-17T12:40:57.744992Z · Producing pipeline version: 1

[CSV sample](outputs/9f561d605039/ads-788eb2efc526/sample.csv) · [JSON sample](outputs/9f561d605039/ads-788eb2efc526/sample.json) · [Schema](outputs/9f561d605039/ads-788eb2efc526/schema.json)

| advertiser | app | active\_status | thumbnail\_url | headline | primary\_text | ad\_library\_url | landing\_url |
| --- | --- | --- | --- | --- | --- | --- | --- |
| King\.com Limited | Candy Crush Saga | None | None | None | Candy Crush Saga Candy Crush Saga GET GET Candy Crush Saga GET | [https://adstransparency\.google\.com/advertiser/AR08495583300197285889/creative/CR11199807452650405889?region=US](<https://adstransparency.google.com/advertiser/AR08495583300197285889/creative/CR11199807452650405889?region=US>) | None |
| King\.com Limited | Candy Crush Saga | None | None | None | Candy Crush Saga Candy Crush Saga Install Install Candy Crush Saga Install | [https://adstransparency\.google\.com/advertiser/AR08495583300197285889/creative/CR16963199989566144513?region=US](<https://adstransparency.google.com/advertiser/AR08495583300197285889/creative/CR16963199989566144513?region=US>) | None |
| King\.com Limited | Candy Crush Saga | None | [https://tpc\.googlesyndication\.com/archive/simgad/5249129358305676608](<https://tpc.googlesyndication.com/archive/simgad/5249129358305676608>) | Discover New Candy Levels | Candy Crush Saga play\.google\.com Discover New Candy Levels Can you complete all the levels? Download | [https://adstransparency\.google\.com/advertiser/AR08495583300197285889/creative/CR16490967957413822465?region=US](<https://adstransparency.google.com/advertiser/AR08495583300197285889/creative/CR16490967957413822465?region=US>) | None |
| King\.com Limited | Candy Crush Saga | None | None | None | Candy Crush Saga Candy Crush Saga Install Install Candy Crush Saga Install | [https://adstransparency\.google\.com/advertiser/AR08495583300197285889/creative/CR06370892296312848385?region=US](<https://adstransparency.google.com/advertiser/AR08495583300197285889/creative/CR06370892296312848385?region=US>) | None |
| Candy Crush Saga | Candy Crush Saga | Active | [https://scontent\-ams4\-1\.xx\.fbcdn\.net/v/t39\.35426\-6/861236253\_28898051586504376\_402145751033820861\_n\.jpg?\_nc\_cat=110&amp;\_nc\_map=urlgen\_bucketless&amp;ccb=1\-7&amp;\_nc\_sid=c53f8f&amp;\_nc\_ohc=W\-x3VdH92ZMQ7kNvwFuNcQS&amp;\_nc\_oc=AdpcZ6OdOvM\_\_xzAE7f9eWtp48DVU9ilFv5yl9B3z1kKtSy080HoVBM8zduQMBgyav0&amp;\_nc\_zt=14&amp;\_nc\_ht=scontent\-ams4\-1\.xx&amp;\_nc\_gid=XYo4uGMljUejZ9anedQXtQ&amp;\_nc\_ss=7b289&amp;oh=00\_AQSRehyN9qbHncwsxDv95ttTbP1\-\_iSFBYrmIlQvehzlJQ&amp;oe=6B020038](<https://scontent-ams4-1.xx.fbcdn.net/v/t39.35426-6/861236253_28898051586504376_402145751033820861_n.jpg?_nc_cat=110&amp;_nc_map=urlgen_bucketless&amp;ccb=1-7&amp;_nc_sid=c53f8f&amp;_nc_ohc=W-x3VdH92ZMQ7kNvwFuNcQS&amp;_nc_oc=AdpcZ6OdOvM__xzAE7f9eWtp48DVU9ilFv5yl9B3z1kKtSy080HoVBM8zduQMBgyav0&amp;_nc_zt=14&amp;_nc_ht=scontent-ams4-1.xx&amp;_nc_gid=XYo4uGMljUejZ9anedQXtQ&amp;_nc_ss=7b289&amp;oh=00_AQSRehyN9qbHncwsxDv95ttTbP1-_iSFBYrmIlQvehzlJQ&amp;oe=6B020038>) | Play now | Candy Crush Saga | [https://www\.facebook\.com/ads/library/?id=2076884896307936](<https://www.facebook.com/ads/library/?id=2076884896307936>) | [https://apps\.apple\.com/app/id553834731](<https://apps.apple.com/app/id553834731>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| advertiser | text |
| app | text |
| active\_status | text |
| thumbnail\_url | text |
| headline | text |
| primary\_text | text |
| ad\_library\_url | text |
| landing\_url | text |
| creative\_url | text |
| platform | text |
| format | text |
| cta | text |
| reach\_range | text |
| impression\_range | text |
| regional\_reach | jsonb |
| countries\_regions | jsonb |
| source\_countries\_regions | jsonb |
| first\_seen | text |
| last\_seen | text |
| qa\_status | text |
| qa\_notes | text |
| verified\_at | text |
| collected\_at | text |
| ad\_id | text |
| advertiser\_id | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["sources"]
  n1["source#95;plan"]
  n2["discover"]
  n3["sample"]
  n4["verify#95;other"]
  n5["verify#95;tiktok"]
  n6["publish#95;verified"]
  n7["ads"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n6 --> n7
  n0 --> n1
  n0 --> n1
```

- **sources**: Public King advertiser pages and source\-confirmed identities\.
- **source\_plan**: Use the public Candy Crush advertiser identities and the agreed sample limits\.
- **discover**: Discover public ad links across Meta regional advertiser pages, paced TikTok results, and the King Google advertiser profile\.
- **sample**: Deduplicate by platform and ad identity and balance the three platform quotas before checking each ad\.
- **verify\_other**: Check individual Meta and Google public ad details with bounded independent requests\.
- **verify\_tiktok**: Check TikTok ad details one at a time with eight\-second pacing, preserving completed checks\.
- **publish\_verified**: Publish only source\-confirmed accessible ads, keeping missing fields empty and reporting failures instead of turning them into ads\.
- **ads**: Individually verified public Candy Crush ad records\.

## Version history

- 2026-11-17T11:41:19.641991Z: v1: Added a one\-off public Candy Crush ad sample with individual ad checks, consistent country identifiers and published EU reach where available\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/candy-crush-ads-across-meta-tiktok-and-google-9486d45e1a1d?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
