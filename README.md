# UAE Fleet Fuel & NetZero Carbon Cost Optimizer

**NG Advisory Co.** | *Author: Guma Adolf, Founder & Lead Data Architect (`guma.adolf.da@gmail.com`)*

A modular two-notebook analytics project quantifying baseline **CO2e emissions**, **diesel spend**, and **decarbonization scenario trade-offs** across five major UAE freight corridors using **113,097** logistics records and **DEFRA 2026** conversion factors.

---

## Repository Structure

- **`01_p1_fleet_netzero_plan_analyze.ipynb`** — Data audit, DEFRA 2026 factor locking, corridor baseline aggregation, composite priority ranking (Carbon 45% | Fuel 35% | Risk 20%), and mode-shift sensitivity.
- **`02_p1_fleet_netzero_construct_simulator.ipynb`** — Multi-scenario optimization simulator (fleet right-sizing, bio-blend adoption, and route consolidation) with bio-blend fuel price-premium stress testing.
- **`artifacts/`** — Locked summary CSV tables and executive markdown exports.
- **`artifacts/charts/`** — Standalone presentation-ready PNG visualizations.

---

## Key Baseline Findings (Notebook 1)

- **Scope:** 113,097 logistics records mapped across 5 UAE freight corridors using **DEFRA 2026** factors:
  - Mineral Diesel: `3,203.91 kg CO2e/tonne` | Bio-Blend Diesel: `3,104.16 kg CO2e/tonne`
  - Average HGV (`col 3`): `0.89743 kg CO2e/km` | Average Rigid (`col 3`): `0.84606 kg CO2e/km`
- **Total Baseline:** **8,346.42 t CO2e** | **9,374,758.85 AED** estimated diesel spend
- **Corridor Priority Ranking (Carbon 45% | Fuel 35% | Risk 20%):**
  1. `Dubai (Al Quoz) → Fujairah Port` (128 km) — **0.867** | 2,583.11 t CO2e | 2.90M AED
  2. `Sharjah Industrial → Ras Al Khaimah` (95 km) — **0.525** | 1,956.11 t CO2e | 2.20M AED
  3. `Jebel Ali (JAFZA) → Khalifa Port (Abu Dhabi)` (88 km) — **0.491** | 1,781.97 t CO2e | 2.00M AED
  4. `Jebel Ali (JAFZA) → Sharjah Industrial` (62 km) — **0.417** | 1,258.48 t CO2e | 1.41M AED
  5. `Khalifa Port (Abu Dhabi) → Mussafah Industrial` (38 km) — **0.000** | 766.76 t CO2e | 0.86M AED

![Baseline Corridor Emissions](artifacts/charts/p1_corridor_baseline_co2e.png)
![Corridor Priority Ranking](artifacts/charts/p1_priority_ranking.png)

---

## Multi-Scenario Simulator Results (Notebook 2)

| Scenario | CO2e (t) | CO2e Saved (t) | Reduction (%) | Diesel Cost (AED) | Savings vs. Base (AED) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Baseline (100% HGV Mineral)** | 8,346.42 | 0.00 | 0.00% | 9,374,758.85 | 0.00 |
| **S1: 20% Right-Sizing (HGV→Rigid)** | 8,250.87 | 95.55 | 1.14% | 9,267,434.30 | 107,324.55 |
| **S2: 35% Rigid + 50% Bio + 5% KM Cut** | 7,649.29 | 697.13 | 8.35% | 8,727,593.84 | 647,165.01 |
| **S3: NetZero Push (50% Rigid + 100% Bio + 10% KM Cut)** | 7,069.62 | 1,276.80 | 15.30% | 8,195,802.72 | 1,178,956.13 |

### Bio-Blend Price-Premium Stress Test (Net AED Saved vs. Baseline)

| Scenario | 0% Premium | 5% Premium | 10% Premium |
| :--- | :---: | :---: | :---: |
| **S1 (No Bio-Blend)** | 107,324.55 | 107,324.55 | 107,324.55 |
| **S2 (50% Bio-Blend)** | 647,165.01 | 428,975.16 | 210,785.32 |
| **S3 (100% Bio-Blend)** | 1,178,956.13 | 769,165.99 | 359,375.85 |

![Scenario Emissions Comparison](artifacts/charts/p1_scenario_emissions_co2e.png)
![Scenario Diesel Savings](artifacts/charts/p1_scenario_diesel_savings_aed.png)

---

## Key Strategic Takeaway

- **High-Leverage Pilot:** Under **S3**, `Dubai (Al Quoz) → Fujairah Port` alone captures **395.15 t CO2e** and **364,871.18 AED** in savings. Focusing on just the top two corridors (`Dubai → Fujairah` + `Sharjah → Ras Al Khaimah`) delivers **694.39 t CO2e** (>54% of total S3 abatement) and **641,177.49 AED**.
- **Inflation Resilience:** Even with a **10% bio-blend price premium**, **S3** remains net-positive by **359,375.85 AED** while cutting **15.30%** of fleet emissions.

---

## Notes & Methodology

- Scenario levers (right-sizing %, bio-blend %, km consolidation %) are parameterized business-case assumptions designed for executive "what-if" modeling.
- Custom regional expansions (e.g., West Africa, Central Africa, or KSA port/terminal movements and feeder-vessel contingencies) are scoped separately under **NG Advisory Co.**

---

## How to Run Locally

```bash
pip install pandas numpy matplotlib
