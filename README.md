# Open Outdoor, Automotive, Powersports, Cycling & Marine Spec Datasets

Open CC-BY-4.0 structured product specifications, observed USD price bands, and buying guide datasets across outdoor/camping gear, automotive accessories, motorcycles/powersports, cycling/e-bikes, and marine equipment.

All sub-datasets in this repository are extracted from verified production product entities, observed USD market offers, and live buying guide taxonomies (`snapshot: 2026-12-18`). Each subdirectory is self-contained and ready for direct consumption in Python/Pandas, HuggingFace Datasets, Kaggle, and Zenodo (DOI).

## Included Datasets (5 Vertical Collections)

| Dataset Directory | Vertical Scope | Categories | Exported Products (`products.csv`) | Exported Guides (`buying_guides.json`) |
| :--- | :--- | ---: | ---: | ---: |
| [`datasets/trailgearadvisor/`](./datasets/trailgearadvisor/) | Outdoor & Camping Gear | 92 | 1,200 | 250 |
| [`datasets/cargearpicks/`](./datasets/cargearpicks/) | Car Accessories & Automotive | 31 | 1,200 | 250 |
| [`datasets/revandtrail/`](./datasets/revandtrail/) | Motorcycle, ATV & Powersports | 16 | 446 | 250 |
| [`datasets/spokeandvolt/`](./datasets/spokeandvolt/) | Cycling & E-Bikes | 13 | 686 | 250 |
| [`datasets/deckcurrent/`](./datasets/deckcurrent/) | Boating & Marine Gear | 13 | 303 | 250 |
| **Total** | **5 datasets** | **165** | **3,835** | **1,250** |

## Directory Layout

Each subdirectory under `datasets/<slug>/` includes:

- `products.csv` — Normalized product entities, technical specifications, and real observed USD market offer statistics (where available).
- `buying_guides.json` — Structured buying guide metadata, monthly search demand, selection criteria, and buyer FAQs.
- `README.md` — Dataset card with HuggingFace Datasets YAML frontmatter, comparison tables, and canonical source attribution.
- `dataset-metadata.json` — Pre-configured Kaggle dataset metadata (`CC-BY-4.0`).
- `zenodo.json` — Pre-configured Zenodo DOI deposit metadata (`CC-BY-4.0`).

## Data Quality & Methodology

1. **Zero Synthetic Values:** Every entity, price band, demand metric, and specification is exported directly from verified production records. Missing offer prices remain empty rather than imputed.
2. **Independent Verticals:** Each sub-dataset is documented independently with attribution to its own canonical source.
3. **Open License:** All files in this repository are published under [CC-BY-4.0](./LICENSE).
