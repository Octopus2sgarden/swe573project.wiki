# Craft Ontology

This page defines the controlled vocabularies used to describe crafts on the platform: **categories**, **materials**, **techniques**, **tools**, **colors**, **regions** and **periods** ([#52](https://github.com/Octopus2sgarden/swe573project/issues/52)). It covers FR-4.1 – FR-4.4 and supports search and filtering (FR-6.2, FR-6.4).

> Updated after the [[Craft Research Ebru]], which showed that history and region were missing.

**Status:** Draft — 12 October 2026, tools added 22 October 2026 (see [[Database Schema]])

## Why an Ontology?

The customer asked for an informative platform that explains *what makes a craft that craft* (for example, what distinguishes Kütahya çinisi from other çini) and mentioned the use of ontologies ([[Requirements Elicitation]]). Users also find it hard to describe crafts in free text (FR-3.13). A controlled vocabulary solves three problems:

1. **Consistency:** everyone uses the same term ("Kilim", not "kilim rug", "flat rug" and "kilim carpet").
2. **Search:** searching a broad term also finds narrower ones (searching "Çini" also returns "Kütahya çinisi", FR-6.4).
3. **Guidance:** users pick from a list instead of inventing words, which makes adding a craft faster (NFR-3.3).

## Design Decisions

| Decision | Choice | Reason |
|---|---|---|
| Model | Seven vocabularies (category, material, technique, tool, color, region, period), each a list of **terms** | Each answers a different question: *what is it*, *what is it made of*, *how is it made*, *with what is it made*, *what does it look like*, *where does it come from*, *when did it emerge* |
| Structure | **Tree** (each term has at most one parent) for category, material, technique, tool, region and period; **flat list** for color | Trees are easy to show in a picker and to query; multiple parents add complexity without clear benefit for this project |
| Standard | Follows the idea of **SKOS** (Simple Knowledge Organization System): preferred label, alternative labels, broader/narrower terms, definition | A recognized W3C standard for vocabularies; keeps the design explainable and exportable later |
| Labels | English preferred label plus optional **local name** (e.g. *çini*, *oya*, *telkari*) and alternative labels | The platform is in English, but local names are part of a craft's identity and users search for them |
| Specific crafts | Regional craft types (e.g. *Kütahya çinisi*, *Uşak halısı*) are the **deepest level** of the category tree; an individual craft entry (a specific plate, a specific rug) belongs to them | Matches the customer's example "Ceramics → Çini → Kütahya çinisi" |
| Wikidata | Optional `wikidata_id` on each term (e.g. `Q…`); left empty in the seed (V4) and filled in later only after checking against Wikidata, never guessed | Answers FR-4.4 and open question 4 in [[Requirements]]; the platform does not depend on Wikidata being online |
| Who adds terms | Terms are seeded from this page (V4). **Logged-in users can also add a term directly**, without approval, when the one they need is missing (decision 28 Nov 2026, #55). Safeguards: no duplicates (the slug is made from the label, so *Ebru* and *EBRU* are the same term), the parent must be in the same vocabulary, color codes only on colors and years only on periods, and the user who added a term is stored (`created_by`) so an administrator can remove wrong terms | Seed lists can never cover every craft (e.g. *ox gall* for Ebru was missing); a term added once can then be picked, filtered and compared by everyone. The safeguards keep the inconsistency risk of free user-created terms small |
| Rules | A craft has **at least one category** (FR-3.3); materials, techniques and colors are optional (FR-3.6 – FR-3.9) | Follows the requirements |
| History and region | A craft's **history** is a free-text field of its own (separate from *cultural relevance*); its **period** and **regions** are selected from the vocabularies below so they can be searched and compared. A region is linked with a **role**: *origin*, *practiced* or *spread* | The Ebru research showed that "where it comes from" and "when" were hidden inside the story text |
| Region vs. location | A **region** (Anatolia, Central Asia) is where a craft is a tradition and is chosen from a list. A **location** (#39) is a point on the map where a user saw, bought or learned the craft | A tradition rarely has a single point of origin; the map still needs exact places |
| Free text stays | Fields like *history*, *production technique* (steps), *dye/paint making* and *distinctive features* stay as free text next to the selected terms | Terms are for search and comparison; the story of how something is made needs words |

## Data Model

All seven vocabularies share one structure, so they are stored in **one table** with a `vocabulary` column. Crafts link to terms through one join table.

```mermaid
erDiagram
    CRAFT ||--o{ CRAFT_TERM : "is described by"
    ONTOLOGY_TERM ||--o{ CRAFT_TERM : "describes"
    ONTOLOGY_TERM |o--o{ ONTOLOGY_TERM : "parent of"

    ONTOLOGY_TERM {
        bigint id PK
        varchar vocabulary "CATEGORY, MATERIAL, TECHNIQUE, TOOL, COLOR, REGION, PERIOD"
        varchar slug UK "e.g. kutahya-cinisi"
        varchar label "preferred label (English)"
        varchar local_name "e.g. Kütahya çinisi"
        text alt_labels "other names, for search"
        text definition
        bigint parent_id FK "null for top-level terms"
        varchar wikidata_id "optional, e.g. Q..."
        varchar color_hex "only for COLOR terms"
        int year_from "only for PERIOD terms"
        int year_to "only for PERIOD terms"
        int sort_order
        bigint created_by FK "user who added the term; null for seeded terms"
    }
    CRAFT_TERM {
        bigint craft_id FK
        bigint term_id FK
        varchar role "only for REGION: ORIGIN, PRACTICED, SPREAD"
    }
```

- **Broader-term search (FR-6.4):** a recursive SQL query (`WITH RECURSIVE`) collects a term and all its descendants, then finds crafts linked to any of them.
- **Validation:** the backend checks that a term linked as a category really belongs to the `CATEGORY` vocabulary, and that a term's parent belongs to the same vocabulary.
- **API (#55):** `GET /api/categories`, `/api/materials`, `/api/techniques`, `/api/tools`, `/api/colors`, `/api/regions`, `/api/periods` — each returns its vocabulary as a tree (narrower terms in `children`; colors have no parents, so they come back as a flat list). `POST /api/terms` adds a term for the logged-in user: **201** with the new term, **409** with `existingId` if it already exists, **400** if a rule is broken.

> This replaces the separate *CraftType* entity listed in #21: a craft type is simply a category term.

## 1. Categories — *What is it?*

Three levels: **domain → craft form → regional or specific type**. The third level grows as crafts are added; the examples below show the pattern.

| Domain | Craft forms (level 2) | Regional / specific types (level 3, examples) |
|---|---|---|
| **Ceramics** | Pottery · Çini (glazed tiles and ware) · Terracotta | Çini → Kütahya çinisi, İznik çinisi · Pottery → Avanos pottery |
| **Textiles** | Carpets and rugs · Kilim (flat-woven rugs) · Woven cloth and scarves · Embroidery · Needle lace (*oya*) · Felt (*keçe*) · Knitting · Printed textiles | Carpets → Uşak halısı, Hereke halısı · Printed textiles → Tokat yazması |
| **Woodwork** | Wood carving · Inlay (*kakma*) · Interlocking joinery (*kündekari*) · Woodturning | Inlay → Mother-of-pearl inlay (*sedef kakma*) |
| **Metalwork** | Copperware · Silver filigree (*telkari*) · Blacksmithing · Engraved metal | Filigree → Mardin telkarisi |
| **Jewelry and Beadwork** | Beadwork · Stone jewelry | Stone jewelry → Oltu stone jewelry |
| **Glass** | Glassblowing · Glass beads | Glass beads → Evil eye bead (*nazar boncuğu*) |
| **Basketry and Plant Fiber** | Basket weaving · Mat weaving (*hasır*) | |
| **Leatherwork** | Leather goods · Traditional footwear · Saddlery | |
| **Paper and Book Arts** | Paper marbling (*ebru*) · Calligraphy (*hat*) · Illumination (*tezhip*) · Miniature painting | |
| **Stonework** | Stone carving | |
| **Musical Instruments** | String instruments · Wind instruments · Percussion instruments | String instruments → Bağlama |

## 2. Materials — *What is it made of?*

| Group | Materials |
|---|---|
| **Plant fibers** | Cotton · Linen (flax) · Hemp · Jute · Reed and rush · Willow · Bamboo |
| **Animal fibers** | Sheep wool · Goat hair (incl. mohair) · Silk · Camel hair |
| **Other animal materials** | Leather · Bone · Horn · Mother-of-pearl |
| **Wood** | Walnut · Boxwood · Oak · Pine · Cedar · Mulberry |
| **Clay and ceramic materials** | Earthenware clay · Kaolin · Quartz (frit) · Glaze |
| **Metals** | Copper · Silver · Gold · Brass · Iron · Tin |
| **Stone and minerals** | Marble · Oltu stone · Glass |
| **Dyes and pigments** | Natural plant dyes (Madder, Indigo, Weld, Walnut husk, Pomegranate rind) · Mineral pigments (Cobalt oxide, Iron oxide) · Synthetic dyes |
| **Paper and finishing** | Paper · Gold leaf · Ink |

Dyes are materials (they answer *what was used*); **how** a dye is prepared and applied is a technique (below) plus the free-text *dye/paint making* field (FR-3.8).

## 3. Techniques — *How is it made?*

| Group | Techniques |
|---|---|
| **Ceramic forming** | Wheel throwing · Hand building (coiling, pinching, slab building) · Moulding |
| **Ceramic decoration and firing** | Underglaze painting · Glazing · Kiln firing |
| **Fiber preparation** | Carding · Hand spinning (spindle) |
| **Weaving** | Knotted pile (symmetric knot, asymmetric knot) · Slit tapestry (kilim) · Plain weave · Twill weave |
| **Needlework** | Embroidery · Needle lace (*oya*) · Crochet · Knitting |
| **Felting** | Wet felting |
| **Dyeing and printing** | Natural dyeing · Mordanting · Resist dyeing · Block printing |
| **Woodworking** | Carving · Inlay · Turning · Interlocking joinery |
| **Metalworking** | Forging · Casting · Hammering and raising · Filigree · Engraving · Repoussé · Tinning |
| **Basketry** | Coiling · Plaiting · Twining |
| **Paper and book arts** | Marbling · Gilding · Calligraphy |

## 3b. Tools — *With what is it made?*

Tools are added because the *Add a craft* mockup asks for them: they are often what makes a technique recognizable (a horsehair brush for ebru, a spindle for hand spinning).

| Group | Tools |
|---|---|
| **Ceramics** | Potter's wheel · Kiln · Brush |
| **Textiles** | Loom (horizontal, vertical) · Spindle · Carding comb · Embroidery needle · Crochet hook |
| **Woodwork and metalwork** | Chisel · Lathe · Hammer · Anvil · Burin (engraving tool) |
| **Paper and book arts** | Marbling trough · Horsehair brush · Awl · Reed pen (*kalem*) |

## 4. Colors — *What does it look like?*

A short flat list, so color filtering (FR-6.2) works across crafts. Each term has a display color (`color_hex`). Detailed color descriptions ("deep cobalt blue with turquoise accents") stay in the craft's free-text field.

Red · Orange · Yellow · Green · Blue · Turquoise · Purple · Pink · Brown · Black · White · Grey · Gold · Silver · Natural / undyed

## 5. Regions — *Where does it come from?*

A tree of geographic and cultural regions. Countries and provinces are added only where crafts need them. Turkey uses its seven geographic regions, so a province such as Kütahya sits under *Aegean*.

| Continent | Regions (level 2) | Sub-regions (level 3 – 4, examples) |
|---|---|---|
| **Asia** | Central Asia · East Asia · South Asia · Southeast Asia · **Western Asia** | Central Asia → Turkestan · Western Asia → Anatolia → Aegean → Kütahya · Western Asia → Anatolia → Marmara → İznik · Western Asia → Iran · Western Asia → Caucasus · Western Asia → Levant · Western Asia → Arabian Peninsula |
| **Europe** | Balkans · Eastern Europe · Western Europe · Northern Europe · Southern Europe | Balkans → Thrace |
| **Africa** | North Africa · West Africa · East Africa · Central Africa · Southern Africa | |
| **Americas** | North America · Central America · Caribbean · South America | South America → Andes |
| **Oceania** | Australia · Melanesia · Micronesia · Polynesia | |

Anatolia's seven regions: Marmara · Aegean · Mediterranean · Central Anatolia · Black Sea · Eastern Anatolia · Southeastern Anatolia.

**Roles** on the craft–region link:

| Role | Meaning | Example |
|---|---|---|
| Origin | Where the craft is believed to have started | Ebru → Central Asia → Turkestan |
| Practiced | Where it is a living tradition | Ebru → Anatolia · Kütahya çinisi → Kütahya |
| Spread | Where it was carried and adapted | Ebru → Western Europe |

Searching a broad region includes narrower ones, as with categories: filtering by *Anatolia* also finds crafts linked to *Aegean* or *Kütahya*.

## 6. Periods — *When did it emerge?*

A small tree of historical periods with year ranges, so crafts can be filtered and compared by age. General periods are always available; regional periods are added under them when crafts need them.

| General period | Years (approx.) | Regional periods (examples) |
|---|---|---|
| **Prehistoric** | before 3000 BCE | Neolithic Anatolia |
| **Ancient** | 3000 BCE – 500 CE | Hittite · Phrygian · Roman |
| **Medieval** | 500 – 1500 | Byzantine · Seljuk (11th – 13th c.) · Timurid |
| **Early modern** | 1500 – 1800 | Ottoman classical period · Safavid |
| **Modern** | 1800 – 1950 | Late Ottoman · Early Republic |
| **Contemporary** | after 1950 | |

The *history* text tells the story; the **period** term makes it searchable. If the origin date is uncertain (as for Ebru: 15th – 16th c.), the craft can be linked to more than one period.

## Example: Describing a Kütahya Çini Plate

| Field | Value |
|---|---|
| Category | Ceramics → Çini → **Kütahya çinisi** |
| Materials | Quartz (frit) · Kaolin · Glaze · Cobalt oxide |
| Techniques | Wheel throwing · Underglaze painting · Glazing · Kiln firing |
| Colors | Blue · Turquoise · White · Red |
| Regions | Anatolia → Aegean → **Kütahya** (practiced) |
| Period | Early modern · Modern |
| Free text | History, cultural relevance, distinctive features (what differs from İznik çini), production steps, how the pigments are prepared |

A search for **Ceramics** or **Çini** finds this plate, and so does filtering by **Anatolia**; filtering by **Cobalt oxide** or **Underglaze painting** finds it together with similar crafts from other regions, which supports comparison (#62).

## Implementation

| Step | Issue |
|---|---|
| Add `ontology_term` and `craft_term` (with the region role) to the ER diagram ([[Database Schema]]) | [#21](https://github.com/Octopus2sgarden/swe573project/issues/21) |
| Create the entities and the Flyway migration | [#31](https://github.com/Octopus2sgarden/swe573project/issues/31) |
| Seed the terms on this page (V4), add the read and create API endpoints (V5 adds `created_by`) | [#55](https://github.com/Octopus2sgarden/swe573project/issues/55) |
| Term pickers on the craft form, with "+ add new term" | [#36](https://github.com/Octopus2sgarden/swe573project/issues/36) |
| Use the hierarchy in search and filters | [#43](https://github.com/Octopus2sgarden/swe573project/issues/43) |

## Open Points

- Confirm with the customer that a tree of categories plus material, technique and color lists matches their idea of an "ontology" (open question 4 in [[Requirements]]).
- Confirm that a region list (where a craft is a tradition) is wanted in addition to map locations, and how detailed it should be.
- Fill in Wikidata IDs for the seeded terms (needs a new migration; V4 is applied and cannot be changed).
- Add an administrator view to remove or merge wrong user-added terms.
