# TikTok Shop US: Category Listings and Official Ranking Products

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

US TikTok Shop dataset with 305 products across category listings and the official overall ranking\. Category listings show displayed sold counts; the ranking uses the source's past\-30\-day label\.

[Get the full dataset for free](https://www.jsonify.com/datasets/tiktok-shop-best-sellers-us-3d1d206ec306?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 4
- Last published: 2026-11-18T15:12:10.900463Z

## The brief

> I need this data: US TikTok Shop dataset with 305 products across category listings and the official overall ranking\. Category listings show displayed sold counts; the ranking uses the source's past\-30\-day label\.

Summary from the public dataset description.

## TikTok Shop Best\-Sellers: US / products

287 total rows · 50 sampled · Output revision 7
Published: 2026-11-18T15:12:10.900463Z · Producing pipeline version: 4

[CSV sample](outputs/6e125de82729/products-0a3e27b8ca81/sample.csv) · [JSON sample](outputs/6e125de82729/products-0a3e27b8ca81/sample.json) · [Schema](outputs/6e125de82729/products-0a3e27b8ca81/schema.json)

| product\_title | price | currency | market | original\_list\_price | product\_url | source\_url | shop\_url |
| --- | --- | --- | --- | --- | --- | --- | --- |
| The Strawberry Donut Hot Sauce \- Stawberry, Maple Syrup and Jalapeno flavor in 5\.5 oz bottle\. | 12\.99 | USD | US | None | [https://shop\.tiktok\.com/us/pdp/strawberry\-donut\-hot\-sauce\-by\-hungryboytm\-sweet\-spicy\-flavor/1730589346994557703](<https://shop.tiktok.com/us/pdp/strawberry-donut-hot-sauce-by-hungryboytm-sweet-spicy-flavor/1730589346994557703>) | [https://shop\.tiktok\.com/us/c/food\-beverages/700437](<https://shop.tiktok.com/us/c/food-beverages/700437>) | None |
| CKLT 26\-40in Handmade Twisted Rope Fire Poker with Hang\-Ready Ring, Indoor/Outdoor Accessory for Fireplace, Wood Stove, Patio Fire Pit | 17\.99 | USD | US | None | [https://shop\.tiktok\.com/us/pdp/fire\-poker\-40in\-stainless\-steel\-by\-cklt\-handmade\-design\-indoor\-outdoor\-use\-perfect\-for\-campfires/1731033927744720901](<https://shop.tiktok.com/us/pdp/fire-poker-40in-stainless-steel-by-cklt-handmade-design-indoor-outdoor-use-perfect-for-campfires/1731033927744720901>) | [https://shop\.tiktok\.com/us/c/home\-improvement/604968](<https://shop.tiktok.com/us/c/home-improvement/604968>) | [https://shop\.tiktok\.com/us/store/cklt\-store/7496143577260918789](<https://shop.tiktok.com/us/store/cklt-store/7496143577260918789>) |
| High\-Pressure Metal 1\-Burner Propane Camping Stove \- 100000 BTU Output, Independent Flame Control, Detachable Legs, PSI Regulator, Portable Kitchen, Outdoor Cooking Station, Camping Accessory for Backyard, Tailgating | 70\.2 | USD | US | 117 | [https://shop\.tiktok\.com/us/pdp/camping\-stove\-gas\-stove\-high\-pressure\-portable/1731974562184074052](<https://shop.tiktok.com/us/pdp/camping-stove-gas-stove-high-pressure-portable/1731974562184074052>) | [https://shop\.tiktok\.com/us/c/sports\-outdoor/603014](<https://shop.tiktok.com/us/c/sports-outdoor/603014>) | [https://shop\.tiktok\.com/us/store/wuudi/7496221891573287748](<https://shop.tiktok.com/us/store/wuudi/7496221891573287748>) |
| Plant\-Based Tapioca\-Tofu Unscented Cat Litter for Kittens &amp; Automatic Litter Boxes \- 24 Months Shelf Life, Odor Control, Neutralizes Ammonia, Quick Clumping, Low Dust, Soft Texture Eases Paw Pressure | 64\.87 | USD | US | None | [https://shop\.tiktok\.com/us/pdp/cassava\-cat\-litter\-moonforest\-low\-dust\-quick\-clumping\-odor\-control/1731351197821472961](<https://shop.tiktok.com/us/pdp/cassava-cat-litter-moonforest-low-dust-quick-clumping-odor-control/1731351197821472961>) | [https://shop\.tiktok\.com/us/c/pet\-supplies/602118](<https://shop.tiktok.com/us/c/pet-supplies/602118>) | [https://shop\.tiktok\.com/us/store/moonforest/7496121185931593921](<https://shop.tiktok.com/us/store/moonforest/7496121185931593921>) |
| Ouran High School Host Club, Vol\. 1 \-\- Bisco Hatori \- Paperback | 17\.98 | USD | US | None | [https://shop\.tiktok\.com/us/pdp/ouran\-high\-school\-host\-club\-volume\-1\-by\-bisco\-hatori\-paperback/1732203840243602200](<https://shop.tiktok.com/us/pdp/ouran-high-school-host-club-volume-1-by-bisco-hatori-paperback/1732203840243602200>) | [https://shop\.tiktok\.com/us/c/books\-magazines\-audio/801928](<https://shop.tiktok.com/us/c/books-magazines-audio/801928>) | [https://shop\.tiktok\.com/us/store/book\-mortar/7495028558075104024](<https://shop.tiktok.com/us/store/book-mortar/7495028558075104024>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| product\_title | text |
| price | double precision |
| currency | text |
| market | text |
| original\_list\_price | double precision |
| product\_url | text |
| source\_url | text |
| shop\_url | text |
| shop\_seller\_name | text |
| category | text |
| source\_rank | text |
| sales\_count | text |
| rating | double precision |
| review\_count | integer |
| ranking\_basis | text |
| ranking\_window\_end | text |
| collected\_at | text |
| listing\_type | text |
| original\_list\_price\_source\_url | text |
| price\_source\_url | text |
| product\_page\_status | text |
| sales\_count\_source\_url | text |
| product\_id | text |

## TikTok Shop Best\-Sellers: US / official\_rankings

18 total rows · 10 sampled · Output revision 7
Published: 2026-11-18T15:12:10.900463Z · Producing pipeline version: 4

[CSV sample](outputs/6e125de82729/official-rankings-79032324a2f3/sample.csv) · [JSON sample](outputs/6e125de82729/official-rankings-79032324a2f3/sample.json) · [Schema](outputs/6e125de82729/official-rankings-79032324a2f3/schema.json)

| product\_title | price | currency | market | original\_list\_price | product\_url | shop\_seller\_name | shop\_url |
| --- | --- | --- | --- | --- | --- | --- | --- |
| \[Dr\.Melaxin Official\] Gifted Collagen Boost Set Pore Spot Skin Care Calcium Collagen Volume Firming Balm for Enhanced Skin Health routine | 89\.7 | USD | US | 354\.9 | [https://shop\.tiktok\.com/us/pdp/gifted\-collagen\-boost\-set\-for\-enhanced\-skin\-health\-routine/1731997246433955867](<https://shop.tiktok.com/us/pdp/gifted-collagen-boost-set-for-enhanced-skin-health-routine/1731997246433955867>) | Dr\.Melaxin | [https://shop\.tiktok\.com/us/store/dr\-melaxin/7495830785034323995](<https://shop.tiktok.com/us/store/dr-melaxin/7495830785034323995>) |
| SEESE Turbo Jet Leaf Blower,Cordless Leaf Blower, Violent Turbo Fan, Pure Copper Motor,Car Drying After Wash, Handheld Snow Blower,Cordless Turbo Power Air Duster,Home Improve,Garden Mainte Holiday gifts, Halloween gifts | 55\.97 | USD | US | 59\.88 | [https://shop\.tiktok\.com/us/pdp/turbo\-jet\-blower\-by\-brand\-cordless\-leaf\-blower\-with\-brushless\-motor/1730265456935932567](<https://shop.tiktok.com/us/pdp/turbo-jet-blower-by-brand-cordless-leaf-blower-with-brushless-motor/1730265456935932567>) | SEESE OS | [https://shop\.tiktok\.com/us/store/seese\-os/7495979179047422615](<https://shop.tiktok.com/us/store/seese-os/7495979179047422615>) |
| Crocs Women's Saturday Two\-Strap Sandals | 58\.49 | USD | US | 44\.99 | [https://shop\.tiktok\.com/us/pdp/crocs\-womens\-saturday\-two\-strap\-sandals\-adjustable\-straps/1732211811415856062](<https://shop.tiktok.com/us/pdp/crocs-womens-saturday-two-strap-sandals-adjustable-straps/1732211811415856062>) | CROCS US SHOP | [https://shop\.tiktok\.com/us/store/crocs\-us\-shop/7495832567110863806](<https://shop.tiktok.com/us/store/crocs-us-shop/7495832567110863806>) |
| \[Dr\.Melaxin Official\] Peel Shot Keratin Care Kojic Acid Turmeric Spray 200ml Pore Clearing Exfoliating Formula Skin Repair Scrub | 36\.27 | USD | US | 52 | [https://shop\.tiktok\.com/us/pdp/keratin\-kojic\-acid\-hair\-growth\-spray\-200ml\-dr\-melaxin/1731572915654201371](<https://shop.tiktok.com/us/pdp/keratin-kojic-acid-hair-growth-spray-200ml-dr-melaxin/1731572915654201371>) | Dr\.Melaxin | [https://shop\.tiktok\.com/us/store/dr\-melaxin/7495830785034323995](<https://shop.tiktok.com/us/store/dr-melaxin/7495830785034323995>) |
| HydroJug Traveler \| Leak\-Proof Insulated Tumbler with Flip Straw &amp; Cup Holder Fit Flasks Lid Drinkware Leakproof Tumbler Ergonomic Handle Ergonomic Handle | 29\.99 | USD | US | 29\.99 | [https://shop\.tiktok\.com/us/pdp/hydrojug\-traveler\-leak\-proof\-insulated\-tumbler\-with\-flip\-straw/1729553368065741562](<https://shop.tiktok.com/us/pdp/hydrojug-traveler-leak-proof-insulated-tumbler-with-flip-straw/1729553368065741562>) | HydroJug | [https://shop\.tiktok\.com/us/store/hydrojug/7495238469447617274](<https://shop.tiktok.com/us/store/hydrojug/7495238469447617274>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| product\_title | text |
| price | double precision |
| currency | text |
| market | text |
| original\_list\_price | double precision |
| product\_url | text |
| shop\_seller\_name | text |
| shop\_url | text |
| source\_url | text |
| category | text |
| source\_rank | integer |
| sales\_count | text |
| rating | double precision |
| review\_count | integer |
| ranking\_basis | text |
| ranking\_window\_end | text |
| collected\_at | text |
| listing\_type | text |
| product\_page\_status | text |
| price\_source\_url | text |
| original\_list\_price\_source\_url | text |
| sales\_count\_source\_url | text |
| product\_id | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["sources"]
  n1["source#95;pages"]
  n2["discover"]
  n3["deduplicate"]
  n4["product#95;detail"]
  n5["qa#95;sort"]
  n6["separate"]
  n7["products"]
  n8["official#95;rankings"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n0 --> n1
  n6 --> n7
  n6 --> n8
  n0 --> n1
```

- **sources**: Official TikTok Shop US overall ranking and all28 top\-level public category pages linked from TikTok Shop\.
- **source\_pages**: Select the official overall ranking and publicly linked US category pages\.
- **discover**: Read each public ranking or category document without login or verification and select its listing links\.
- **deduplicate**: Keep one record per product, retain official ranking membership and separate category\-only products\.
- **product\_detail**: Read every selected public product page for price, seller and shop link, sold count, rating, reviews and category\.
- **qa\_sort**: Check market, currency, identities and numeric values, then sort the category sample by displayed sold count and keep official ranks in order\.
- **separate**: Publish the category sample separately from TikTok's official ranking products\.
- **products**: Public category sample ordered by displayed lifetime sold count, not an official best\-seller chart\.
- **official\_rankings**: Products actually observed on TikTok Shop's official overall ranking\.

## Version history

- 2026-11-16T21:57:59.201743Z: v1: Save a one\-off public US and UK best\-seller snapshot with missing fields left blank and third\-party estimates shown separately\.
- 2026-11-16T22:02:20.192116Z: v2: Correct the source attribution and reporting period for supplementary estimates on two products\.
- 2026-11-17T08:42:19.665387Z: v3: Replace third\-party data with TikTok Shop\-only US category samples and a separate official ranking, including public product\-page details and source\-labelled prices\.
- 2026-11-17T08:59:35.986646Z: v4: Read category and ranking pages freshly to avoid retaining an earlier empty category response\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/tiktok-shop-best-sellers-us-3d1d206ec306?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
