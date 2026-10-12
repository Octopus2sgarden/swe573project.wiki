# Craft Research: Ebru (Turkish Paper Marbling)

As requested by the customer, we researched one real craft and tried to describe it with our current data model ([[Craft Ontology]], #31). The goal is to find the attributes the model is missing — for example the **kind** (variant) of a craft — before the database schema is finalized (#21).

**Date:** 12 October 2026 · **Craft:** Ebru · **Related issues:** #21, #31, #52

## 1. Research Summary

**What it is.** Ebru is the art of creating colored patterns on the surface of thickened water and transferring them onto paper. The name is linked to the Persian word for *cloud* (*ebr*). It was inscribed on UNESCO's Representative List of the Intangible Cultural Heritage of Humanity in **2014** as "Ebru, Turkish art of marbling". [1][2]

**History.** There is no exact starting date. The oldest surviving ebru papers are estimated to date from the 15th – 16th centuries. The art is believed to have started in Turkestan and to have reached Anatolia through Iran. [2] European travelers took ebru papers from Istanbul in the late 16th century; the art spread to Germany, France, Italy, then England and America, where it was known as "Turkish paper" or "Turkish marbled paper". [3]

**Materials.** [2][3]
- **Size (*kitre*):** gum tragacanth from the *geven* plant, added to water (about 1%) so colors float. Alternatives used in the past: salep, quince seed, flaxseed.
- **Ox gall (*öd*):** added to each color so it spreads on the surface and the colors stay separate. Alternatives: other animal galls.
- **Natural pigments:** earth and plant based, insoluble in water, oil-free. Indigo (blue), *lök* and *gülbahar* earth (red), orpiment / *zırnık* (yellow), soot (black), Çamlıca earth (brown), lead white (white). Oil paint is not considered real ebru.
- **Paper**, and **gum arabic** for the written variant.

**Tools.** [2] A shallow **trough** (*tekne*, about 6 cm deep; historically pitch-coated pine, today metal), **brushes** of horsehair tied to a rose branch, an **awl / needle or single horsehair** for drawing, a **comb** of fine needles, a **grinding stone and marble slab** (*destesenk*) for pigments, and a **burnisher** (*mühre*) for smoothing the dried sheet.

**Process.** [3] (1) Grind the pigments with a little water. (2) Add ox gall to each color. (3) Prepare the trough of water thickened with kitre. (4) Sprinkle the colors with the brushes. (5) Shape the pattern with a needle or comb, depending on the kind. (6) Lay the paper on the surface briefly and lift it. (7) Dry it flat in the shade.

**Kinds (variants).** [2][3] Ebru is not one thing; it has well-known kinds, each defined by how the colors are shaped:

| Kind | How it is made | Origin / inventor |
|---|---|---|
| Battal (*tarz-ı kadim*) | Colors are sprinkled and left as they form | Oldest kind |
| Gelgit / Tarama | A needle is drawn in regular strokes back and forth | — |
| Taraklı | A comb is pulled across the surface | — |
| Şal | Irregular, roughly circular needle movements, like a shawl pattern | — |
| Bülbül yuvası | Spirals from the edge to the center, like nests | — |
| Somaki | Looks like veins of marble | — |
| Hatip | Drops on a light base shaped into hearts, wheels, stars | Hatip Mehmed Efendi (d. 1773) |
| Çiçekli (Necmeddin) | Flower motifs: tulip, carnation, poppy; daisy added later | Necmeddin Okyay (d. 1976); daisy by Mustafa Düzgünman |
| Kumlu | Sand-like dots, used as borders | — |
| Yazılı | Writing in gum arabic stays white after marbling | — |
| Akkâse | Text area and borders marbled in different colors | — |

**Uses.** Endpapers in traditional bookbinding, borders of calligraphy panels (*hat levhası*) and albums (*murakka*). Light-colored ebru is made so that text can be written on it. [1][2]

**Motifs.** Flowers, foliage, latticework, mosques and moons [1]; in specific kinds: tulip, carnation, poppy, daisy, hearts, stars, wheels [3].

**Transmission and practice.** Passed on orally and through hands-on master–apprentice training; basic proficiency takes at least two years. Practiced regardless of age, gender or ethnicity; it supports social ties and women's empowerment. [1]

**Notable masters.** Hatip Mehmed Efendi, Şeyh Sadık Efendi, Necmeddin Okyay, Mustafa Düzgünman, Niyazi Sayın, among others. [2]

## 2. Describing Ebru with the Current Model

| Current field | Value for Ebru | Fits? |
|---|---|---|
| Name | Ebru | ✅ |
| Category | Paper and Book Arts → Paper marbling (*ebru*) | ✅ |
| Description | Patterns formed on thickened water and transferred to paper | ✅ |
| Story (history, cultural relevance) | Origin, spread to Europe, UNESCO, social role | ⚠️ History and cultural relevance are mixed in one text; the period and the regions cannot be searched or compared |
| Distinctive features | Natural water-insoluble pigments; oil paint is not real ebru | ✅ |
| Materials | Kitre, ox gall, earth pigments, paper | ⚠️ Missing terms; and *why* a material is used (size, surfactant, colorant) is lost |
| Production technique | The 7 steps above | ⚠️ Fits as text; steps cannot be shown one by one |
| Dye / paint making | Grinding pigments, adding ox gall | ✅ |
| Colors | Blue, red, yellow, black, brown, white | ✅ |
| Dimensions | Depends on the trough and the individual sheet | ❌ Ebru as a craft has no single size; only an individual sheet does |
| Locations | Origin: Turkestan → Iran → Anatolia; practiced in Istanbul and across Türkiye; spread to Europe | ❌ Locations are **map points** (a workshop, a museum). Ebru's origin is a **region** (Turkestan, Anatolia), which is not a point on the map. The **role** of a place (origin, practiced, spread) is also missing |
| — | **History** (period, origin, how it spread) | ❌ No separate field |
| — | **Region** (Turkestan, Iran, Anatolia, Europe) | ❌ No place |
| Pictures, videos | Example sheets, process videos | ✅ |
| — | **Kinds** (battal, hatip, çiçekli, …) | ❌ No place |
| — | **Tools** (trough, horsehair brush, comb, awl, burnisher) | ❌ No place; tools are not materials |
| — | **Motifs** (tulip, carnation, star, …) | ❌ No place |
| — | **Uses** (endpapers, calligraphy borders) | ❌ No place |
| — | **Other names** (Turkish marbling, Turkish paper) | ❌ Only on ontology terms, not on crafts |
| — | **Masters**, **transmission**, **UNESCO status**, **sources** | ❌ Only as free text, or not at all |

## 3. Findings: Attributes to Add

### Main finding: a craft is a tradition, with kinds and examples

Ebru showed that the word "craft" means three different things:

```mermaid
flowchart LR
    T["Craft (tradition)<br/>Ebru"] --> K1["Kind<br/>Hatip ebrusu"]
    T --> K2["Kind<br/>Çiçekli ebru"]
    T --> K3["Kind<br/>Battal ebru"]
    K2 --> E1["Example piece<br/>a tulip ebru sheet, 35 × 50 cm"]
```

- The **craft** (tradition) has the story, materials, techniques, tools, masters, heritage status.
- A **kind** is a variant of the craft with its own technique, motifs and sometimes its own inventor and date. Kinds are not regional, so they do not fit the "regional type" level of the category tree.
- A **dimension** only makes sense for an **example piece** (a specific sheet, plate or rug).

**Proposal:** a craft can be a *kind of* another craft (`parent_craft_id`, self-reference). "Hatip ebrusu" is then its own craft page, linked to "Ebru", with its own inventor, picture and description. Searching for Ebru also shows its kinds. Dimensions become **typical dimensions** (a range, optional) at craft level; documenting individual example pieces is left for later.

### Proposed new attributes

| # | Attribute | Type | Ebru example | Priority |
|---|---|---|---|---|
| 1 | **Kind of** (parent craft) | Craft → Craft relation | Hatip ebrusu → Ebru | High |
| 2 | **History** | Own text field, separate from *cultural relevance* (the current *story* field is split in two) | Oldest papers from the 15th – 16th c.; from Turkestan via Iran to Anatolia; reached Europe in the late 16th c. | High |
| 3 | **Period of origin** | Century from / to (optional), for filtering and comparison | 15th – 16th century | High |
| 4 | **Region** | New ontology vocabulary `REGION` (a tree, e.g. Asia → Central Asia → Turkestan), linked to the craft with a **role**: origin, practiced, spread | Turkestan (origin), Iran (spread), Anatolia (practiced), Western Europe (spread) | High |
| 5 | **Location role** | Attribute on the craft–location link (map points): practiced, seen, exhibited, sold | A workshop in Istanbul (practiced), a museum (exhibited) | High |
| 6 | **Tools** | New ontology vocabulary `TOOL` | Trough, horsehair brush, comb, awl, burnisher | High |
| 7 | **Other names** | Text list on craft | Turkish marbling, Turkish paper, papier turc | High |
| 8 | **Sources / references** | List of title + URL on craft | UNESCO page, articles | High |
| 9 | **Motifs** | New ontology vocabulary `MOTIF` | Tulip, carnation, star, latticework | Medium |
| 10 | **Uses / function** | New ontology vocabulary `USE` | Endpaper, calligraphy border | Medium |
| 11 | **Role of a material** | Optional note on craft–term link | Kitre: *size*; ox gall: *spreading agent* | Medium |
| 12 | **Heritage recognition** | Optional: list name, year, link | UNESCO Representative List, 2014 | Medium |
| 13 | **Related crafts** | Craft ↔ Craft relation | Calligraphy (*hat*), bookbinding, European marbling | Medium |
| 14 | **Notable practitioners** | Name, years, note (not platform users) | Necmeddin Okyay (d. 1976) | Medium |
| 15 | **Inventor / attributed to** | Text on a kind | Hatip Mehmed Efendi | Low (covered by #14) |
| 16 | **Transmission** | Free text | Master–apprentice, at least two years | Low |
| 17 | **Ordered production steps** | Step number + text + optional picture | The 7 steps above | Low |
| 18 | **Typical dimensions** | Range instead of single value | Sheet size depends on the trough | Low |

**Region vs. location.** A *region* answers "where does this craft come from / where is it a tradition?" and is chosen from a list, so users can filter all crafts from Central Asia or compare crafts of Anatolia. A *location* is a point on the map where a user saw, bought or learned the craft. Both are needed: Ebru has no single point of origin, but a specific ebru workshop in Istanbul does.

### Ontology terms to add

- **Category:** Paper and Book Arts → Paper marbling (*ebru*). Kinds become crafts (finding 1), not category terms.
- **Materials:** Gum tragacanth (*kitre*), Ox gall, Earth pigments, Orpiment (*zırnık*), Lamp black (*is*), Lead white (*üstübeç*), Gum arabic.
- **Techniques:** Sprinkling colors, Needle drawing, Combing, Resist writing, Burnishing.
- **Tools (new):** Marbling trough, Horsehair brush, Comb, Awl / needle, Grinding stone, Burnisher.
- **Regions (new):** Asia → Central Asia → Turkestan · Asia → Western Asia → Iran · Asia → Western Asia → Anatolia · Europe → Western Europe.

## 4. Questions for the Customer (Tuesday)

1. Is a craft entry the **tradition** (Ebru) or an **individual piece** (one ebru sheet)? Our proposal: tradition, with kinds as linked crafts; individual pieces later.
2. Should **kinds** be their own craft pages linked to a parent craft (our proposal), or a list inside one page?
3. Are **tools**, **motifs**, **uses** and **regions** expected as part of the ontology?
4. Is a **region** list (where a craft comes from) needed in addition to map locations (where it can be seen)?
5. Should each craft list its **sources**, given that the platform is informative?

## Sources

1. UNESCO Intangible Cultural Heritage — [Ebru, Turkish art of marbling](https://ich.unesco.org/en/RL/ebru-turkish-art-of-marbling-00644)
2. Article on the art of ebru (1998), İSAM journal archive — [PDF](https://isamveri.org/pdfdrg/D01093/1998_5/1998_5_BALIBEYOGLUL.pdf)
3. Küre Ansiklopedi — [Ebru](https://kureansiklopedi.com/tr/detay/ebru-2)
