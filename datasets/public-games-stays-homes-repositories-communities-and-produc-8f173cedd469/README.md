# Public Examples of Games, Stays, Homes and More

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Curated public examples of games, stays, homes, repositories, communities and products, including public Reddit post metrics\.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-games-stays-homes-repositories-communities-and-produc-8f173cedd469?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 1
- Last published: 2026-12-15T13:25:51.543468Z

## The brief

> I need this data: Curated public examples of games, stays, homes, repositories, communities and products, including public Reddit post metrics\.

Summary from the public dataset description.

## Curated public source examples / Examples

6 total rows · 6 sampled · Output revision 1
Published: 2026-12-15T13:25:51.543468Z · Producing pipeline version: 1

[CSV sample](outputs/bce8d65869b4/examples-e68ee04dff59/sample.csv) · [JSON sample](outputs/bce8d65869b4/examples-e68ee04dff59/sample.json) · [Schema](outputs/bce8d65869b4/examples-e68ee04dff59/schema.json)

| title | offer\_price | offer\_currency | source\_url | provenance\_url | source\_slug | steam\_featured\_section | steam\_platforms |
| --- | --- | --- | --- | --- | --- | --- | --- |
| r/blender post metrics | None | None | [https://www\.reddit\.com/r/blender/](<https://www.reddit.com/r/blender/>) | [https://www\.reddit\.com/r/blender/](<https://www.reddit.com/r/blender/>) | reddit | None | None |
| Grand Theft Auto V Enhanced | 74\.5 | CNY | [https://store\.steampowered\.com/app/3240220/](<https://store.steampowered.com/app/3240220/>) | [https://store\.steampowered\.com/api/featuredcategories](<https://store.steampowered.com/api/featuredcategories>) | steam | Top Sellers | Windows |
| apache/arrow | None | None | [https://github\.com/apache/arrow](<https://github.com/apache/arrow>) | [https://api\.github\.com/repos/apache/arrow](<https://api.github.com/repos/apache/arrow>) | github | None | None |
| Handmade Ceramic Coffee Mug: Porcelain Espresso Cup | 36\.37 | USD | [https://www\.etsy\.com/listing/837615700/handmade\-ceramic\-coffee\-mug\-large](<https://www.etsy.com/listing/837615700/handmade-ceramic-coffee-mug-large>) | [https://www\.etsy\.com/search?q=ceramic\+mug](<https://www.etsy.com/search?q=ceramic+mug>) | etsy | None | None |
| 3\-bedroom home for sale — Portland, OR | 595000 | USD | [https://www\.zillow\.com/portland\-or/](<https://www.zillow.com/portland-or/>) | [https://www\.zillow\.com/portland\-or/](<https://www.zillow.com/portland-or/>) | zillow | None | None |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| title | text |
| offer\_price | double precision |
| offer\_currency | text |
| source\_url | text |
| provenance\_url | text |
| source\_slug | text |
| steam\_featured\_section | text |
| steam\_platforms | text |
| steam\_discount\_percent | integer |
| city | text |
| region | text |
| airbnb\_accommodation\_type | text |
| airbnb\_guest\_capacity | integer |
| airbnb\_rating\_out\_of\_5 | double precision |
| airbnb\_review\_count | integer |
| listing\_status | text |
| zillow\_bedrooms | integer |
| zillow\_bathrooms | integer |
| zillow\_area\_sqft | integer |
| github\_license | text |
| github\_primary\_language | text |
| github\_stars | integer |
| github\_forks | integer |
| reddit\_community | text |
| reddit\_created\_utc | text |
| reddit\_score | integer |
| reddit\_comment\_count | integer |
| etsy\_search\_term | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["examples"]
  n1["curate"]
  n2["Examples"]
  n1 --> n2
  n0 --> n1
  n0 --> n1
```

- **examples**: Saved public examples
- **curate**: Choose one saved example per source and replace the Reddit entry with anonymous post metrics\.
- **Examples**: sink

## Version history

- 2026-12-15T13:24:28.664320Z: v1: Curate one public example per source and replace the Reddit community profile with anonymous post metrics\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/public-games-stays-homes-repositories-communities-and-produc-8f173cedd469?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
