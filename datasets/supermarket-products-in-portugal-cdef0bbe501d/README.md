# Supermarket Products in Portugal

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Product catalogue for Portuguese supermarkets with product identifiers, prices and nutrition details where available\.

[Get the full dataset for free](https://www.jsonify.com/datasets/supermarket-products-in-portugal-cdef0bbe501d?action=get) — CSV or JSON · Email required

- Refresh: weekly
- Active pipeline version: 13
- Last published: 2026-12-10T00:40:35.201560Z

## The brief

> I need this data: Product catalogue for Portuguese supermarkets with product identifiers, prices and nutrition details where available\.

Summary from the public dataset description.

## Supermarket Products in Portugal / Products

130,120 total rows · 50 sampled · Output revision 8
Published: 2026-12-10T00:40:35.201560Z · Producing pipeline version: 10

[CSV sample](outputs/df13a84e611f/products-4edc8bfafc6b/sample.csv) · [JSON sample](outputs/df13a84e611f/products-4edc8bfafc6b/sample.json) · [Schema](outputs/df13a84e611f/products-4edc8bfafc6b/schema.json)

| name | brand | price\_eur | image\_url | promo\_price\_eur | unit\_price\_eur | unit\_price\_basis | product\_url |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1000 Curvas Chardonnay Alvarinho Branco Vinho Verde | 1000 Curvas | 15\.89 | [https://www\.continente\.pt/dw/image/v2/BDVS\_PRD/on/demandware\.static/\-/Sites\-col\-master\-catalog/default/dw1c22da1a/images/col/769/7695856\-frente\-online\.jpg?sw=2000&amp;sh=2000](<https://www.continente.pt/dw/image/v2/BDVS_PRD/on/demandware.static/-/Sites-col-master-catalog/default/dw1c22da1a/images/col/769/7695856-frente-online.jpg?sw=2000&amp;sh=2000>) | None | 21\.19 | per l | [https://www\.continente\.pt/produto/1000\-curvas\-chardonnay\-alvarinho\-branco\-vinho\-verde\-7695856\.html](<https://www.continente.pt/produto/1000-curvas-chardonnay-alvarinho-branco-vinho-verde-7695856.html>) |
| 1000 Curvas Chardonnay Alvarinho Oak Branco Vinho Verde | 1000 Curvas | 18\.49 | [https://www\.continente\.pt/dw/image/v2/BDVS\_PRD/on/demandware\.static/\-/Sites\-col\-master\-catalog/default/dw67693399/images/col/769/7695861\-frente\-online\.jpg?sw=2000&amp;sh=2000](<https://www.continente.pt/dw/image/v2/BDVS_PRD/on/demandware.static/-/Sites-col-master-catalog/default/dw67693399/images/col/769/7695861-frente-online.jpg?sw=2000&amp;sh=2000>) | None | 24\.65 | per l | [https://www\.continente\.pt/produto/1000\-curvas\-chardonnay\-alvarinho\-oak\-branco\-vinho\-verde\-7695861\.html](<https://www.continente.pt/produto/1000-curvas-chardonnay-alvarinho-oak-branco-vinho-verde-7695861.html>) |
| 1000 Curvas Chardonnay Alvarinho Vinho Branco | 1000 Curvas | 11\.99 | [https://www\.continente\.pt/dw/image/v2/BDVS\_PRD/on/demandware\.static/\-/Sites\-col\-master\-catalog/default/dw31504bc7/images/col/745/7454285\-hero\.jpg?sw=2000&amp;sh=2000](<https://www.continente.pt/dw/image/v2/BDVS_PRD/on/demandware.static/-/Sites-col-master-catalog/default/dw31504bc7/images/col/745/7454285-hero.jpg?sw=2000&amp;sh=2000>) | None | 15\.99 | per l | [https://www\.continente\.pt/produto/1000\-curvas\-chardonnay\-alvarinho\-vinho\-branco\-7454285\.html](<https://www.continente.pt/produto/1000-curvas-chardonnay-alvarinho-vinho-branco-7454285.html>) |
| 1000 Curvas Oak Chardonnay Alvarinho Vinho Branco | 1000 Curvas | 14\.99 | [https://www\.continente\.pt/dw/image/v2/BDVS\_PRD/on/demandware\.static/\-/Sites\-col\-master\-catalog/default/dw39c5e4e8/images/col/745/7454286\-hero\.jpg?sw=2000&amp;sh=2000](<https://www.continente.pt/dw/image/v2/BDVS_PRD/on/demandware.static/-/Sites-col-master-catalog/default/dw39c5e4e8/images/col/745/7454286-hero.jpg?sw=2000&amp;sh=2000>) | None | 19\.99 | per l | [https://www\.continente\.pt/produto/1000\-curvas\-oak\-chardonnay\-alvarinho\-vinho\-branco\-7454286\.html](<https://www.continente.pt/produto/1000-curvas-oak-chardonnay-alvarinho-vinho-branco-7454286.html>) |
| 1000 Curvas Touriga Nacional &amp; Avesso Vinho Tinto | 1000 Curvas | 26\.7 | [https://www\.continente\.pt/dw/image/v2/BDVS\_PRD/on/demandware\.static/\-/Sites\-col\-master\-catalog/default/dw54adb8d1/images/col/745/7454490\-hero\.jpg?sw=2000&amp;sh=2000](<https://www.continente.pt/dw/image/v2/BDVS_PRD/on/demandware.static/-/Sites-col-master-catalog/default/dw54adb8d1/images/col/745/7454490-hero.jpg?sw=2000&amp;sh=2000>) | None | 35\.6 | per l | [https://www\.continente\.pt/produto/1000\-curvas\-touriga\-nacional\-avesso\-vinho\-tinto\-7454490\.html](<https://www.continente.pt/produto/1000-curvas-touriga-nacional-avesso-vinho-tinto-7454490.html>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| name | text |
| brand | text |
| price\_eur | double precision |
| image\_url | text |
| promo\_price\_eur | double precision |
| unit\_price\_eur | double precision |
| unit\_price\_basis | text |
| product\_url | text |
| retailer | text |
| ean | text |
| additional\_eans | jsonb |
| category\_path | text |
| pack\_size\_text | text |
| pack\_size\_value | double precision |
| pack\_size\_unit | text |
| promo\_text | text |
| is\_private\_label | boolean |
| observed\_date | text |
| nutri\_score | text |
| energy\_kcal | double precision |
| fat\_g | double precision |
| saturated\_fat\_g | double precision |
| carbohydrate\_g | double precision |
| sugars\_g | double precision |
| fibre\_g | double precision |
| protein\_g | double precision |
| salt\_g | double precision |
| ingredients | text |
| loyalty\_price\_eur | double precision |
| regular\_price\_eur | double precision |
| evidence\_source | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["published#95;products"]
  n1["extension#95;products"]
  n2["discovery"]
  n3["detail"]
  n4["merge#95;products"]
  n5["categories"]
  n6["listings"]
  n7["unique#95;items"]
  n8["product"]
  n9["inter#95;departments"]
  n10["inter#95;shelf#95;batches"]
  n11["inter#95;inventory"]
  n12["inter#95;batches"]
  n13["inter#95;details"]
  n14["combine#95;retailers"]
  n15["eci#95;departments"]
  n16["eci#95;section#95;pages"]
  n17["eci#95;order#95;pages"]
  n18["eci#95;page"]
  n19["eci#95;unique"]
  n20["eci#95;product"]
  n21["eci#95;combine"]
  n22["portuguese#95;listings"]
  n23["pt#95;listing#95;cards"]
  n24["nine#95;products"]
  n25["Products"]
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
  n13 --> n14
  n14 --> n15
  n15 --> n16
  n16 --> n17
  n17 --> n18
  n18 --> n19
  n19 --> n20
  n20 --> n21
  n21 --> n22
  n22 --> n23
  n23 --> n24
  n24 --> n25
  n0 --> n2
  n1 --> n2
  n0 --> n2
  n0 --> n4
  n1 --> n22
  n0 --> n22
  n0 --> n24
```

- **published\_products**: Existing Products snapshot for an incremental launch\.
- **extension\_products**: Verified extension Products rows for the initial publication\.
- **discovery**: Read the retailers’ published product sitemaps and keep each retailer identifier once\.
- **detail**: Read the product identity, grocery breadcrumb, prices and retailer label panel\.
- **merge\_products**: Preserve the published Continente products while adding the two newly collected retailers\.
- **categories**: Find every Lidl catalogue department and its public product index\.
- **listings**: Reconcile Lidl’s public product index with every page of the live catalogue\.
- **unique\_items**: Count distinct catalogue articles before expanding their variants\.
- **product**: Read current Lidl shelf prices, member offers, breadcrumbs, variants and product labels\.
- **inter\_departments**: Save Lidl rows unchanged and discover Torres Vedras store departments\.
- **inter\_shelf\_batches**: Create bounded groups of online store shelves\.
- **inter\_inventory**: Read every page of each store shelf from the guest app catalogue\.
- **inter\_batches**: Group product lookups into bounded batches\.
- **inter\_details**: Match local store offers to product labels by article ID\.
- **combine\_retailers**: Combine the unchanged Lidl output and Torres Vedras products on the shared schema\.
- **eci\_departments**: Save both earlier retailers unchanged and find all Lisbon supermarket departments\.
- **eci\_section\_pages**: Read each department and its published number of pages\.
- **eci\_order\_pages**: Order catalogue pages so short verification runs cover several departments\.
- **eci\_page**: Verify pagination and read exact product links from each department grid\.
- **eci\_unique**: Deduplicate products across supermarket departments and check the coverage of each department\.
- **eci\_product**: Format distinct products directly from Lisbon department cards and their embedded records\.
- **eci\_combine**: Publish the three retailers together and report the count of valid Lisbon barcodes\.
- **portuguese\_listings**: Read Portuguese grocery offers and discover food categories in the independent Mercadona directory\.
- **pt\_listing\_cards**: Read grocery cards from Portuguese weekly offers, online snacks and secondary catalogue pages\.
- **nine\_products**: Combine grocery listings without treating secondary records as retailer\-issued product identifiers\.
- **Products**: sink

## Version history

- 2026-12-04T16:21:31.430871Z: v1: Added Continente grocery product reference catalogue\.
- 2026-12-06T07:59:27.433611Z: v2: Added Pingo Doce and Auchan Portugal to the existing Products table\.
- 2026-12-08T14:24:03.972959Z: v3: Refresh all eligible Torres Vedras shelves from its app catalogue, preserving retailer evidence and confirming category counts\.
- 2026-12-08T14:32:55.385352Z: v4: Reconnect to the same store after temporary initial connection failures\.
- 2026-12-08T15:00:03.443421Z: v5: Preserve ALDI offer dates on multi\-image product pages and match secondary catalogue identities using the same category response\.
- 2026-12-08T15:39:07.925320Z: v6: Recover ALDI product details from the matching card without changing catalogue order, offer dates or assortment\.
- 2026-12-08T17:16:53.713905Z: v7: Confirm non\-grocery lighting by ALDI’s own product heading and retry temporary Intermarché page timeouts without dropping shelves\.
- 2026-12-08T18:33:29.411191Z: v8: Prevent shared ALDI images from being assigned to the wrong product flavour on either listing or detail pages\.
- 2026-12-09T16:52:16.897147Z: v9: Auchan promotion fields now use the visible reference price and verified discount\. The Auchan\-only update preserves shelf prices and the other eight retailers\.
- 2026-12-10T00:37:51.190277Z: v10: The expanded Lidl catalogue separates ordinary, promotional and member prices\. Advance offers use their advertised numeric prices and show their applicable dates\.
- 2026-12-14T08:29:55.160452Z: v11: Continente products can now be read from their matching shelf cards when their individual product links lead to a shelf instead\. Earlier observations keep their original dates if a matching card is missing\.
- 2026-12-15T08:09:25.613600Z: v12: Keep earlier dated observations when a Continente product link returns to the homepage without showing the requested item\.
- 2026-12-15T08:17:56.019753Z: v13: Keep earlier dated observations when a Continente product page returns not found\. Access and server errors still stop the update\.

## Recorded repairs

- 2026-12-08T14:27:08.289908Z: no change
- 2026-12-08T14:30:16.542686Z: no change
- 2026-12-08T14:32:07.990445Z: no change
- 2026-12-08T14:33:47.033096Z: repaired
- 2026-12-08T14:41:49.825813Z: no change
- 2026-12-08T14:42:16.539921Z: no change
- 2026-12-08T14:50:31.914642Z: no change
- 2026-12-08T14:53:56.835926Z: no change
- 2026-12-08T15:00:51.701108Z: repaired
- 2026-12-08T15:18:54.239598Z: no change
- 2026-12-08T15:39:54.608701Z: repaired
- 2026-12-08T16:16:22.949438Z: no change
- 2026-12-08T16:18:32.565804Z: no change
- 2026-12-08T16:56:59.049158Z: temporary blocker
- 2026-12-14T08:03:15.106466Z: no change
- 2026-12-14T08:04:47.785856Z: no change
- 2026-12-14T08:05:45.959953Z: no change
- 2026-12-14T08:30:04.893611Z: repaired
- 2026-12-14T13:44:34.865676Z: no change
- 2026-12-14T13:46:34.979611Z: no change
- 2026-12-15T00:35:49.101156Z: no change
- 2026-12-15T08:06:54.946355Z: no change
- 2026-12-15T08:09:41.191384Z: repaired
- 2026-12-15T08:15:38.262958Z: no change
- 2026-12-15T08:18:03.378170Z: repaired
- 2026-12-15T09:49:42.052397Z: no change
- 2026-12-15T09:51:11.833465Z: repair failed

[Get the full dataset for free](https://www.jsonify.com/datasets/supermarket-products-in-portugal-cdef0bbe501d?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
