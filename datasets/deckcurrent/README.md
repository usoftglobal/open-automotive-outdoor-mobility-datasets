---
license: cc-by-4.0
language:
- en
task_categories:
- tabular-classification
- question-answering
pretty_name: "DeckCurrent — Boating & Marine Gear Product Specs & Buying Guides Dataset"
tags:
- open-data
- product-specifications
- buying-guides
- price-benchmarks
- boating-marine-gear
- deckcurrent
configs:
- config_name: products
  data_files:
  - split: train
    path: products.csv
---

# DeckCurrent — Boating & Marine Gear Open Specs & Buying Guides Dataset

Structured open dataset of verified product entities, observed USD market price bands, technical attributes, and buyer-intent Q&A guides for **Boating & Marine Gear**, curated from [DeckCurrent](https://deckcurrent.com/en).

- **Canonical Source:** [deckcurrent.com](https://deckcurrent.com/en)
- **Live Buying Guides Hub:** [https://deckcurrent.com/en/guides](https://deckcurrent.com/en/guides)
- **Live Reviews Index:** [https://deckcurrent.com/en/reviews](https://deckcurrent.com/en/reviews)
- **License:** Creative Commons Attribution 4.0 International (`CC-BY-4.0`)
- **Snapshot Date:** `2026-12-18`

## Dataset Summary

| Metric | Value |
| :--- | ---: |
| Vertical Domain | Boating & Marine Gear |
| Active Taxonomy Categories | 13 |
| Product Entities Exported (`products.csv`) | 303 (of 303 active in source) |
| Buying Guides Exported (`buying_guides.json`) | 250 (of 1,707 live in source) |
| Observed Median Price Span | $7.99 – $23,300.00 USD (median $249.99) |

## Category Coverage

| Category | Live Buying Guides | Active Product Entities |
| :--- | ---: | ---: |
| [Boats & Personal Watercraft](https://deckcurrent.com/en/guides/boats-personal-watercraft) | 380 | 3 |
| [Marine Engines & Propulsion](https://deckcurrent.com/en/guides/marine-engines-propulsion) | 290 | 90 |
| [Deck Hardware, Seating & Covers](https://deckcurrent.com/en/guides/deck-hardware-seating-covers) | 267 | 28 |
| [Boat Trailer Parts & Launching](https://deckcurrent.com/en/guides/boat-trailer-launching) | 179 | 19 |
| [Fishing Boat Equipment](https://deckcurrent.com/en/guides/fishing-boat-equipment) | 135 | 15 |
| [Marine Replacement Parts](https://deckcurrent.com/en/guides/marine-replacement-parts) | 123 | 9 |
| [Electronics, Sonar & Navigation](https://deckcurrent.com/en/guides/marine-electronics-sonar-navigation) | 74 | 36 |
| [Boat Maintenance](https://deckcurrent.com/en/guides/boat-maintenance) | 64 | 16 |
| [Anchoring, Docking & Mooring](https://deckcurrent.com/en/guides/anchoring-docking-mooring) | 51 | 17 |
| [Steering, Controls & Propellers](https://deckcurrent.com/en/guides/marine-steering-controls-propellers) | 45 | 15 |
| [Marine Safety](https://deckcurrent.com/en/guides/marine-safety) | 38 | 24 |
| [Pumps, Plumbing & Sanitation](https://deckcurrent.com/en/guides/marine-pumps-plumbing-sanitation) | 33 | 21 |

## Sample Benchmarked Products (`products.csv`)

| Product | Category | Observed Price Band (USD) | Active Offers | Key Specifications |
| :--- | :--- | :---: | ---: | :--- |
| Lowrance Elite FS 9 | Electronics, Sonar & Navigation | $619.99–$900.00 | 6 | MPN: Elite FS 9; Type: System with Transducer; Color: Black; Accuracy: 24 in; Connectivity: Wi-Fi; Country/Region of Manufacture: Mexico |
| HANGKAI ET65L | Marine Engines & Propulsion | $168.82–$187.61 | 3 | * Feature *: Creative Design，Durable Material，Beautiful Appearance; Control handle: Telescopic type; Country/Region of Manufacture: China; Engine(HP): 660Walt; Feature 1: Easy ins… |
| Lowrance 000-15692-001 | Electronics, Sonar & Navigation | $1,099.00–$1,120.01 | 3 | MPN: 000-15692-001; Type: System with Transducer; Color: Black; Connectivity: NMEA 2000; Country/Region of Manufacture: Mexico; Display Size: 9 in |
| Bearing Buddy 2441 | Boat Trailer Parts & Launching | $25.00–$111.99 | 3 | MPN: 2441; Bearing Buddy Part Number: 2441; Part Type: Boat Trailer; Sizing: 2.441 inch diameter (fits most 6 lug); Uses: Trailer Wheel Bearing and Hub Protector |
| FishBite Style | Fishing Boat Equipment | $204.00–$325.00 | 2 | MPN: S3840; Color: Red |
| Lowrance 000-15707-001 | Electronics, Sonar & Navigation | $700.00–$969.99 | 2 | MPN: 000-15707-001; Country/Region of Manufacture: Mexico; Manufacturer Warranty: 2 Year |
| SUNELEXE L40 | Marine Engines & Propulsion | $95.99–$138.88 | 2 | Battery Model: 12V 100A Batteries; Control Handle: Retractable; Gross Weight: 9.3kg /20.5lbs; Maximum Speed(km/h): 6; Motor type: Brush motor; Net Weight: 7.8kg / 17.2lbs |
| Uimoso LAN155 | Marine Engines & Propulsion | $151.99–$154.99 | 2 | MPN: SDKTDMD12V55PQZUV001; Type: Thrust Electric Trolling; Control Method: Manual Control Rotating Handle; Handle Extension Range: 6.3 to 10.6 inches / 16 to 27cm; Maximum Thrust:… |
| West Marine A/M-24 | Marine Safety | $34.99–$69.97 | 2 | GTIN: 043311975759; Country/Region of Manufacture: China |
| AUTOBABA Heavy Duty Boat Anchor Kit | Anchoring, Docking & Mooring | $63.99–$76.99 | 2 | Type: Heavy Duty Boat Anchor; Color: Sliver; Material: Steel; Size: 10 Lb |

## Top Buying Guides by Search Demand (`buying_guides.json`)

| Buying Guide | Category | Monthly Search Demand | Active Offers |
| :--- | :--- | ---: | ---: |
| [Personal Watercraft](https://deckcurrent.com/en/guides/boats-personal-watercraft/personal-watercraft) | Boats & Personal Watercraft | 166,300 | 0 |
| [Ratchet Tie Down Strap](https://deckcurrent.com/en/guides/boat-trailer-launching/ratchet-tie-down-strap) | Boat Trailer Parts & Launching | 74,000 | 0 |
| [Trolling Motor](https://deckcurrent.com/en/guides/marine-engines-propulsion/trolling-motor) | Marine Engines & Propulsion | 68,050 | 33 |
| [Outboard Motor](https://deckcurrent.com/en/guides/marine-engines-propulsion/outboard-motor) | Marine Engines & Propulsion | 47,370 | 87 |
| [Boat Launching](https://deckcurrent.com/en/guides/boat-trailer-launching/boat-launching) | Boat Trailer Parts & Launching | 40,500 | 4 |
| [Boat Motor](https://deckcurrent.com/en/guides/marine-engines-propulsion/boat-motor) | Marine Engines & Propulsion | 38,310 | 11 |
| [Fishing Boat](https://deckcurrent.com/en/guides/boats-personal-watercraft/fishing-boat) | Boats & Personal Watercraft | 33,680 | 1 |
| [Outboard Boat Motor](https://deckcurrent.com/en/guides/marine-engines-propulsion/outboard-boat-motor) | Marine Engines & Propulsion | 31,000 | 4 |
| [Pontoon Boat](https://deckcurrent.com/en/guides/boats-personal-watercraft/pontoon-boat) | Boats & Personal Watercraft | 30,220 | 0 |
| [Boat Seat](https://deckcurrent.com/en/guides/deck-hardware-seating-covers/boat-seat) | Deck Hardware, Seating & Covers | 29,560 | 51 |

## Files & Schema

### `products.csv`
Tabular benchmark of verified product entities (`303` rows):
- `entity_key`, `brand`, `model`, `canonical_name`: normalized product identity
- `category_key`, `category_name`: authoritative leaf category
- `offer_count`, `min_price_usd`, `median_price_usd`, `max_price_usd`, `currency`: real observed market offer statistics (empty when no active USD offer was recorded)
- `key_specs`: semicolon-delimited extracted technical specifications
- `guide_url`: live canonical reference page on `deckcurrent.com`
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

Released under **CC-BY-4.0**. If you use this dataset in research, RAG benchmarks, or price-intelligence tooling, please attribute [DeckCurrent](https://deckcurrent.com/en).
