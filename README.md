# Thailand Birds — a national atlas of 6.5 million bird records

**Live page:** https://mborrero-gis.github.io/thailand-birds/

Eight maps turn one GBIF download into answers about where birds are recorded in Thailand, how many species each province holds, and where threatened and range-restricted species occur.

| # | Map | Key finding |
|---|---|---|
| TB01 | Six Million Bird Records Across Thailand | 6,554,338 records from 63 datasets; 49% fall in just 5 provinces |
| TB02 | Bird Records by Province | Chiang Mai holds 1.05 M records (16%); median province 33,830 |
| TB03 | Bird Species Richness by Province | 732 species (Chiang Mai) to 164 (Ang Thong); 1,160 nationwide |
| TB04 | Two Threatened Birds, Two Landscapes | 196 of 3,491 Spoon-billed Sandpiper records (5.6%) removed after QA |
| TB05 | Bird Observation Effort | Peak 827 obs/km² in Bangkok; median 1.1 obs/km² |
| TB06 | Bird Species Richness by Order | 24 orders; Passeriformes = 52% (607 species) |
| TB07 | Hot Spots of Bird Records | 4 significant hot spots; Mae Hong Son z = 4.11 (99%) |
| TB08 | Range-Restricted Bird Records | 200 species (17%) recorded in only 1–2 provinces |

## Method

1. GBIF download (6,554,629 records) → points in ArcGIS Pro (291 invalid coordinates removed).
2. Province counts from `stateProvince`, matched to GADM 4.1 and validated against a point-in-polygon count (Spearman ρ = 0.999).
3. Species-level checklist QA: 41 captive or escaped exotic species removed.
4. Species richness, Kernel Density (4 km cells, 20 km radius), Getis-Ord Gi* hot spots (FDR correction) and range-restriction analysis.
5. Record-level QA for the Critically Endangered Spoon-billed Sandpiper: distance to coast > 20 km or coordinate uncertainty ≥ 30 km → excluded (191 records had coordinates obscured by iNaturalist).

**Tools:** ArcGIS Pro · arcpy (Python) · GADM 4.1 · CRS WGS 84 / UTM 47N (EPSG:32647)

## Repository contents

- `index.html` — the project page (GitHub Pages)
- `maps/` — maps for the web (JPG, 150 dpi) · `thumbs/` — gallery thumbnails
- `pdf/` — print-ready maps (PDF)

## Data and limitations

GBIF.org (2 August 2026) GBIF Occurrence Download https://doi.org/10.15468/dl.bb3uwy — licensed CC BY-NC 4.0. Boundaries: GADM 4.1. Basemap: Esri.

Records show where people observed birds, so observation effort shapes every map; richness and restriction counts are minimums. Sensitive-species coordinates may be generalized by publishers; this was checked and corrected for the Spoon-billed Sandpiper only.

---

Mariana Borrero · Biologist & GIS Analyst · [LinkedIn](https://www.linkedin.com/in/mariana-borrero-71008876)
