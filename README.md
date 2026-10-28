# About nrsc510a_2026
For UBC NRSC 510A Course\
This project's goal is to practice coding.
## Data source

All data in this project came from the SEA-AD (Seattle Alzheimer's Disease Brain Cell Atlas) resource of the Allen Institute for Brain Science.

**Where to find it:** https://brain-map.org/consortia/sea-ad/our-data (accessed 2026-10-28)

### Files used

| File on the SEA-AD page | Content | Use in this project |
|---|---|---|
| `sea-ad_cohort_donor_metadata_072524.xlsx` | Demographic, clinical, cognitive, and neuropathology data per donor | Collection factors (PMI, brain pH, RIN) and disease stage (Thal) |
| `sea-ad_cohort_mtg-tissue_extractions-luminex_data.xlsx` | Aβ and tau measurements in the middle temporal gyrus (MTG), in RIPA and GuHCl fractions, pg/µg protein | Biochemical modality (GuHCl Aβ40 + Aβ42) |
| `sea-ad-quantitative-neuropathology-063026.xlsx` | Quantified image-based neuropathology (Aβ, pTau, pTDP-43, α-synuclein, NeuN, IBA1, GFAP) for each brain region | Image-based modality (percent 6E10 positive area) |

The Travaglini et al. 2026 tab of the quantitative neuropathology workbook was exported to CSV. It reports each metric for every profiled brain region at the grey matter level. This project uses the MTG rows, which cover all 84 donors. The earlier MTG neuropathology data from Gabitto et al. 2024 are deprecated and not used here.

The three files were exported to CSV and merged on `Donor ID` into one table (`seaad_combined_all.csv`).

### Citation and terms of use

Travaglini et al. (2026), "Multiregional single-cell profiling reveals shared and specialized cellular vulnerability in Alzheimer's disease," bioRxiv preprint, doi: 10.64898/2026.07.01.734821.

The Allen Institute asks users to cite both the primary publication and the specific dataset, and to follow its [Terms of Use](https://alleninstitute.org/terms-of-use/) and [Citation Policy](https://alleninstitute.org/citation-policy/). Raw files are not redistributed here.

Note: at the time of access, the SEA-AD page displayed a banner saying the repository is under review for potential modification, so file names and availability may change.

## Use of Generative AI in this project

The Python code in this repository was generated using Claude.