---
license: cc-by-4.0
language:
- en
task_categories:
- tabular-classification
- question-answering
pretty_name: "Rev & Trail — Motorcycle, ATV & Powersports Product Specs & Buying Guides Dataset"
tags:
- open-data
- product-specifications
- buying-guides
- price-benchmarks
- motorcycle-atv-powersports
- revandtrail
configs:
- config_name: products
  data_files:
  - split: train
    path: products.csv
---

# Rev & Trail — Motorcycle, ATV & Powersports Open Specs & Buying Guides Dataset

Structured open dataset of verified product entities, observed USD market price bands, technical attributes, and buyer-intent Q&A guides for **Motorcycle, ATV & Powersports**, curated from [Rev & Trail](https://revandtrail.com/en).

- **Canonical Source:** [revandtrail.com](https://revandtrail.com/en)
- **Live Buying Guides Hub:** [https://revandtrail.com/en/guides](https://revandtrail.com/en/guides)
- **Live Reviews Index:** [https://revandtrail.com/en/reviews](https://revandtrail.com/en/reviews)
- **License:** Creative Commons Attribution 4.0 International (`CC-BY-4.0`)
- **Snapshot Date:** `2026-12-18`

## Dataset Summary

| Metric | Value |
| :--- | ---: |
| Vertical Domain | Motorcycle, ATV & Powersports |
| Active Taxonomy Categories | 16 |
| Product Entities Exported (`products.csv`) | 446 (of 446 active in source) |
| Buying Guides Exported (`buying_guides.json`) | 250 (of 2,363 live in source) |
| Observed Median Price Span | $6.98 – $9,500.00 USD (median $209.47) |

## Category Coverage

| Category | Live Buying Guides | Active Product Entities |
| :--- | ---: | ---: |
| [Motorcycle Parts & Accessories](https://revandtrail.com/en/guides/motorcycle-parts-accessories) | 333 | 64 |
| [Dirt Bikes & Off-Road](https://revandtrail.com/en/guides/dirt-bikes-off-road) | 271 | 40 |
| [Motorcycles & Scooters](https://revandtrail.com/en/guides/motorcycles-scooters) | 250 | 29 |
| [ATV, UTV & Side-by-Side](https://revandtrail.com/en/guides/atv-utv-side-by-side) | 211 | 3 |
| [Maintenance Tools & Shop Equipment](https://revandtrail.com/en/guides/powersports-maintenance-shop-equipment) | 185 | 8 |
| [Dirt Bike Parts & Gear](https://revandtrail.com/en/guides/dirt-bike-parts-gear) | 182 | 5 |
| [ATV & UTV Parts and Accessories](https://revandtrail.com/en/guides/atv-utv-parts-accessories) | 169 | 26 |
| [Riding Gear & Helmets](https://revandtrail.com/en/guides/riding-gear-helmets) | 162 | 102 |
| [Tires, Wheels, Brakes & Suspension](https://revandtrail.com/en/guides/powersports-tires-brakes-suspension) | 151 | 51 |
| [Snowmobile Parts & Gear](https://revandtrail.com/en/guides/snowmobile-parts-gear) | 116 | 29 |
| [Snowmobiles](https://revandtrail.com/en/guides/snowmobiles) | 115 | 3 |
| [Powersports Electrical, Batteries & Lighting](https://revandtrail.com/en/guides/powersports-electrical-batteries-lighting) | 72 | 23 |

## Sample Benchmarked Products (`products.csv`)

| Product | Category | Observed Price Band (USD) | Active Offers | Key Specifications |
| :--- | :--- | :---: | ---: | :--- |
| Shoei RF-1400 | Riding Gear & Helmets | $275.00–$779.99 | 9 | MPN: 0101010907; Type: Full Face; Color: Black; Closure: Double D Style; Country/Region of Manufacture: Japan; Department: Unisex Adults |
| Garmin Zumo | Rider Communication, Navigation & Cameras | $134.99–$499.99 | 8 | MPN: 010-03862-00; Type: Motorcycle; GTIN: 0753759207748; Battery life: up to 7 hours (up to 5 hours at 100% backlight); Battery type: rechargeable lithium-ion; Charger Included:… |
| SHOEI GT-AIR II | Riding Gear & Helmets | $139.99–$585.00 | 8 | MPN: 0119-0107-04; Type: Full Face; Color: Black; Closure: Quick Release; Country: Japan; Country/Region of Manufacture: Japan |
| Fodsports M1-S Pro | Rider Communication, Navigation & Cameras | $83.99–$266.99 | 5 | Type: Helmet Intercom; Color: Black; Connectivity: Bluetooth; Country/Region of Manufacture: China; Features: Noise Cancellation / Waterproof / Auto Receiving Cellphone Calls / Vo… |
| Sedici Strada 3 | Riding Gear & Helmets | $149.99–$220.00 | 5 | Type: Full Face; Color: Black; Closure: Double D Style; Country/Region of Manufacture: China; Department: Unisex Adults; Design: Plain |
| Kenda - Powersports Trailer Tire | Tires, Wheels, Brakes & Suspension | $35.98–$70.46 | 5 | — |
| Honda 15100-KTM-D20 | Motorcycle Parts & Accessories | $70.99–$94.11 | 5 | MPN: 15100-KTM-D20; Type: Oil Pump; Country/Region of Manufacture: United States / Japan |
| Continental Motion | Tires, Wheels, Brakes & Suspension | $89.99–$124.99 | 4 | MPN: 02550190000; Additional Tire Markings: TL; Aspect Ratio: 50; Country/Region of Manufacture: Malaysia; DOT Date Code: 2022; Features: Blackwall |
| Dunlop MX34 | Tires, Wheels, Brakes & Suspension | $234.98–$259.99 | 4 | MPN: 45273505; Aspect Ratio: Front 100 Rear 90; Country/Region of Manufacture: United States; Features: Dirt Tread Pattern; Machine Type: Off-road Motorcycle; Placement on Vehicle… |
| Maxxis Desert IT Maxxcross | Tires, Wheels, Brakes & Suspension | $201.00–$206.00 | 4 | MPN: 0312-0044 / 0313-0061; Aspect Ratio: 100; Country/Region of Manufacture: Taiwan; Features: Dirt Tread Pattern; MAXXIS PART NUMBERS: TM88187100 / TM76951000; Machine Type: Off… |

## Top Buying Guides by Search Demand (`buying_guides.json`)

| Buying Guide | Category | Monthly Search Demand | Active Offers |
| :--- | :--- | ---: | ---: |
| [Dirt Bike](https://revandtrail.com/en/guides/dirt-bikes-off-road/dirt-bike) | Dirt Bikes & Off-Road | 448,450 | 82 |
| [Side By Side](https://revandtrail.com/en/guides/atv-utv-side-by-side/side-by-side) | ATV, UTV & Side-by-Side | 211,280 | 0 |
| [Surron Ultra Bee](https://revandtrail.com/en/guides/dirt-bikes-off-road/surron-ultra-bee) | Dirt Bikes & Off-Road | 137,900 | 0 |
| [Electric Scooter](https://revandtrail.com/en/guides/motorcycles-scooters/electric-scooter) | Motorcycles & Scooters | 102,000 | 51 |
| [Electric Dirt Bike](https://revandtrail.com/en/guides/dirt-bikes-off-road/electric-dirt-bike) | Dirt Bikes & Off-Road | 76,890 | 58 |
| [ATV](https://revandtrail.com/en/guides/atv-utv-side-by-side/atv) | ATV, UTV & Side-by-Side | 70,480 | 1 |
| [Polaris Ranger](https://revandtrail.com/en/guides/atv-utv-side-by-side/polaris-ranger) | ATV, UTV & Side-by-Side | 51,570 | 0 |
| [Polaris Rzr](https://revandtrail.com/en/guides/atv-utv-side-by-side/polaris-rzr) | ATV, UTV & Side-by-Side | 50,220 | 0 |
| [Continental Tire](https://revandtrail.com/en/guides/powersports-tires-brakes-suspension/continental-tire) | Tires, Wheels, Brakes & Suspension | 49,500 | 10 |
| [Honda Pit Bike](https://revandtrail.com/en/guides/dirt-bikes-off-road/honda-pit-bike) | Dirt Bikes & Off-Road | 49,500 | 0 |

## Files & Schema

### `products.csv`
Tabular benchmark of verified product entities (`446` rows):
- `entity_key`, `brand`, `model`, `canonical_name`: normalized product identity
- `category_key`, `category_name`: authoritative leaf category
- `offer_count`, `min_price_usd`, `median_price_usd`, `max_price_usd`, `currency`: real observed market offer statistics (empty when no active USD offer was recorded)
- `key_specs`: semicolon-delimited extracted technical specifications
- `guide_url`: live canonical reference page on `revandtrail.com`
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

Released under **CC-BY-4.0**. If you use this dataset in research, RAG benchmarks, or price-intelligence tooling, please attribute [Rev & Trail](https://revandtrail.com/en).
