# mfn-internship-scripts
R/Quarto scripts from MfN Berlin internship 2026

# MfN Internship — Freshwater Fish Mapping & Spatial Modeling

R/Quarto scripts developed during my internship at the **Museum für Naturkunde Berlin (MfN)**, 
under the supervision of Dr. Jörg Freyhof, as part of the Applied Bioinformatics and Biostatistics 
training programme at CQ Beratung + Bildung.

⚠️ **Note on data:** This repository contains code only. Input data (GBIF occurrence records, 
IfB Berlin electrofishing data) are not included due to confidentiality/usage restrictions. 
Sample data or full pipelines available upon request.

---

## 📂 Repository Structure

### Task 1 — Freshwater Fish Data Quality Control (GBIF)

| Script | Description |
|---|---|
| `North_Africa_Luciobarbus_Callensis_Reassignment.qmd` | Genus-constrained spatial reassignment for *Luciobarbus callensis* and synonyms using IUCN range polygons (North Africa, unverified GBIF data) |
| `North_Africa_Verified_Luciobarbus_Reassignment.qmd` | Same reassignment pipeline restricted to verified records (HUMAN_OBSERVATION + PRESERVED_SPECIMEN basis of record) |
| `Script_NorthAfrica_5Level_Cleaning_Comparison.qmd` | Five sequential cleaning levels (coordinate uncertainty, spatial outliers, HydroRIVERS freshwater proximity, year filter) with side-by-side map comparison |
| `Europe_Freshwater_Fish_Unverified_vs_Verified.qmd` | Two-pass taxonomic reassignment (IUCN polygon intersection + nearest-neighbour distance) and unverified-vs-verified comparison across 53 European countries |

### Task 2 — Temporal Trend Analysis

| Script | Description |
|---|---|
| `Species_Trend_by_Method.qmd` | GAM-based temporal trend analysis (k=5 splines) on a 22-year IfB Berlin electrofishing dataset (2002–2024), per species and fishing method |

### Task 3 — COI Phylogenetics

| Script | Description |
|---|---|
| `snails_COI_complete.qmd` | Complete COI phylogenetics pipeline for four European slug families (Limacidae, Milacidae, Agriolimacidae, Arionidae): NCBI GenBank download (`rentrez`), DECIPHER alignment, Neighbor-Joining trees (K80 distances, `ape`), and `ggtree` visualizations. Outgroup: *Helix pomatia* (Helicidae) |

---

## 🛠️ Tools & Packages

- **Spatial analysis:** `sf`, `terra`, CoordinateCleaner
- **GBIF data:** `rgbif`
- **Statistical modeling:** `mgcv` (GAM)
- **Phylogenetics:** `rentrez`, `DECIPHER`, `ape`, `phangorn`, `ggtree`
- **Reporting:** Quarto, `gt`

## 👤 Author

Achref — PhD in Biological Sciences and Biotechnology  
Applied Bioinformatics & Biostatistics, CQ Beratung + Bildung  
Internship: Museum für Naturkunde Berlin, 2025–2026
