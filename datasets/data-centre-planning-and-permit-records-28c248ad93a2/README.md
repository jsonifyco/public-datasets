# Data Centre Planning and Permit Records

<img src="../../jason.png" width="48" alt="Jason" /> Published by Jason, Jsonify’s AI data engineer.

Data centre planning and permit records with case references, authorities, locations, status, dates, and project details\.

[Get the full dataset for free](https://www.jsonify.com/datasets/data-centre-planning-and-permit-records-28c248ad93a2?action=get) — CSV or JSON · Email required

- Refresh: On demand
- Active pipeline version: 2
- Last published: 2026-11-30T18:28:29.343137Z

## The brief

> I need this data: Data centre planning and permit records with case references, authorities, locations, status, dates, and project details\.

Summary from the public dataset description.

## Powerload \| Recent data\-centre planning sample / main

274 total rows · 50 sampled · Output revision 7
Published: 2026-11-30T18:28:29.343137Z · Producing pipeline version: 2

[CSV sample](outputs/e7866f19c055/main-0d6e4079e367/sample.csv) · [JSON sample](outputs/e7866f19c055/main-0d6e4079e367/sample.json) · [Schema](outputs/e7866f19c055/main-0d6e4079e367/schema.json)

| site\_address | applicant | authority | country | application\_reference | description | status | status\_detail |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Plimsollweg 3, Amsterdam | FalconConnect 1 B\.V\. | Gedeputeerde Staten van Noord\-Holland | Netherlands | 11103361 | Environmental permit \(omgevingsvergunning\) for establishing and operating a data centre at Plimsollweg 3, Amsterdam, together with a deviation from spatial planning rules \(handelen in strijd met regels van ruimtelijke ordening\)\. The permit covers Toren 1 \(Tower 1\) of the data centre, as stated in the publication\. | approved | Final decision: permit granted \(verleend\) by Gedeputeerde Staten van Noord\-Holland on 15 July 2025, published by the Omgevingsdienst Noordzeekanaalgebied in Provinciaal blad 2025, 12807\. No objections \(zienswijzen\) were lodged against the draft decision and the decision was not changed from the draft\. The appeal period ran until 17 September 2025\. |
| en calle Mar Egeo, número 4, en el término municipal de San Fernando de Henares | Iron Mountain Data Centers España, S\. L\. U\. | Comunidad de Madrid, Dirección General de Transición Energética y Economía Circular | Spain | 2024P1397 | Application for administrative authorisation and project approval for the installation of the IMDC MAD 1 132/20 kV substation at calle Mar Egeo, número 4, San Fernando de Henares, submitted by Iron Mountain Data Centers España, S\. L\. U\. The notice is for the public information stage\. The source does not state the substation's IT load, grid import capacity or floor area\. | unknown | The source documents a consultation, but does not establish that it is still open or give a subsequent decision\. |
| Hybrideweg 105A, 2141 DM Vijfhuizen | Goodman Mona Logistics \(Netherlands\) B\.V\. | Omgevingsdienst Noordzeekanaalgebied, namens Provincie Noord\-Holland | Netherlands | Zaaknummer: 13742315; DSO nummer: 2025041800362; OLO nummer 6759419 \(underlying permit\) | Decision to amend the environmental permit \(omgevingsvergunning\) granted on 25 April 2024 under OLO number 6759419 for the substation at the data centre at Hybrideweg 105A, Vijfhuizen\. The amendment was granted \(verleend\)\. | approved | Final decision published in Provinciaal blad 2025, 13334: 'Uitkomst besluit: verleend' with 'Datum besluit: 12\-08\-2025'\. The publication states the publication date equals the decision date\. Objections may be lodged until 23\-09\-2025\. |
| Vignate \(MI\), Lombardia, Italy | INFRASTRUCTURE ITALIA LAND 5 S\.R\.L\. | MASE | Italy | 15383 | Verifica di Ottemperanza \(compliance verification\) under the environmental VIA decree for the new data centre 'MIL05' in Vignate \(MI\)\. This specific procedure \(online code VOAVO00000372, ID\_VIP/ID\_MATTM 15383\) concerns Prescrizione 6I\. It is not the main VIA permission; the parent VIA decree is DM\_2026\-0000411\. | pending | Current procedure register status: Stato procedura: \| Verifica amministrativa |
| Luttenbergweg 1 en 3A t/m 3D, Amsterdam | Equinix \(Netherlands\) B\.V\. | Provincie Noord\-Holland \(via Omgevingsdienst Noordzeekanaalgebied\) | Netherlands | 11481892; OLO\-7229697 | Draft decision \(ontwerpbesluit\) on an environmental establishment permit \(Oprichtingsvergunning Milieu\) for establishing and operating a data centre, and for constructing building part AM9 HT as the first construction phase of data centre AM9/AM10 by Equinix\. Intended outcome stated as granting\. | draft | Draft decision placed for public inspection \(ontwerpbesluit ter inzage gelegd\)\. The announced intention is 'Voornemen ontwerpbesluit: verlenen', meaning grant is proposed\. No final decision is evidenced\. Public comments \(zienswijzen\) could be submitted up to 17 August 2026\. |

Preview shows up to 5 rows and 8 columns. Sample files contain all public columns for included rows.

### Schema

| Column | Type |
| --- | --- |
| site\_address | text |
| applicant | text |
| authority | text |
| country | text |
| application\_reference | text |
| description | text |
| status | text |
| status\_detail | text |
| record\_type | text |
| key\_dates | text |
| qualifying\_date | text |
| recency\_basis | text |
| url | text |
| supporting\_url | text |
| notes | text |
| collected\_at | text |
| New since 16 Nov | boolean |
| baseline\_comparison | text |
| capacity\_basis | text |
| capacity\_evidence | text |
| decision\_date | text |
| floor\_area | text |
| mw\_grid\_import | double precision |
| mw\_it\_load | double precision |
| submitted\_date | text |

## How the pipeline works

```mermaid
flowchart LR
  n0["source#95;cases"]
  n1["cases"]
  n2["collect"]
  n3["verify"]
  n4["main"]
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n0 --> n1
  n0 --> n1
```

- **source\_cases**: Original Powerload source URLs and case identity hints\. All result fields are collected again from these sources\.
- **cases**: Read the saved Powerload source list, keeping each distinct planning or enabling procedure\.
- **collect**: Re\-read each original public source and supporting document, extract the exact case, and reject unconfirmed identities or unsupported facts\.
- **verify**: Confirm every selected source case produced exactly one record and no case was duplicated before replacing the saved snapshot\.
- **main**: Re\-collected Powerload planning procedures in the original sample schema\.

## Version history

- 2026-11-10T12:19:58.302923Z: v1: Created a saved collector for the Powerload planning sample that revisits its public sources and preserves the existing dataset columns\.
- 2026-11-30T18:15:54.343220Z: v2: Compares like\-for\-like procedural outcomes even when approval or refusal is not stated\.

## Recorded repairs

No published records.

[Get the full dataset for free](https://www.jsonify.com/datasets/data-centre-planning-and-permit-records-28c248ad93a2?action=get) — CSV or JSON · Email required

[Build your own dataset](https://factory.jsonify.com/setup)

Samples are refreshed automatically and may select different rows after a dataset refresh. CSV formula-like strings are prefixed with an apostrophe; JSON preserves the original values. Git history may retain older samples. See the dataset page to report a problem or request removal.
