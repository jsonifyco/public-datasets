# Paris Supermarket Prices and Product Catalogue

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Product listings and prices from French supermarket retailers, including Carrefour, E\.Leclerc, Auchan, Intermarché, Super U and Monoprix\.

[Get the full dataset for free](https://www.jsonify.com/datasets/supermarket-products-in-paris-6bb96540e5f9?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 66
- Last published: 2026-11-12T21:39:00.849257Z

## The brief

> I need this data: Product listings and prices from French supermarket retailers, including Carrefour, E\.Leclerc, Auchan, Intermarché, Super U and Monoprix\.

Summary from the public dataset description.

## Supermarket Products in France / products

170,556 total rows · 50 sampled · Output revision 8
Published: 2026-11-12T21:39:00.841915Z · Producing pipeline version: 66

[CSV sample](outputs/5bba15b41143/products-0a3e27b8ca81/sample.csv) · [JSON sample](outputs/5bba15b41143/products-0a3e27b8ca81/sample.json) · [Schema](outputs/5bba15b41143/products-0a3e27b8ca81/schema.json)

| image\_url | product\_name | brand | price | currency | price\_per\_unit | unit\_price\_label | product\_url |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [https://media\.carrefour\.fr/medias/02fb88159641444a8bc77dbd4c3f09f8/p\_540x540/0818abefa2804e45af20a36a3a11d601\_image\.jpg](<https://media.carrefour.fr/medias/02fb88159641444a8bc77dbd4c3f09f8/p_540x540/0818abefa2804e45af20a36a3a11d601_image.jpg>) | 1001KDO Friandises Chien Nature Triangles Avec Cabillaud | 1001KDO | 13 | EUR | None | None | [https://www\.carrefour\.fr/p/friandises\-chien\-nature\-triangles\-avec\-cabillaud\-3666639124639](<https://www.carrefour.fr/p/friandises-chien-nature-triangles-avec-cabillaud-3666639124639>) |
| [https://media\.carrefour\.fr/medias/b69e7f3da8aa4d0c90596e06fd627cfa/p\_540x540/48792095e13846389752b4c64e3cbf52\_image\.jpg](<https://media.carrefour.fr/medias/b69e7f3da8aa4d0c90596e06fd627cfa/p_540x540/48792095e13846389752b4c64e3cbf52_image.jpg>) | 1001KDO Bac A Litière Pour Chat Lexie | 1001KDO | 46 | EUR | None | None | [https://www\.carrefour\.fr/p/bac\-a\-litiere\-pour\-chat\-lexie\-3666639109551](<https://www.carrefour.fr/p/bac-a-litiere-pour-chat-lexie-3666639109551>) |
| [https://media\.carrefour\.fr/medias/766ffdb1c2c94e1a9d80d9b71e505fba/p\_540x540/c423b89b0fa645f8a2a92805e667ec0e\_image\.jpg](<https://media.carrefour.fr/medias/766ffdb1c2c94e1a9d80d9b71e505fba/p_540x540/c423b89b0fa645f8a2a92805e667ec0e_image.jpg>) | 1001KDO Coussin Rectangle Pour Chien Naya | 1001KDO | 61 | EUR | None | None | [https://www\.carrefour\.fr/p/coussin\-rectangle\-pour\-chien\-naya\-3666639133952](<https://www.carrefour.fr/p/coussin-rectangle-pour-chien-naya-3666639133952>) |
| [https://media\.carrefour\.fr/medias/9091cb7bfeca49c990efc1957c5ddc7e/p\_540x540/89689cba5fc34958980e73e65e5b68d2\_image\.jpg](<https://media.carrefour.fr/medias/9091cb7bfeca49c990efc1957c5ddc7e/p_540x540/89689cba5fc34958980e73e65e5b68d2_image.jpg>) | 1001KDO Coussin Panier Côtelé Rectangle | 1001KDO | 126 | EUR | None | None | [https://www\.carrefour\.fr/p/coussin\-panier\-cotele\-rectangle\-3666639117334](<https://www.carrefour.fr/p/coussin-panier-cotele-rectangle-3666639117334>) |
| [https://media\.carrefour\.fr/medias/aa045c257c07499abc29bd317e850d32/p\_540x540/9c7a972c11624840945e70db9fbaaa35\_image\.jpg](<https://media.carrefour.fr/medias/aa045c257c07499abc29bd317e850d32/p_540x540/9c7a972c11624840945e70db9fbaaa35_image.jpg>) | 1001KDO Distributeur De Nourriture Automatique Programmable Dozer | 1001KDO | 52 | EUR | None | None | [https://www\.carrefour\.fr/p/distributeur\-de\-nourriture\-automatique\-programmable\-dozer\-3666639133174](<https://www.carrefour.fr/p/distributeur-de-nourriture-automatique-programmable-dozer-3666639133174>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| image\_url | text |
| product\_name | text |
| brand | text |
| price | double precision |
| currency | text |
| price\_per\_unit | double precision |
| unit\_price\_label | text |
| product\_url | text |
| category | text |
| category\_url | text |
| pack\_size | text |
| promotion | text |
| availability | boolean |
| retailer | text |
| location\_scope | text |
| store\_name | text |
| store\_address | text |
| store\_id | text |
| product\_id | text |
| observed\_at | text |

## Supermarket Products in France / categories

2,608 total rows · 50 sampled · Output revision 8
Published: 2026-11-12T21:39:00.841915Z · Producing pipeline version: 66

[CSV sample](outputs/5bba15b41143/categories-a6216ea03e57/sample.csv) · [JSON sample](outputs/5bba15b41143/categories-a6216ea03e57/sample.json) · [Schema](outputs/5bba15b41143/categories-a6216ea03e57/schema.json)

| category | source\_name | store\_name | products | reported\_total | pages | complete | category\_url |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Crochets anti\-mites | Carrefour | Carrefour Paris Auteuil | 3 | 3 | 1 | True | [https://www\.carrefour\.fr/r/entretien\-et\-nettoyage/insecticides/mites/crochets](<https://www.carrefour.fr/r/entretien-et-nettoyage/insecticides/mites/crochets>) |
| Nettoyants bois et meubles | Carrefour | Carrefour Paris Auteuil | 2 | 2 | 1 | True | [https://www\.carrefour\.fr/r/entretien\-et\-nettoyage/produits\-entretien/materiaux\-specifiques/nettoyants\-bois\-meubles](<https://www.carrefour.fr/r/entretien-et-nettoyage/produits-entretien/materiaux-specifiques/nettoyants-bois-meubles>) |
| Maquereaux | Carrefour | Carrefour Paris Auteuil | 17 | 17 | 1 | True | [https://www\.carrefour\.fr/r/epicerie\-salee/conserves\-et\-bocaux/conserves\-poissons/maquereaux](<https://www.carrefour.fr/r/epicerie-salee/conserves-et-bocaux/conserves-poissons/maquereaux>) |
| Comté | Carrefour | Carrefour Paris Auteuil | 18 | 18 | 1 | True | [https://www\.carrefour\.fr/r/cremerie/fromage\-deguster/pate\-pressee\-douce/comte](<https://www.carrefour.fr/r/cremerie/fromage-deguster/pate-pressee-douce/comte>) |
| Sensible et Anti\-caries | Carrefour | Carrefour Paris Auteuil | 10 | 10 | 1 | True | [https://www\.carrefour\.fr/r/parapharmacie/dentaire/dentifrice\-adulte/sensible\-et\-anti\-caries](<https://www.carrefour.fr/r/parapharmacie/dentaire/dentifrice-adulte/sensible-et-anti-caries>) |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| category | text |
| source\_name | text |
| store\_name | text |
| products | integer |
| reported\_total | integer |
| pages | integer |
| complete | boolean |
| category\_url | text |
| started\_at | text |
| completed\_at | text |

## Supermarket Products in Paris / departments

1,036 total rows · 50 sampled · Output revision 3
Published: 2026-11-12T21:39:00.849257Z · Producing pipeline version: 66

[CSV sample](outputs/732f571c43aa/departments-fc3bfaaef787/sample.csv) · [JSON sample](outputs/732f571c43aa/departments-fc3bfaaef787/sample.json) · [Schema](outputs/732f571c43aa/departments-fc3bfaaef787/schema.json)

| source\_name | category\_url | route\_url | category\_name | retailer | store\_name | store\_address | store\_id |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Auchan | [https://www\.auchan\.fr/oeufs\-produits\-laitiers/ca\-n01](<https://www.auchan.fr/oeufs-produits-laitiers/ca-n01>) | [https://www\.auchan\.fr/oeufs\-produits\-laitiers/ca\-n01](<https://www.auchan.fr/oeufs-produits-laitiers/ca-n01>) | Produits laitiers, oeufs, fromages | Auchan | Auchan Click&amp;Collect Supermarché Tolbiac\-Paris | 204 Rue de Tolbiac, 75013 Paris | 6197 |
| Courses U | [https://www\.coursesu\.com/c/chocolats\-de\-noel/chocolats\-et\-specialites\-a\-offrir/liqueurs](<https://www.coursesu.com/c/chocolats-de-noel/chocolats-et-specialites-a-offrir/liqueurs>) | [https://www\.coursesu\.com/c/chocolats\-de\-noel/chocolats\-et\-specialites\-a\-offrir/liqueurs](<https://www.coursesu.com/c/chocolats-de-noel/chocolats-et-specialites-a-offrir/liqueurs>) | Liqueurs | Super U | Super U Paris Custine | 48B rue Custine, 75018 | 20015 |
| Courses U | [https://www\.coursesu\.com/c/produits\-laitiers\-oeufs\-et\-fromages/fromages\-a\-deguster/fromages\-enfant\-et\-portions\-individuelles](<https://www.coursesu.com/c/produits-laitiers-oeufs-et-fromages/fromages-a-deguster/fromages-enfant-et-portions-individuelles>) | [https://www\.coursesu\.com/c/produits\-laitiers\-oeufs\-et\-fromages/fromages\-a\-deguster/fromages\-enfant\-et\-portions\-individuelles](<https://www.coursesu.com/c/produits-laitiers-oeufs-et-fromages/fromages-a-deguster/fromages-enfant-et-portions-individuelles>) | Fromages enfant et portions individuelles | Super U | Super U Paris Custine | 48B rue Custine, 75018 | 20015 |
| Courses U | [https://www\.coursesu\.com/c/entretien\-et\-nettoyage/nettoyants/eponge\-et\-tampon](<https://www.coursesu.com/c/entretien-et-nettoyage/nettoyants/eponge-et-tampon>) | [https://www\.coursesu\.com/c/entretien\-et\-nettoyage/nettoyants/eponge\-et\-tampon](<https://www.coursesu.com/c/entretien-et-nettoyage/nettoyants/eponge-et-tampon>) | Eponge et tampon | Super U | Super U Paris Custine | 48B rue Custine, 75018 | 20015 |
| Courses U | [https://www\.coursesu\.com/c/viandes\-poissons/traiteur\-de\-la\-mer/aperitif\-et\-crevettes\-decortiquees](<https://www.coursesu.com/c/viandes-poissons/traiteur-de-la-mer/aperitif-et-crevettes-decortiquees>) | [https://www\.coursesu\.com/c/viandes\-poissons/traiteur\-de\-la\-mer/aperitif\-et\-crevettes\-decortiquees](<https://www.coursesu.com/c/viandes-poissons/traiteur-de-la-mer/aperitif-et-crevettes-decortiquees>) | Apéritif et crevettes décortiquées | Super U | Super U Paris Custine | 48B rue Custine, 75018 | 20015 |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| source\_name | text |
| category\_url | text |
| route\_url | text |
| category\_name | text |
| retailer | text |
| store\_name | text |
| store\_address | text |
| store\_id | text |
| location\_scope | text |
| store\_url | text |
| category\_id | text |
| category\_level | integer |

## How the pipeline works

```mermaid
flowchart LR
  n0["categories#95;input"]
  n1["collected#95;categories#95;input"]
  n2["departments#95;input"]
  n3["sources"]
  n4["load#95;sources"]
  n5["discover#95;departments"]
  n6["root#95;categories"]
  n7["expand#95;departments"]
  n8["plan#95;categories"]
  n9["collect#95;categories"]
  n10["refresh#95;legacy#95;categories"]
  n11["label#95;marketplace#95;offers"]
  n12["prepare#95;output"]
  n13["output#95;kind"]
  n14["shape#95;products"]
  n15["products"]
  n16["shape#95;categories"]
  n17["categories"]
  n4 --> n5
  n5 --> n6
  n6 --> n7
  n7 --> n8
  n8 --> n9
  n9 --> n10
  n10 --> n11
  n11 --> n12
  n12 --> n13
  n14 --> n15
  n16 --> n17
  n0 --> n4
  n1 --> n4
  n2 --> n4
  n3 --> n4
  n13 --> n16
  n13 --> n14
  n3 --> n4
  n2 --> n6
  n0 --> n8
  n1 --> n10
```

- **categories\_input**: Optional saved category inventory for a targeted or resumed catalogue refresh\. Leave empty to discover every configured retailer category\.
- **collected\_categories\_input**: Optional saved collected categories for reprocessing offers without recollecting retailer catalogues\.
- **departments\_input**: Optional saved department inventory for resuming category discovery\.
- **sources**: French retailer storefronts and selected Paris contexts\.
- **load\_sources**: Load the selected French retailer storefronts and Paris store contexts\.
- **discover\_departments**: Read the current grocery and everyday household departments from each French retailer\.
- **root\_categories**: Split retailer navigation into independent category discovery tasks\.
- **expand\_departments**: Resolve department landing pages to their live product\-list categories\.
- **plan\_categories**: Create a reusable inventory of all discovered retailer product categories\.
- **collect\_categories**: Traverse complete category catalogues and retain source\-backed product offers with their store context\.
- **refresh\_legacy\_categories**: Recheck older category observations when their parser evidence requires refresh, saving each completed category independently\.
- **label\_marketplace\_offers**: Resolve explicit Auchan marketplace listings into source\-confirmed seller offers, without Paris store attribution\.
- **prepare\_output**: Deduplicate offers within each retailer context and retain category completion evidence\.
- **output\_kind**: Separate current product offers from category coverage evidence\.
- **shape\_products**: Publish the current retailer product catalogue with prices, links and Paris context\.
- **products**: sink
- **shape\_categories**: Publish category traversal counts and source completion evidence\.
- **categories**: sink

## Version history

- 2026-11-01T13:14:37.191882Z: v1: Adds nine French supermarket catalogues with Paris store context\. Intermarché products are retained with explicit category coverage warnings when source totals cannot be reconciled\.
- 2026-11-01T13:41:31.510877Z: v2: Fixes Carrefour category links shared across departments so catalogue discovery can continue\.
- 2026-11-01T13:49:51.410991Z: v3: Fixes Carrefour categories that appear twice in its menu by matching the category identity on the page\. Collection can retain those categories and continue from saved progress\.
- 2026-11-01T14:16:46.066570Z: v4: Fixed Carrefour food listings that use a product identifier instead of a barcode\. Categories whose counts change during collection are retried before accepting their results\.
- 2026-11-01T14:31:08.312292Z: v5: Fixed Carrefour store selection when a hidden Drive button appears on the page\. Temporary store\-selection timeouts now use the existing retry process\.
- 2026-11-01T15:02:01.320561Z: v6: Added recovery when a Carrefour browsing session loses its response, restarting the affected category with the correct Paris store selected\.
- 2026-11-01T15:20:34.693957Z: v7: Fixed missing Carrefour products caused by repeated listings between pages\. A verified price\-order fallback now recovers the complete category\.
- 2026-11-01T15:42:06.360451Z: v8: Corrected Carrefour’s baby\-category scope to exclude toys, furniture, clothing and travel equipment while retaining everyday baby\-care products\.
- 2026-11-01T15:58:49.461544Z: v9: Completed the supermarket\-only filter for baby feeding furniture and kitchen appliances, while retaining baby food and everyday feeding accessories\.
- 2026-11-01T16:07:33.983796Z: v10: Separate Carrefour delivery\-only household offers from Paris store offers, preserving products without attributing national prices to a local store\.
- 2026-11-01T17:58:39.055021Z: v11: Recover transient Carrefour catalogue request rejections through the existing bounded fresh\-store retry\.
- 2026-11-01T19:26:32.134147Z: v12: Carrefour categories now retain every returned product when the displayed total is too low, with the discrepancy recorded in coverage notes\. Missing products and conflicting listings still stop the update\.
- 2026-11-01T20:07:27.884878Z: v13: E\.Leclerc department counts now account for products listed in multiple subcategories\. When counts differ, every subcategory is checked before the collection can continue\.
- 2026-11-01T20:13:26.625337Z: v14: E\.Leclerc subcategory collection now keeps the verified Convention store selection instead of repeating it for each page\. Temporary navigation failures get a bounded fresh\-session recovery attempt\.
- 2026-11-01T21:06:13.794864Z: v15: E\.Leclerc offer changes are now checked with one fresh category reading\. Collection continues only when the current prices and product identities agree\.
- 2026-11-01T21:46:05.329026Z: v16: Recovers Intermarché catalogue access after temporary failures and handles its updated cookie\-consent control\.
- 2026-11-01T21:52:10.081113Z: v17: Recovers temporary Intermarché page failures without immediately restarting the whole category, and spaces out page requests\.
- 2026-11-01T22:09:27.554268Z: v18: Fixes Monoprix and Courses U request sessions and handles identical sponsored Monoprix products without counting them twice\.
- 2026-11-01T22:14:09.966838Z: v19: Restarts Monoprix pagination safely when switching to a fresh browser visit\.
- 2026-11-01T22:20:45.606323Z: v20: Retries Auchan collection with a fresh verified Tolbiac visit when the selected\-store confirmation is missing\.
- 2026-11-01T22:34:44.294379Z: v21: Fixes Auchan shelf prices where conditional multi\-buy savings appear before the actual price, and refreshes affected older results\.
- 2026-11-01T22:42:56.509813Z: v22: Uses Auchan’s labelled pickup price instead of signed promotional savings, and safely restarts categories whose totals change during collection\.
- 2026-11-01T22:48:35.526601Z: v23: Auchan can now recover when its store\-selection form stalls, while still checking the exact Paris pickup store before saving prices\.
- 2026-11-01T23:05:54.816940Z: v24: Auchan categories with inconsistent displayed totals are now verified through two complete matching reads, with the discrepancy recorded alongside the products\.
- 2026-11-01T23:11:32.853614Z: v25: Auchan offer verification now ignores changing review\-count badges while continuing to check product details and prices\.
- 2026-11-01T23:40:18.729405Z: v26: Auchan collection now follows category pages that open subcategories and correctly recognizes explicitly empty store categories\.
- 2026-11-01T23:54:12.954952Z: v27: Auchan’s off\-season wine\-fair page is recorded as closed while the regular wine range continues to be collected\.
- 2026-11-02T00:00:00.684250Z: v28: Courses U categories explicitly unavailable at the selected store now produce clear coverage notes instead of stopping the collection\.
- 2026-11-02T00:10:36.905196Z: v29: Courses U image\-only campaign advertisements no longer become nameless products\. Actual product cards remain eligible, with names recovered from matching structured card data where needed\.
- 2026-11-02T00:24:55.560106Z: v30: Courses U editorial links no longer become duplicate product offers\. Previously collected categories with suspect URL identities are rechecked before publication\.
- 2026-11-02T00:38:42.468149Z: v31: Courses U recommendation carousels no longer duplicate the same products collected from category pages\.
- 2026-11-02T00:52:33.676814Z: v32: Houra categories whose totals change mid\-collection now get one fresh complete pass, which must still reconcile fully\.
- 2026-11-02T01:08:54.305579Z: v33: Houra can recover once from an identical offer repeating during pagination, without relaxing product or coverage checks\.
- 2026-11-02T01:17:29.269472Z: v34: Mon Marché recipe content is recognized separately from supermarket products and recorded in category coverage\.
- 2026-11-02T01:40:16.376775Z: v35: H2O now follows its visible links to more products, collecting the full category instead of stopping after the first page\.
- 2026-11-02T01:57:52.427429Z: v36: Final category rechecks now save progress individually\. Temporary Courses U store\-opening refusals receive two bounded retries before failing\.
- 2026-11-02T02:12:48.235626Z: v37: Courses U per\-piece unit prices no longer obscure shelf prices\. Older affected categories are rechecked before the next publication\.
- 2026-11-02T02:40:46.247437Z: v38: Removes specialist animal structures outside the requested supermarket ranges and fills source\-backed Auchan unit prices and Mon Marché pack sizes and unit prices\.
- 2026-11-02T03:17:16.433568Z: v39: Rechecks Auchan category shortfalls and only marks categories complete when collected products reconcile with their displayed totals\.
- 2026-11-02T08:56:03.517434Z: v40: Fully traversed Auchan categories now save all returned products with an explicit incomplete\-coverage warning when displayed totals differ\. Retained category results receive the same warning before publication\.
- 2026-11-02T10:20:15.141033Z: v41: Restores Courses U unit prices and explicit pack descriptions for Courses U and Auchan products\.
- 2026-11-02T12:06:29.431695Z: v42: Auchan categories with changing product lists now retain observed offers and clearly report incomplete coverage\. Timed\-out store searches are retried before stopping an update\.
- 2026-11-02T12:26:50.553693Z: v43: Courses U now distinguishes current single\-item prices from former prices and multi\-buy offers, keeping promotional products in the catalogue with the correct shelf and unit prices\.
- 2026-11-02T13:23:47.887899Z: v44: Mon Marché refreshes now record explicitly removed categories without stopping the catalogue update, while continuing to collect current categories for the selected Paris delivery address\.
- 2026-11-02T14:44:19.956852Z: v45: Auchan marketplace listings now produce separate seller\-labelled offers with their own prices, without Paris\-store attribution\.
- 2026-11-02T14:50:19.287869Z: v46: Auchan products sold by Auchan itself now retain their collected store offers, while third\-party sellers remain separate marketplace offers\.
- 2026-11-09T05:06:29.284975Z: v47: Uses an alternate French connection for Carrefour to reduce interrupted updates, with the existing connection retained as a fallback\. Paris Auteuil store checks and product coverage remain unchanged\.
- 2026-11-09T06:37:33.915973Z: v48: Improves E\.Leclerc Convention access with a verified alternate connection and more time for postcode suggestions to load\. Existing store checks and category coverage requirements are preserved\.
- 2026-11-09T06:46:51.550591Z: v49: Handles delayed cookie prompts during E\.Leclerc store selection and retries unfinished postcode searches before selecting Convention\.
- 2026-11-09T06:55:14.122377Z: v50: Waits for the exact Convention catalogue data to load before collecting, avoiding failures caused by a slow menu link\.
[More history on the dataset page](https://www.jsonify.com/datasets/supermarket-products-in-paris-6bb96540e5f9#history)

## Recorded repairs

- 2026-11-02T03:32:29.338093Z: no change
- 2026-11-02T03:39:06.490363Z: temporary blocker
- 2026-11-09T02:02:34.022135Z: no change
- 2026-11-09T02:05:00.796561Z: repaired
- 2026-11-11T12:35:12.855348Z: no change
- 2026-11-11T12:36:57.350383Z: repaired

[Get the full dataset for free](https://www.jsonify.com/datasets/supermarket-products-in-paris-6bb96540e5f9?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
