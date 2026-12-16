# Public Instagram Posts from paul\_hunkin

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

A published dataset of 12 public Instagram grid posts from an editable list of profiles, with captions, post links, dates, engagement counts, and preview images\.

[Get the full dataset for free](https://www.jsonify.com/datasets/instagram-posts-be49f86d2a46?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 2
- Last published: 2026-10-17T18:08:01.916600Z

## The brief

> I need this data: A published dataset of 12 public Instagram grid posts from an editable list of profiles, with captions, post links, dates, engagement counts, and preview images\.

Summary from the public dataset description.

## paul\_hunkin Instagram posts / posts

12 total rows · 10 sampled · Output revision 1
Published: 2026-10-17T18:08:01.916600Z · Producing pipeline version: 1

[CSV sample](outputs/72cbd8df7a4e/posts-a44f1b975171/sample.csv) · [JSON sample](outputs/72cbd8df7a4e/posts-a44f1b975171/sample.json) · [Schema](outputs/72cbd8df7a4e/posts-a44f1b975171/schema.json)

| username | caption | likes | comments | post\_url | collected\_at | image\_description | image\_scope |
| --- | --- | --- | --- | --- | --- | --- | --- |
| paul\_hunkin | Most of my week in SF was meetings, but I found a bit of time for some touristing 🌉🦭🛥️🦀 | 17 | 1 | [https://www\.instagram\.com/paul\_hunkin/p/DeDJC8Pjqvk/?hl=en](<https://www.instagram.com/paul_hunkin/p/DeDJC8Pjqvk/?hl=en>) | 2026\-10\-17T18:06:36\.187430\+00:00 | Photo by paulh on October 03, 2026\. | Profile preview only; carousel slides and video files are not included |
| paul\_hunkin | For me, today marks ten years of remote work around the world\! I was doing it \*before\* it was cool and/or required by lockdowns\.   It's been an eventful decade, where I stared at a laptop and ignored my surroundings in a lot of interesting places\. I decided ten years was a big enough milestone to make a bit of a "my office" photo montage\.   Here's to the next ten years\! 🍻 | 33 | 7 | [https://www\.instagram\.com/paul\_hunkin/p/CZFTShyrM8E/?hl=en](<https://www.instagram.com/paul_hunkin/p/CZFTShyrM8E/?hl=en>) | 2026\-10\-17T18:06:36\.187430\+00:00 | My office\! | Profile preview only; carousel slides and video files are not included |
| paul\_hunkin | I was told by several people at the conference yesterday that as an AI builder, I really should try out the @waymo driverless AI taxis here\. They’re hailed from an app like Uber, one picked me up off the street and dropped at the hotel\.   Worked great, way less chaotic than many Uber rides I’ve taken with humans \(or if I drove myself…\)\. A\+\+ would robot again, let’s get these in Lisbon too\! 🤖🚕 | 15 | 1 | [https://www\.instagram\.com/paul\_hunkin/p/Dd7xVZhmxfp/?hl=en](<https://www.instagram.com/paul_hunkin/p/Dd7xVZhmxfp/?hl=en>) | 2026\-10\-17T18:06:36\.187430\+00:00 | Photo by paulh on September 30, 2026\. | Profile preview only; carousel slides and video files are not included |
| paul\_hunkin | Chappie, 26/07/2015 \- 14/08/2024 🐱  We adopted Chappie after Tanchira found her on the street in Bangkok, and she was a constant companion throughout the last extremely tumultuous decade of our lives, happily living in a half\-dozen apartments across three countries 🇹🇭🇬🇧🇵🇹  She was by our side through multiple international moves, the pandemic, lockdowns, immigration drama, snowstorms, floods, droughts, political strife, illnesses, failed businesses and successful ones — one of the very few constants I could rely on in a world of change\.  She was \(mostly\) a very good girl, and always the best of friends\.   The house is so empty without her\.  RIP 😿 | 49 | 23 | [https://www\.instagram\.com/paul\_hunkin/p/C\-s9\-mdsXTg/?hl=en](<https://www.instagram.com/paul_hunkin/p/C-s9-mdsXTg/?hl=en>) | 2026\-10\-17T18:06:36\.187430\+00:00 | Photo by paulh on August 15, 2024\. | Profile preview only; carousel slides and video files are not included |
| paul\_hunkin | Hanging out at @openai Dev Day, the annual developer conference 🤓 | 16 | 2 | [https://www\.instagram\.com/paul\_hunkin/p/Dd5Qc0Ojvj3/?hl=en](<https://www.instagram.com/paul_hunkin/p/Dd5Qc0Ojvj3/?hl=en>) | 2026\-10\-17T18:06:36\.187430\+00:00 | Photo by paulh on September 29, 2026\. | Profile preview only; carousel slides and video files are not included |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| username | text |
| caption | text |
| likes | integer |
| comments | integer |
| post\_url | text |
| collected\_at | text |
| image\_description | text |
| image\_scope | text |
| image\_url | text |
| media\_type | text |
| posted\_at | text |
| posted\_date | text |
| profile\_position | integer |
| post\_id | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["profiles"]
  n1["profile#95;posts"]
  n2["post#95;details"]
  n3["posts"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

- **profiles**: Validate and deduplicate the supplied Instagram profile URLs, then normalize them to English pages\.
- **profile\_posts**: Read each English Instagram profile grid and pair its posts with their own preview images\.
- **post\_details**: Read each English post page for its caption, timestamp, counts and main image\.
- **posts**: Public Instagram posts with captions, preview images and English source links\.

## Version history

- 2026-10-17T18:05:47.925469Z: v1: Added English Instagram post collection with captions, preview images, dates, engagement counts and source links\.
- 2026-10-17T18:15:44.261170Z: v2: Accepts a list of Instagram profile URLs and collects posts from each, with the post limit applied per profile\. Keeps English pages and the existing post fields\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/instagram-posts-be49f86d2a46?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
