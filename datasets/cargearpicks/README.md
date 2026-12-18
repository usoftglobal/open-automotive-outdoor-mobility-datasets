---
license: cc-by-4.0
language:
- en
task_categories:
- tabular-classification
- question-answering
pretty_name: "Car Gear Picks — Car Accessories & Automotive Product Specs & Buying Guides Dataset"
tags:
- open-data
- product-specifications
- buying-guides
- price-benchmarks
- car-accessories-automotive
- cargearpicks
configs:
- config_name: products
  data_files:
  - split: train
    path: products.csv
---

# Car Gear Picks — Car Accessories & Automotive Open Specs & Buying Guides Dataset

Structured open dataset of verified product entities, observed USD market price bands, technical attributes, and buyer-intent Q&A guides for **Car Accessories & Automotive**, curated from [Car Gear Picks](https://cargearpicks.com/en).

- **Canonical Source:** [cargearpicks.com](https://cargearpicks.com/en)
- **Live Buying Guides Hub:** [https://cargearpicks.com/en/guides](https://cargearpicks.com/en/guides)
- **Live Reviews Index:** [https://cargearpicks.com/en/reviews](https://cargearpicks.com/en/reviews)
- **License:** Creative Commons Attribution 4.0 International (`CC-BY-4.0`)
- **Snapshot Date:** `2026-12-18`

## Dataset Summary

| Metric | Value |
| :--- | ---: |
| Vertical Domain | Car Accessories & Automotive |
| Active Taxonomy Categories | 31 |
| Product Entities Exported (`products.csv`) | 1,200 (of 1,560 active in source) |
| Buying Guides Exported (`buying_guides.json`) | 250 (of 5,371 live in source) |
| Observed Median Price Span | $4.99 – $17,000.00 USD (median $119.83) |

## Category Coverage

| Category | Live Buying Guides | Active Product Entities |
| :--- | ---: | ---: |
| [Towing, Roof Racks & Cargo](https://cargearpicks.com/en/guides/towing-roof-racks-cargo) | 447 | 107 |
| [Transmission & Drivetrain Parts](https://cargearpicks.com/en/guides/car-transmission-drivetrain) | 424 | 282 |
| [Suspension, Steering & Brake Parts](https://cargearpicks.com/en/guides/car-suspension-steering-brakes) | 418 | 20 |
| [Engine, Exhaust & Fuel System Parts](https://cargearpicks.com/en/guides/car-engine-exhaust-parts) | 365 | 241 |
| [Car Electronics](https://cargearpicks.com/en/guides/car-electronics) | 352 | 91 |
| [Automotive Diagnostic Tools](https://cargearpicks.com/en/guides/automotive-diagnostic-tools) | 327 | 170 |
| [Garage & Shop Equipment](https://cargearpicks.com/en/guides/car-garage-equipment) | 315 | 39 |
| [Body, Interior & Hardware Parts](https://cargearpicks.com/en/guides/car-body-interior-hardware) | 265 | 24 |
| [Automotive Lighting](https://cargearpicks.com/en/guides/automotive-lighting) | 239 | 98 |
| [Electrical, Sensors & Switches](https://cargearpicks.com/en/guides/car-electrical-sensors-switches) | 226 | 29 |
| [Car Polishers & Compounds](https://cargearpicks.com/en/guides/car-polishers-compounds) | 216 | 13 |
| [Car Power](https://cargearpicks.com/en/guides/car-power) | 193 | 28 |

## Sample Benchmarked Products (`products.csv`)

| Product | Category | Observed Price Band (USD) | Active Offers | Key Specifications |
| :--- | :--- | :---: | ---: | :--- |
| NISSAN ALTIMA | Transmission & Drivetrain Parts | $342.00–$2,375.00 | 16 | MPN: 310203WX1D, 3WX1D; Type: Automatic Transmission; Condition and Options: AT / 3.5L (6 cylinder) / (MCVT); Conditions & Options: FWD 6 MONTH WARRANTY; Country/Region of Manufac… |
| Honda 08200-9008 | Transmission & Drivetrain Parts | $29.95–$167.95 | 15 | MPN: 08200-9008; Type: ATF DW-1; Configuration: Honda Dw-1 Automatic Transmission Fluid / 1 Quart / Pack Of 4; Container Type: Bottle; Country/Region of Manufacture: United States… |
| Chevrolet CORVETTE | Engine, Exhaust & Fuel System Parts | $2,370.25–$15,500.00 | 13 | MPN: 88984272; Type: Complete Assembly; Block Type: V; Body Type: Hatchback; Conditions & Options: 6.0L / MT; Country/Region of Manufacture: United States |
| Chevrolet CAMARO | Engine, Exhaust & Fuel System Parts | $60.99–$7,595.25 | 11 | Block Type: V; Body Type: Coupe; Conditions & Options: EBAY 33K MILES / 6.2L L99 ENGINE / NO; DescriptionPartCondition: 33k miles / Ran good / NO HARNESS / ECM / See pictures / vi… |
| Ford F150 | Engine, Exhaust & Fuel System Parts | $111.99–$3,399.99 | 9 | Type: Complete Assembly; MPN: 300; Block Type: V; Conditions & Options: 1; Country/Region of Manufacture: United States; Designation: Used |
| Nissan 999MP-CSHNS3 | Transmission & Drivetrain Parts | $44.00–$175.84 | 9 | MPN: 999MP-CSHNS3; Type: CVT Fluids; Country/Region of Manufacture: United States; Fluid: NS3 CVT Fluid; Fluid Interchange: 999MP-NS300P / 999MP-CV0NS3 / 999MP-CSHNS3; Package Qua… |
| Alpine ILX-W650 | Car Electronics | $139.99–$242.00 | 8 | MPN: ILXW650; Type: Digital Media Receiver (No CD); Country/Region of Manufacture: China; Features: Auxiliary Input / Bluetooth Ready / Equalizer / HD Radio Ready / Internet Radio… |
| Ford MUSTANG | Engine, Exhaust & Fuel System Parts | $115.99–$8,750.00 | 8 | MPN: GG398AA, FG596AA, FG397AA, FG398AA, FG3Z6007B, FG397BA, FG398BA, FG595AA, FR3Z7…; Type: Complete Assembly; Block Type: V; Body Type: Coupe; Country/Region of Manufacture: Uni… |
| Toyota Tacoma | Body, Interior & Hardware Parts | $39.99–$280.99 | 7 | MPN: OEM; Type: Seat Belt; Color: Gray; Country/Region of Manufacture: United States; Features: Easy Installation; Manufacturer Warranty: 1 Month |
| NISSAN ROGUE | Transmission & Drivetrain Parts | $741.97–$1,321.00 | 7 | MPN: 310203UX3E, 310203UX3E; Type: Automatic Transmission Assembly; Color: WHITE; Conditions & Options: 2.5L AWD TRANSMISSION 310203VX1D ***; Country/Region of Manufacture: Japan;… |

## Top Buying Guides by Search Demand (`buying_guides.json`)

| Buying Guide | Category | Monthly Search Demand | Active Offers |
| :--- | :--- | ---: | ---: |
| [Dash Camera](https://cargearpicks.com/en/guides/dash-cams/dash-camera) | Dash Cams | 282,400 | 86 |
| [Catalytic Converter](https://cargearpicks.com/en/guides/car-engine-exhaust-parts/catalytic-converter) | Engine, Exhaust & Fuel System Parts | 265,250 | 32 |
| [Nissan Kick](https://cargearpicks.com/en/guides/car-suspension-steering-brakes/nissan-kick) | Suspension, Steering & Brake Parts | 201,000 | 0 |
| [Nissan Versa](https://cargearpicks.com/en/guides/car-suspension-steering-brakes/nissan-versa) | Suspension, Steering & Brake Parts | 135,000 | 0 |
| [Truck Bed Cover](https://cargearpicks.com/en/guides/exterior-protection-accessories/truck-bed-cover) | Exterior Protection & Accessories | 99,040 | 20 |
| [Crankshaft Position Sensor](https://cargearpicks.com/en/guides/car-electrical-sensors-switches/crankshaft-position-sensor) | Electrical, Sensors & Switches | 74,000 | 3 |
| [Crank Position Sensor](https://cargearpicks.com/en/guides/car-electrical-sensors-switches/crank-position-sensor) | Electrical, Sensors & Switches | 74,000 | 0 |
| [Floor Jack](https://cargearpicks.com/en/guides/car-garage-equipment/floor-jack) | Garage & Shop Equipment | 67,290 | 22 |
| [Brake Caliper](https://cargearpicks.com/en/guides/car-suspension-steering-brakes/brake-caliper) | Suspension, Steering & Brake Parts | 67,130 | 51 |
| [Ceramic Coating](https://cargearpicks.com/en/guides/car-coatings-waxes/ceramic-coating) | Car Coatings, Waxes & Sealants | 67,060 | 59 |

## Files & Schema

### `products.csv`
Tabular benchmark of verified product entities (`1,200` rows):
- `entity_key`, `brand`, `model`, `canonical_name`: normalized product identity
- `category_key`, `category_name`: authoritative leaf category
- `offer_count`, `min_price_usd`, `median_price_usd`, `max_price_usd`, `currency`: real observed market offer statistics (empty when no active USD offer was recorded)
- `key_specs`: semicolon-delimited extracted technical specifications
- `guide_url`: live canonical reference page on `cargearpicks.com`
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

Released under **CC-BY-4.0**. If you use this dataset in research, RAG benchmarks, or price-intelligence tooling, please attribute [Car Gear Picks](https://cargearpicks.com/en).
