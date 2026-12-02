# Port Harcourt 2-Bedroom Hybrid Solar Connection & ROI Simulator

Interactive electrical schematic, load-management simulator, cost planner, and 10-year return estimator tailored to a Port Harcourt 2-bedroom residential hybrid solar installation.

**Live Simulator (GitHub Pages):** https://kelvinuduma.github.io/ph-solar-connection-simulator/

## Hardware Architecture Modeled

- **Hybrid Inverter:** `itel IPV-6K48UPRO` (6,000 W continuous / 12,000 VA 5s surge, 48 V DC nominal, single `27 A` MPPT rated `85-450 V` / `500 V` max Voc, `8,000 W` max PV input, Dual AC Output with Smart Load port, IP54, parallel up to 12 units)
- **Battery Cabinet:** `itel IPL-51200X` (`10.24 kWh`, `51.2 V 200 Ah` floor-standing LiFePO4, `6,000-8,000` cycles at 80% DoD, `200 A` max charge/discharge, CAN 2.0 / RS485 BMS)
- **Solar Array Presets (`620 W` Bifacial + Legacy `550 W` / `600 W`):**
  - `620 W Itel N-Type Bifacial (ISP-620W)`: modeled in `1S6` (`3.72 kWp`), **`1S8` (`4.96 kWp`, `398.4 V` Voc, `14.84 A` — recommended Phase 1 string with >84 V headroom below `500 V` max)**, `1S9` (`5.58 kWp`, `448.2 V` STC / `~467 V` dawn+tolerance — verify datasheet `Voc <= 50.0 V`), `2P6S` (`7.44 kWp`), and `2P8S` (`9.92 kWp`, `2 x 1S8` in Phase 2). Note: `2P` exceeds the single `27 A` MPPT (`29.7 A > 27 A`), so Phase 1 stays single-string `1S` with `620 W` modules.
  - Legacy `550 W M10` (`13.2 A`) and `600 W G12` (`17.5 A`) presets remain selectable for direct side-by-side comparison.
- **Dual AC Bus Split:**
  - **Main / Essential Bus:** `32 A MCB + 30 mA RCBO` (`6mm²`) serving lighting, bedroom fans (**toggleable between `2x DuraVolt DC/AC Tripod Fans` at `18-25 W` each vs `2x AC Ceiling Fans` at `~70 W` each**), Starlink, workstation, fridge, and freezer.
  - **Smart / Secondary Bus:** `40 A MCB + 40 A NO Contactor` (`10mm²`) serving bedrooms/parlour ACs and kitchen microwave with automatic off-grid SoC load shedding and inverter vs. fixed-speed compressor surge simulation.
- **Protection & Isolation:** `32 A 500 V DC MCB + Type II DC SPD`, `63 A AC MCB + SPD + 63 A MTS`, `200 A 2P DC MCCB` on `50mm²` flex battery leads, and a `16mm²` Protective Earth bus tied to a `2.4 m` copper earth rod (`< 5 Ohm`). Existing legacy 12 V AGM UPS equipment is kept strictly isolated.

## Capacity Expansion Roadmap & Editable Cost Planner

- **Phase 1 Recommended (`8x 620 W` + `2x DuraVolt`):** `1x IPV-6K48UPRO` + `1x IPL-51200X` + `8x 620 W` (`1S8`, `4.96 kWp`, `14.84 A`) + `2x DuraVolt DC/AC fans` (`₦4,072,000` on `PH Quote (Dec 2026)` excl. logistics)
- **PH Quote Comparison (`9x 620 W`):** `1x IPV-6K48UPRO` + `1x IPL-51200X` + `9x 620 W` (`1S9`, `5.58 kWp`, `448.2 V Voc` — tight headroom vs `500 V` max, `₦4,115,000` excl. logistics)
- **Phase 2 Dual-Bus (`16x 620 W`):** Expand to `2x parallel IPV-6K48UPRO` (`12 kW / 24 kVA`) + `2x IPL-51200X` (`20.48 kWh`) + `16x 620 W` (`2 x 1S8` across `2x MPPT`, zero `27 A` clipping)

Use the **PH Quote (Dec 2026)** vs **Conservative Baseline** buttons or edit any NGN unit cost, petrol price, generator runtime, PHED offset, energy inflation rate, or O&M reserve live inside `index.html`.
