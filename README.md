# Port Harcourt 2-Bedroom Hybrid Solar Connection & ROI Simulator

Interactive electrical schematic, load-management simulator, cost planner, and 10-year return estimator tailored to a Port Harcourt 2-bedroom residential hybrid solar installation.

**Live Simulator (GitHub Pages):** https://kelvinuduma.github.io/ph-solar-connection-simulator/

## Hardware Architecture Modeled

- **Hybrid Inverter:** `itel IPV-6K48UPRO` (6,000 W continuous / 12,000 VA 5s surge, 48 V DC nominal, single `27 A` MPPT rated `85-450 V` / `500 V` max Voc, `8,000 W` max PV input, Dual AC Output with Smart Load port, IP54, parallel up to 12 units)
- **Battery Cabinet:** `itel IPL-51200X` (`10.24 kWh`, `51.2 V 200 Ah` floor-standing LiFePO4, `6,000-8,000` cycles at 80% DoD, `200 A` max charge/discharge, CAN 2.0 / RS485 BMS)
- **Dual AC Bus Split:**
  - **Main / Essential Bus:** `32 A MCB + 30 mA RCBO` (`6mm²`) serving lighting, fans, Starlink, workstation, fridge, and freezer.
  - **Smart / Secondary Bus:** `40 A MCB + 40 A NO Contactor` (`10mm²`) serving bedrooms/parlour ACs and kitchen microwave with automatic off-grid SoC load shedding and inverter vs. fixed-speed compressor surge simulation.
- **Protection & Isolation:** `32 A 500 V DC MCB + Type II DC SPD`, `63 A AC MCB + SPD + 63 A MTS`, `200 A 2P DC MCCB` on `50mm²` flex battery leads, and a `16mm²` Protective Earth bus tied to a `2.4 m` copper earth rod (`< 5 Ohm`). Existing legacy 12 V AGM UPS equipment is kept strictly isolated.

## Capacity Expansion Roadmap & Editable Cost Planner

- **Phase 1 Starter:** `1x IPV-6K48UPRO` + `1x IPL-51200X` + `8x 550 W M10` (`1S8`, `4.40 kWp`)
- **Phase 1.5 PV Boost:** Expand to `12x 550 W M10` (`2P6S`, `6.60 kWp`, `26.4 A <= 27 A` MPPT ceiling) to strengthen rainy-season daytime yield
- **Phase 2 Dual-Bus:** Expand to `2x parallel IPV-6K48UPRO` (`12 kW / 24 kVA`) + `2x IPL-51200X` (`20.48 kWh`) + `12x 550 W M10` (`2x MPPT`)

All NGN unit costs, petrol prices, generator runtime hours, PHED Band A offsets, energy inflation rates, and annual maintenance reserves can be edited live inside `index.html`.
