# Limassol Hotel HVAC EnergyPlus Simulation Dataset

**High-fidelity EnergyPlus simulation results for a large hotel under five
fixed chilled-water supply setpoints, using real Mediterranean weather.**

Released as open data to support research in HVAC control, building
energy modelling, and data-driven optimization of chiller operation.

**License:** [CC0 1.0 Universal](LICENSE) — public domain, no attribution required.

---

## Why this exists

Most HVAC optimization research is bottlenecked by the lack of publicly
available simulation datasets with multiple control strategies run against
the same building and weather. Without a shared reference, it is hard to
compare algorithms, reproduce published results, or train new models.

This dataset provides five fixed-setpoint baselines on the same building
and weather file. Researchers can benchmark their own controllers against
these baselines to measure energy savings and comfort performance.

---

## What's in this dataset

### Simulation results — [`data/`](data/)

| File | Strategy | Rows | Avg room temp |
| --- | --- | --- | --- |
| [`baseline_12C_results.csv`](data/baseline_12C_results.csv) | Constant 12°C CW setpoint | 4,440 | 23.00°C |
| [`baseline_14C_results.csv`](data/baseline_14C_results.csv) | Constant 14°C CW setpoint | 4,440 | 23.03°C |
| [`baseline_16C_results.csv`](data/baseline_16C_results.csv) | Constant 16°C CW setpoint | 4,440 | 23.13°C |
| [`baseline_18C_results.csv`](data/baseline_18C_results.csv) | Constant 18°C CW setpoint | 4,440 | 23.36°C |
| [`baseline_20C_results.csv`](data/baseline_20C_results.csv) | Constant 20°C CW setpoint | 4,440 | 24.16°C |

All five runs share identical weather, identical building geometry and
envelope, identical occupancy schedule, identical thermostat set-back,
and identical chiller plant configuration. **The only thing that differs
is the chilled-water supply setpoint.**

**Coverage window:** 21 August – 31 October 2025 (72 days of the hot
Mediterranean shoulder season), reported at approximately hourly cadence.

### Building model and weather — [`building/`](building/)

| File | Description |
| --- | --- |
| [`RefBldgLargeHotel2004.idf`](building/RefBldgLargeHotel2004.idf) | DOE Commercial Reference Building – Large Hotel (ASHRAE 90.1-2004 vintage). ~5,500 m², 6 floors, 196 rooms, mixed-use core. Public-domain U.S. Department of Energy model. |
| [`limassol_2024.epw`](building/limassol_2024.epw) | Weather year 2024 for Limassol, Cyprus. Built from Open-Meteo ERA5 reanalysis (public). |
| [`limassol_2025.epw`](building/limassol_2025.epw) | Weather year 2025 used for the simulation runs in this dataset. Built from Open-Meteo ERA5 reanalysis (public). |

---

## Quick start

```python
import pandas as pd

b12 = pd.read_csv("data/baseline_12C_results.csv", parse_dates=["timestamp"])
b20 = pd.read_csv("data/baseline_20C_results.csv", parse_dates=["timestamp"])

print("12C total HVAC kWh:", b12['hvac_total_kw'].sum())
print("20C total HVAC kWh:", b20['hvac_total_kw'].sum())

# Compare room temperatures
import matplotlib.pyplot as plt
plt.figure(figsize=(12, 4))
plt.plot(b12['timestamp'], b12['room_temp_c'], label='12C setpoint', alpha=0.7)
plt.plot(b20['timestamp'], b20['room_temp_c'], label='20C setpoint', alpha=0.7)
plt.axhspan(22.5, 25.0, alpha=0.15, color='green', label='Comfort band')
plt.ylabel("Room temperature (C)")
plt.legend()
plt.tight_layout()
plt.show()
```

You need only `pandas` and `matplotlib`. The CSV files are self-contained.

---

## Data dictionary — CSV columns

All five simulation CSVs share the same 15 columns.

| Column | Type | Units | Description |
| --- | --- | --- | --- |
| `timestamp` | datetime | local time | EnergyPlus reporting timestamp. Approximately hourly (median 60 min) with some jitter due to internal timestep alignment. |
| `room_temp_c` | float | °C | Representative conditioned zone (mid-floor guest room) air temperature. |
| `outdoor_temp_c` | float | °C | Outdoor dry-bulb temperature from the EPW. |
| `chiller_setpoint_c` | float | °C | Commanded chilled-water supply setpoint for the current hour. Constant within each CSV file. |
| `solar_w_m2` | float | W/m² | Global horizontal solar irradiance from the EPW. |
| `power_kw` | float | kW | Whole-building electrical power. |
| `room_humidity_perc` | float | % | Zone relative humidity. |
| `chiller_mode` | string | — | Reported chiller operating mode (`on`, `off`, `modulating`, ...). |
| `zone_cooling_w` | float | W | Sensible cooling delivered to the zone by the fan-coil unit. |
| `hvac_total_kw` | float | kW | Total HVAC electrical power including chiller, pumps, and fans. |
| `cw_supply_temp_actual_c` | float | °C | Chilled-water supply temperature measured at the plant outlet (may differ slightly from the setpoint due to plant dynamics). |
| `chiller_kw` | float | kW | Chiller compressor electrical power. |
| `pump_kw` | float | kW | Chilled-water loop pump electrical power. |
| `fan_kw` | float | kW | Fan-coil and DOAS fan electrical power. |
| `month` | int | 1-12 | Calendar month, for convenience. |

---

## Simulation methodology

### Building
* **Model.** U.S. Department of Energy Commercial Reference Building – *Large Hotel* (ASHRAE 90.1-2004 vintage). 6 storeys, approximately 5,500 m² conditioned floor area, 196 guest rooms, restaurants, spa, and laundry on the core floors.
* **HVAC.** Central chilled-water plant feeding fan-coil units in the guest rooms and DOAS air handlers on the core floors.

### Weather
* **Source.** Open-Meteo ERA5 reanalysis archive for Limassol, Cyprus.
* **Year used for simulation:** 2025.

### Control strategies
Each CSV represents a different fixed chilled-water supply setpoint
(12, 14, 16, 18, or 20°C), locked for the entire simulation window.
The thermostat inside each room fan-coil calls for cooling as usual,
but the water arriving at the coil is always at the chosen temperature.
This reproduces how many real hotel operators run their plant: pick a
value at the start of the cooling season and leave it.

### Reproducibility
* All five runs were produced with **EnergyPlus 23.2.0** on Ubuntu 22.04.
* The `RefBldgLargeHotel2004.idf` file and the matching
  `limassol_2025.epw` weather file are included so researchers can
  re-run any scenario and reproduce the numbers exactly, or plug in
  their own control strategy and compare against the five baselines.

---

## Suggested use cases

* **Benchmark HVAC control algorithms.** The five fixed baselines give
  you a span of energy/comfort trade-offs. A good controller should
  beat the best fixed baseline on energy while staying inside the
  comfort band.
* **Train supervised HVAC response models.** Paired
  `(room_temp_c, outdoor_temp_c, solar_w_m2, chiller_setpoint_c) →
  next_room_temp_c` and `(...) → hvac_total_kw` make natural
  regression targets for building response models.
* **Study comfort vs energy trade-offs.** Compare how each fixed
  setpoint manages the comfort band under varying weather conditions.
* **Educational material for building-energy courses.** A small, clean
  dataset with known physics and a clear structure.

---

## How to cite

Attribution is not required. If you would like to credit the dataset,
a plain-text citation such as *"Limassol Hotel HVAC EnergyPlus
Simulation Dataset"* is sufficient.

---

## Licence

Released into the public domain under
[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).
You are free to copy, modify, distribute, and use the data and
accompanying EnergyPlus model files for any purpose — commercial or
otherwise — without asking permission, without paying, and without
attribution. The dataset is provided *as is* with no warranty.

---

## Acknowledgement

This work was carried out as part of the SEMDR project (Smart Energy Management & Demand Response Capabilities for Sustainable Industry, COM-CONCEPT-ENERGY/0624/0160), implemented within the framework of the Cyprus Recovery and Resilience Plan "Cyprus tomorrow" with funding from the European Union — NextGenerationEU, through the Research and Innovation Foundation.
