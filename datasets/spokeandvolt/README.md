---
license: cc-by-4.0
language:
- en
task_categories:
- tabular-classification
- question-answering
pretty_name: "Spoke & Volt — Cycling & E-Bikes Product Specs & Buying Guides Dataset"
tags:
- open-data
- product-specifications
- buying-guides
- price-benchmarks
- cycling-e-bikes
- spokeandvolt
configs:
- config_name: products
  data_files:
  - split: train
    path: products.csv
---

# Spoke & Volt — Cycling & E-Bikes Open Specs & Buying Guides Dataset

Structured open dataset of verified product entities, observed USD market price bands, technical attributes, and buyer-intent Q&A guides for **Cycling & E-Bikes**, curated from [Spoke & Volt](https://spokeandvolt.com/en).

- **Canonical Source:** [spokeandvolt.com](https://spokeandvolt.com/en)
- **Live Buying Guides Hub:** [https://spokeandvolt.com/en/guides](https://spokeandvolt.com/en/guides)
- **Live Reviews Index:** [https://spokeandvolt.com/en/reviews](https://spokeandvolt.com/en/reviews)
- **License:** Creative Commons Attribution 4.0 International (`CC-BY-4.0`)
- **Snapshot Date:** `2026-12-18`

## Dataset Summary

| Metric | Value |
| :--- | ---: |
| Vertical Domain | Cycling & E-Bikes |
| Active Taxonomy Categories | 13 |
| Product Entities Exported (`products.csv`) | 686 (of 686 active in source) |
| Buying Guides Exported (`buying_guides.json`) | 250 (of 1,399 live in source) |
| Observed Median Price Span | $6.95 – $9,800.00 USD (median $289.99) |

## Category Coverage

| Category | Live Buying Guides | Active Product Entities |
| :--- | ---: | ---: |
| [E-Bikes & Conversion Kits](https://spokeandvolt.com/en/guides/ebikes-conversion-kits) | 357 | 61 |
| [BMX, Kids' & Specialty Bikes](https://spokeandvolt.com/en/guides/bmx-kids-specialty-bikes) | 276 | 92 |
| [Road & Gravel Bikes](https://spokeandvolt.com/en/guides/road-gravel-bikes) | 147 | 74 |
| [Mountain & Trail Bikes](https://spokeandvolt.com/en/guides/mountain-trail-bikes) | 140 | 86 |
| [Drivetrain & Brakes](https://spokeandvolt.com/en/guides/bicycle-drivetrain-brakes) | 86 | 96 |
| [Frames & Forks](https://spokeandvolt.com/en/guides/bicycle-frames-forks) | 82 | 94 |
| [Wheels, Tires & Tubes](https://spokeandvolt.com/en/guides/bicycle-wheels-tires-tubes) | 73 | 65 |
| [City, Hybrid & Folding Bikes](https://spokeandvolt.com/en/guides/city-hybrid-folding-bikes) | 72 | 22 |
| [Helmets, Bags, Lights & Accessories](https://spokeandvolt.com/en/guides/cycling-helmets-bags-lights-accessories) | 46 | 23 |
| [Batteries & Chargers](https://spokeandvolt.com/en/guides/ebike-batteries-chargers) | 36 | 0 |
| [Suspension & Cockpit Components](https://spokeandvolt.com/en/guides/bicycle-suspension-cockpit) | 34 | 49 |
| [Maintenance Tools & Workstands](https://spokeandvolt.com/en/guides/bicycle-maintenance-tools-workstands) | 31 | 12 |

## Sample Benchmarked Products (`products.csv`)

| Product | Category | Observed Price Band (USD) | Active Offers | Key Specifications |
| :--- | :--- | :---: | ---: | :--- |
| BAFANG M315 MM G340.750.C | E-Bikes & Conversion Kits | $363.95–$629.95 | 8 | Color: Black; Batteries: No batteries; Battery Capacity: 13Ah / 17.5Ah / 16Ah / 20Ah; Battery Optional: No have; Battery Type: Lithium Ion (Li-Ion); Brake Type: Brake Sensors |
| microSHIFT Advent X | Drivetrain & Brakes | $65.00–$125.00 | 7 | MPN: SB-M100A; Color: Black; Compatible Bike Type: Cyclocross Bike / Gravel Bike / Road Bike / Touring Bike; Compatible Brand: For Shimano; Country/Region of Manufacture: Taiwan;… |
| SRAM Rival | Drivetrain & Brakes | $74.99–$250.00 | 6 | MPN: 00.7018.443.003; Color: Black; Compatible Bike Type: Road Bike; Compatible Brand: For SRAM; Compatible Model: SRAM; Country/Region of Manufacture: Taiwan |
| Continental Grand Prix 5000 S TR | Wheels, Tires & Tubes | $59.99–$139.99 | 6 | MPN: 0101867; Color: Black; Compatible Bike Type: Road Bike; Country/Region of Manufacture: Germany; Features: Slick Tread; Item Weight: 590g |
| Garmin Edge 840 | Helmets, Bags, Lights & Accessories | $325.00–$449.99 | 6 | MPN: 010-02695-00; Type: Bike Computer; Color: Black; Country/Region of Manufacture: Taiwan; Display Resolution: 246 x 322; Display Size: 2.6" dia |
| RoyalBaby EZ Kids Bike | BMX, Kids' & Specialty Bikes | $144.54–$269.99 | 6 | MPN: B0GCCDQHKR; ASIN: B0GCCDQHKR; Coupon: 10%; PartnerBoost Commission: 20% |
| Trek 820 | Frames & Forks | $100.27–$128.69 | 5 | Color: Black; Compatible Bike Type: Hardtail Bike / Mountain Bike; Country/Region of Manufacture: Taiwan; Department: Unisex Adults; Frame Size: Large; Item Height: 24 in |
| Continental Grand Prix 5000 | Wheels, Tires & Tubes | $61.70–$172.50 | 5 | MPN: 0101869; Color: Black; Compatible Bike Type: Road Bike / Gravel Bike / Racing Bike; Country/Region of Manufacture: Germany; Features: Foldable; Item Weight: 1 lb |
| RoyalBaby Terra EZ Kids Bike | BMX, Kids' & Specialty Bikes | $203.99–$279.99 | 5 | MPN: B0DXK2PNN4; ASIN: B0DXK2PNN4; Coupon: 5%; PartnerBoost Commission: 20% |
| ASKGO G26 | E-Bikes & Conversion Kits | $269.99–$758.00 | 4 | GTIN: 731723451441; Color: Black; Bike Type: City Bike; Brake Type: Disc Brake - Mechanical; Certification: UL 2849; Charging Time: 5 Hours |

## Top Buying Guides by Search Demand (`buying_guides.json`)

| Buying Guide | Category | Monthly Search Demand | Active Offers |
| :--- | :--- | ---: | ---: |
| [E Bike](https://spokeandvolt.com/en/guides/ebikes-conversion-kits/e-bike) | E-Bikes & Conversion Kits | 1,539,130 | 121 |
| [Mountain Bike](https://spokeandvolt.com/en/guides/mountain-trail-bikes/mountain-bike) | Mountain & Trail Bikes | 217,250 | 117 |
| [Electric Bike](https://spokeandvolt.com/en/guides/ebikes-conversion-kits/electric-bike) | E-Bikes & Conversion Kits | 216,900 | 154 |
| [BMX Bike](https://spokeandvolt.com/en/guides/bmx-kids-specialty-bikes/bmx-bike) | BMX, Kids' & Specialty Bikes | 159,780 | 54 |
| [Specialty Bike](https://spokeandvolt.com/en/guides/bmx-kids-specialty-bikes/specialty-bike) | BMX, Kids' & Specialty Bikes | 110,000 | 1 |
| [Road Bike](https://spokeandvolt.com/en/guides/road-gravel-bikes/road-bike) | Road & Gravel Bikes | 100,980 | 45 |
| [Ebike](https://spokeandvolt.com/en/guides/ebikes-conversion-kits/ebike) | E-Bikes & Conversion Kits | 86,580 | 148 |
| [Gravel Bike](https://spokeandvolt.com/en/guides/road-gravel-bikes/gravel-bike) | Road & Gravel Bikes | 79,590 | 10 |
| [Folding Electric Bike](https://spokeandvolt.com/en/guides/ebikes-conversion-kits/folding-electric-bike) | E-Bikes & Conversion Kits | 79,550 | 41 |
| [Fold Up Electric Bike](https://spokeandvolt.com/en/guides/ebikes-conversion-kits/fold-up-electric-bike) | E-Bikes & Conversion Kits | 77,600 | 0 |

## Files & Schema

### `products.csv`
Tabular benchmark of verified product entities (`686` rows):
- `entity_key`, `brand`, `model`, `canonical_name`: normalized product identity
- `category_key`, `category_name`: authoritative leaf category
- `offer_count`, `min_price_usd`, `median_price_usd`, `max_price_usd`, `currency`: real observed market offer statistics (empty when no active USD offer was recorded)
- `key_specs`: semicolon-delimited extracted technical specifications
- `guide_url`: live canonical reference page on `spokeandvolt.com`
- `updated_at`: last verification date (`YYYY-MM-DD`)

### `buying_guides.json`
Structured JSON catalog containing category taxonomy summaries plus `250` live buying guides with `title`, `head_phrase`, `monthly_search_demand`, `intro`, `price_range`, `buying_tips`, `faq` (question/answer pairs), and live canonical `url`.

## Quick Start (Python)

```python
import json, pandas as pd

products = pd.read_csv("products.csv")
with open("buying_guides.json", encoding="utf-8") as f:
    guides = json.load(f)

print(f"Loaded {len(products)} products and {len(guides['guides'])} buying guides.")
```

## Attribution & License

Released under **CC-BY-4.0**. If you use this dataset in research, RAG benchmarks, or price-intelligence tooling, please attribute [Spoke & Volt](https://spokeandvolt.com/en).
