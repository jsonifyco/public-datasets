# Lisbon Venue Accessibility

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Lisbon venue accessibility data with public\-source evidence about wheelchair entrances, step\-free access, toilets, parking and other facilities\. The published tables contain 298 rows in total, with 149 venue rows in each table\.

[Get the full dataset for free](https://www.jsonify.com/datasets/lisbon-venue-accessibility-14d9f76469c1?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 10
- Last published: 2026-11-11T12:59:22.049505Z

## The brief

> I need this data: Lisbon venue accessibility data with public\-source evidence about wheelchair entrances, step\-free access, toilets, parking and other facilities\. The published tables contain 298 rows in total, with 149 venue rows in each table\.

Summary from the public dataset description.

## Lisbon venue accessibility / venues

149 total rows · 50 sampled · Output revision 7
Published: 2026-11-11T12:59:22.049505Z · Producing pipeline version: 10

[CSV sample](outputs/9c92faad7d64/venues-bc318ecbb352/sample.csv) · [JSON sample](outputs/9c92faad7d64/venues-bc318ecbb352/sample.json) · [Schema](outputs/9c92faad7d64/venues-bc318ecbb352/schema.json)

| venue\_name | address | website | category | listing\_urls | area | wheelchair\_entrance | step\_free\_access |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MEO Arena | MEO Arena, Rossio dos Olivais 2\.13\.01, 1990\-231 Lisboa | [http://arena\.meo\.pt/](<http://arena.meo.pt/>) | Event &amp; concert venues | \["[https://www\.google\.com/maps/search/?api=1&amp;query=MEO%20Arena&amp;query\_place\_id=ChIJYzupcIUxGQ0RQi6E3FtfRhw](<https://www.google.com/maps/search/?api=1&amp;query=MEO%20Arena&amp;query_place_id=ChIJYzupcIUxGQ0RQi6E3FtfRhw>)", "[https://www\.openstreetmap\.org/way/821784762](<https://www.openstreetmap.org/way/821784762>)"\] | Parque das Nações / Web Summit area | true | unknown |
| Brazilian Concept Baixa Chiado | Brazilian Concept Baixa Chiado, R\. do Crucifixo 126 128, 1100\-185 Lisboa | [http://brazilianconcept\.pt/](<http://brazilianconcept.pt/>) | Restaurants &amp; cafés | \["[https://www\.google\.com/maps/search/?api=1&amp;query=Brazilian%20Concept%20Baixa%20Chiado&amp;query\_place\_id=ChIJBe6WcoY1GQ0RBYrn\_F0o\_xc](<https://www.google.com/maps/search/?api=1&amp;query=Brazilian%20Concept%20Baixa%20Chiado&amp;query_place_id=ChIJBe6WcoY1GQ0RBYrn_F0o_xc>)"\] | City centre | false | unknown |
| Casa Fernando Pessoa | Casa Fernando Pessoa, R\. Coelho da Rocha 16 18, 1250\-088 Lisboa | [http://casafernandopessoa\.pt/](<http://casafernandopessoa.pt/>) | Museums &amp; attractions | \["[https://www\.google\.com/maps/search/?api=1&amp;query=Casa%20Fernando%20Pessoa&amp;query\_place\_id=ChIJ7wPpVGEzGQ0Rpt1XNNNvVrk](<https://www.google.com/maps/search/?api=1&amp;query=Casa%20Fernando%20Pessoa&amp;query_place_id=ChIJ7wPpVGEzGQ0Rpt1XNNNvVrk>)"\] | City centre | true | true |
| Dear Breakfast | Dear Breakfast, Calçada de São Francisco 35, 1200\-201 Lisboa | [http://dearbreakfast\.com/](<http://dearbreakfast.com/>) | Restaurants &amp; cafés | \["[https://www\.google\.com/maps/search/?api=1&amp;query=Dear%20Breakfast&amp;query\_place\_id=ChIJbfjS9yE1GQ0RYVAg3QgzcmI](<https://www.google.com/maps/search/?api=1&amp;query=Dear%20Breakfast&amp;query_place_id=ChIJbfjS9yE1GQ0RYVAg3QgzcmI>)", "[https://www\.openstreetmap\.org/node/6052593886](<https://www.openstreetmap.org/node/6052593886>)"\] | City centre | unknown | unknown |
| Dote Parque das Nações | Dote Parque das Nações, Av\. Dom João II 43e, 1990\-083 Lisboa | [http://dote\.pt/](<http://dote.pt/>) | Restaurants &amp; cafés | \["[https://www\.google\.com/maps/search/?api=1&amp;query=Dote%20Parque%20das%20Na%C3%A7%C3%B5es&amp;query\_place\_id=ChIJOZ4WNN0xGQ0RRqH3VIm6J30](<https://www.google.com/maps/search/?api=1&amp;query=Dote%20Parque%20das%20Na%C3%A7%C3%B5es&amp;query_place_id=ChIJOZ4WNN0xGQ0RRqH3VIm6J30>)"\] | Parque das Nações / Web Summit area | true | unknown |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| venue\_name | text |
| address | text |
| website | text |
| category | text |
| listing\_urls | jsonb |
| area | text |
| wheelchair\_entrance | text |
| step\_free\_access | text |
| accessible\_toilet | text |
| accessible\_seating | text |
| accessible\_parking | text |
| hearing\_loop | text |
| accessibility\_notes | jsonb |
| latitude | double precision |
| longitude | double precision |
| has\_conflict | boolean |
| conflicts | jsonb |
| all\_observations | jsonb |
| attribute\_sources | jsonb |
| source\_checks | jsonb |
| web\_check\_note | text |
| collected\_at | text |
| excluded\_unverified\_evidence\_count | integer |
| source\_ids | jsonb |
| possible\_duplicate\_ids | jsonb |
| venue\_id | text |

## Accessify Lisbon venue accessibility / venues

149 total rows · 50 sampled · Output revision 2
Published: 2026-11-11T12:49:28.756042Z · Producing pipeline version: Unknown

[CSV sample](outputs/e604aa2883c6/venues-bc318ecbb352/sample.csv) · [JSON sample](outputs/e604aa2883c6/venues-bc318ecbb352/sample.json) · [Schema](outputs/e604aa2883c6/venues-bc318ecbb352/schema.json)

| venue\_name | address | website | listing\_urls | category | area | accessibility\_notes | wheelchair\_entrance |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Cinemateca Portuguesa \- Museu do Cinema | Cinemateca Portuguesa \- Museu do Cinema, R\. Barata Salgueiro 39, 1269\-059 Lisboa | [https://www\.cinemateca\.pt/Programacao\.aspx](<https://www.cinemateca.pt/Programacao.aspx>) | \["[https://www\.google\.com/maps/search/?api=1&amp;query=Cinemateca%20Portuguesa%20\-%20Museu%20do%20Cinema&amp;query\_place\_id=ChIJf8OGrnkzGQ0RxTEqUE7P5WA](<https://www.google.com/maps/search/?api=1&amp;query=Cinemateca%20Portuguesa%20-%20Museu%20do%20Cinema&amp;query_place_id=ChIJf8OGrnkzGQ0RxTEqUE7P5WA>)"\] | Museums &amp; attractions | City centre | \[\] | true |
| Marvel Art Wall | Marvel Art Wall, Av\. Dom João II 1, 1990\-083 Lisboa | None | \["[https://www\.google\.com/maps/search/?api=1&amp;query=Marvel%20Art%20Wall&amp;query\_place\_id=ChIJtTrLpYsxGQ0RVdOjFbnw\-nc](<https://www.google.com/maps/search/?api=1&amp;query=Marvel%20Art%20Wall&amp;query_place_id=ChIJtTrLpYsxGQ0RVdOjFbnw-nc>)"\] | Museums &amp; attractions | Parque das Nações / Web Summit area | \[\] | true |
| Dear Breakfast | Dear Breakfast, Calçada de São Francisco 35, 1200\-201 Lisboa | [http://dearbreakfast\.com/](<http://dearbreakfast.com/>) | \["[https://www\.google\.com/maps/search/?api=1&amp;query=Dear%20Breakfast&amp;query\_place\_id=ChIJbfjS9yE1GQ0RYVAg3QgzcmI](<https://www.google.com/maps/search/?api=1&amp;query=Dear%20Breakfast&amp;query_place_id=ChIJbfjS9yE1GQ0RYVAg3QgzcmI>)", "[https://www\.openstreetmap\.org/node/6052593886](<https://www.openstreetmap.org/node/6052593886>)"\] | Restaurants &amp; cafés | City centre | \[\] | unknown |
| Tayybeh | Tayybeh, Estr\. Moscavide 62A, 1800\-279 Lisboa | [https://www\.tayybeh\.pt/](<https://www.tayybeh.pt/>) | \["[https://www\.google\.com/maps/search/?api=1&amp;query=Tayybeh&amp;query\_place\_id=ChIJy80eBpQxGQ0RrIXstjKHrBE](<https://www.google.com/maps/search/?api=1&amp;query=Tayybeh&amp;query_place_id=ChIJy80eBpQxGQ0RrIXstjKHrBE>)"\] | Restaurants &amp; cafés | Parque das Nações / Web Summit area | \[\] | true |
| Tivoli | Tivoli, Av\. da Liberdade 182 188, 1250\-146 Lisboa | [https://www\.teatrotivolibbva\.pt/](<https://www.teatrotivolibbva.pt/>) | \["[https://www\.google\.com/maps/search/?api=1&amp;query=Tivoli&amp;query\_place\_id=ChIJI\_JjfoIzGQ0R2j0xI0P11XM](<https://www.google.com/maps/search/?api=1&amp;query=Tivoli&amp;query_place_id=ChIJI_JjfoIzGQ0R2j0xI0P11XM>)", "[https://www\.openstreetmap\.org/way/98544531](<https://www.openstreetmap.org/way/98544531>)"\] | Event &amp; concert venues | City centre | \["Venue website: O acesso deve ser feito pela entrada correspondente à porta lateral do teatro, ao lado da porta principal\. \([https://www\.teatrotivolibbva\.pt/en/plan\-visit/\#content](<https://www.teatrotivolibbva.pt/en/plan-visit/#content>)\)", "Venue website: O Tivoli BBVA dispõe de uma rampa de acesso e uma rampa elevatória\. \([https://www\.teatrotivolibbva\.pt/en/plan\-visit/\#content](<https://www.teatrotivolibbva.pt/en/plan-visit/#content>)\)", "Venue website: Dispomos de um elevador para acesso ao piso do Bar, para pessoas com mobilidade condicionada\. \([https://www\.teatrotivolibbva\.pt/en/plan\-visit/\#content](<https://www.teatrotivolibbva.pt/en/plan-visit/#content>)\)", "Venue website: Requires support from the front office team\. \([https://www\.teatrotivolibbva\.pt/en/plan\-visit/\#content](<https://www.teatrotivolibbva.pt/en/plan-visit/#content>)\)"\] | true |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| venue\_name | text |
| address | text |
| website | text |
| listing\_urls | jsonb |
| category | text |
| area | text |
| accessibility\_notes | jsonb |
| wheelchair\_entrance | text |
| step\_free\_access | text |
| accessible\_toilet | text |
| accessible\_seating | text |
| accessible\_parking | text |
| hearing\_loop | text |
| has\_conflict | boolean |
| latitude | double precision |
| longitude | double precision |
| collected\_at | text |
| web\_check\_note | text |
| conflicts | jsonb |
| all\_observations | jsonb |
| attribute\_sources | jsonb |
| source\_checks | jsonb |
| excluded\_unverified\_evidence\_count | integer |
| source\_ids | jsonb |
| possible\_duplicate\_ids | jsonb |
| venue\_id | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["base#95;venues"]
  n1["enriched#95;venues"]
  n2["search#95;plan"]
  n3["discover"]
  n4["deduplicate"]
  n5["official#95;evidence"]
  n6["reconcile"]
  n7["fill#95;accessibility#95;gaps"]
  n8["clean#95;listing"]
  n9["venues"]
  n2 --> n3
  n3 --> n4
  n4 --> n5
  n5 --> n6
  n6 --> n7
  n7 --> n8
  n8 --> n9
  n0 --> n2
  n1 --> n2
  n1 --> n5
  n0 --> n6
```

- **base\_venues**: Saved Lisbon venues to enrich and clean without rediscovering listings
- **enriched\_venues**: Optional saved venue evidence for reconciliation without recollecting sources
- **search\_plan**: Plan bounded public Maps searches across central Lisbon and Parque das Nações, plus an OpenStreetMap wheelchair\-tag query\.
- **discover**: Read public Google Maps accessibility groups and OpenStreetMap wheelchair tags, retaining exact place identities and source links\.
- **deduplicate**: Merge only stable place identities or exact\-name matches corroborated by address or website and coordinates, then balance the capped sample across categories and areas\.
- **official\_evidence**: Search each venue's own accessibility pages and official tourism listings, read the matching public pages, and retain only statements backed by quotations in the retrieved text\.
- **reconcile**: Keep explicit true, false and unknown values, attach all attribute evidence, and flag conflicting or scope\-different source statements without choosing a winner\.
- **fill\_accessibility\_gaps**: Check missing venue facilities against public Maps, OSM, official and booking pages; retain exact quotations and branch\-specific source identity\.
- **clean\_listing**: Reconcile new source evidence, preserve conflicts, label The Coffee branches by address and remove venues with no confirmed accessibility attributes\.
- **venues**: Distinct Lisbon venues with accessibility evidence, unknowns, conflicts and collection time\.

## Version history

- 2026-11-10T18:33:13.453832Z: v1: Adds a private one\-off Lisbon venue accessibility sample with per\-attribute evidence, explicit unknowns, source conflict flags and coverage counts\.
- 2026-11-10T18:58:16.992080Z: v2: Corrected the Web Summit\-area venue search so the collection can continue from saved results\.
- 2026-11-10T22:49:33.542369Z: v3: Merged corroborated property and translated\-name matches and flagged unresolved nearby listings\.
- 2026-11-10T22:55:04.450617Z: v4: Corrected MEO Arena’s seating conflict and flagged an additional nearby hostel identity for checking\.
- 2026-11-10T23:00:51.395430Z: v5: Merged MNAC’s two address listings and removed unsupported overall\-accessibility inferences from wheelchair\-loan information\.
- 2026-11-10T23:06:05.587869Z: v6: Corrected Sala Tejo to Event &amp; concert venues using the operator’s description\.
- 2026-11-11T11:31:07.115830Z: v7: Checks missing accessibility facilities against public sources, removes venues with no confirmed attributes, and distinguishes The Coffee branches by address\.
- 2026-11-11T11:52:16.471298Z: v8: Stops further accessibility enrichment at the requested 12:45 Lisbon cutoff and preserves completed evidence for the cleaned listing\.
- 2026-11-11T12:48:56.028589Z: v9: Excluded grab\-rail\-only and ambiguous parking descriptions from confirmed facility counts, retaining them as notes\. Clarified Capitólio’s main\-entrance restriction separately from general entrance access\.
- 2026-11-11T12:59:05.170293Z: v10: Corrected Trindade and Tivoli accessible seating to true, preserving capacity restrictions as notes\. The listing now explains that only three hotels are represented\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/lisbon-venue-accessibility-14d9f76469c1?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
