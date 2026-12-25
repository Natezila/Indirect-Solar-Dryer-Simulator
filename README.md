# Indirect-Solar-Dryer-Simulator
# Indirect Solar Dryer vs. Open-Sun Drying Simulator

An interactive web-based simulator comparing an indirect solar dryer with open-sun drying for sliced tomatoes using a parametric heat-transfer and thin-layer drying kinetics model.

## Features

- **Experimental Parameter Controls:** Adjust sky condition, absorber material, transparent cover, collector tilt angle, tomato slice thickness, fresh tray loading mass, and peak ambient shade temperature.
- **Cost Estimator (ETB):** Estimate the amortized drying cost per kilogram of fresh tomatoes based on build cost and lifetime dryer runs.
- **Live KPI Dashboard:** View peak chamber temperature, temperature gain over shade, minimum chamber relative humidity (RH), time to reach 15% wet-basis moisture, and amortized cost.
- **Interactive Charts:**
  - Wet-basis moisture content (%) vs. active solar hours (with a 15% safe storage target line).
  - Diurnal temperature profile (09:00–17:00) comparing chamber, open-sun, and shade temperatures.
- **CSV Export:** Download simulated hourly data (`solar_dryer_simulation.csv`) for further analysis.

## How to Run

1. Download or clone this repository.
2. Open `index.html` in any modern web browser. No installation or build step is required.

## Core Equations

- **Wet-Basis Moisture Content:** `MC_wb (%) = ((m_w - m_d) / m_w) × 100`
- **Drying Rate:** `Drying Rate (g/h) = (m_start - m_end) / Δt`
- **Temperature Elevation:** `ΔT (°C) = T_chamber - T_shade`

## License

MIT License
