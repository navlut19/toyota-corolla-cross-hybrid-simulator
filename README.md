# SA Toyota Corolla Cross 1.8 HEV — Closed-Loop Powertrain Simulator & Calibration

A physics-based, closed-loop longitudinal powertrain simulator and automated energy-management calibration study modeled on the **South African Toyota Corolla Cross 1.8 Hybrid Electric Vehicle (HEV)** (90 kW combined system output) in **MATLAB & Simulink / Simscape (R2026b)**.

---

## Project Overview

Hybrid electric vehicles rely on supervisory control logic to balance pure-electric driving, internal combustion engine (ICE) propulsion, regenerative braking, and battery State of Charge (SoC) sustainability.

This project models the coupled mechanical, electrical, and longitudinal vehicle dynamics of a 1,510 kg C-segment hybrid SUV across a **180 s (3.43 km) mixed South African suburban-to-freeway drive cycle** (0–120 km/h), then runs an automated parameter sweep across EV-to-Engine speed thresholds (20–90 km/h) to identify the charge-sustaining operating point.

---

## Repository Contents

* **README.md** — Project overview, system architecture, control strategy, and key calibration findings.
* **Hybrid_Sim.pdf** — Complete multi-page vector export of the Simulink/Simscape architecture, showing both the top-level 4-subsystem layout and the internal block wiring inside each subsystem.
* **sa_calibration_tradeoff.png** — Dual-axis calibration plot comparing equivalent fuel consumption (L/100 km) and final battery SoC (%) across EV speed thresholds from 20 km/h to 90 km/h.

*(Note: The underlying MATLAB initialisation/sweep scripts and Simulink `.slx` physical plant model are available upon request.)*

---

## System Architecture

The closed-loop simulator is organized into four modular subsystems (detailed in `Hybrid_Sim.pdf`):

1. **Driver Model**
   * Generates the target velocity profile (0–120 km/h over 180 s) and computes longitudinal wheel torque demand (`T_req`) via a closed-loop Proportional-Integral (PI) speed controller.
2. **Hybrid Control Unit (HCU)**
   * Supervisory state-machine logic allocating torque between the electric traction motor (`T_motor`), Atkinson-cycle engine (`T_engine`), and hydraulic friction brakes (`T_friction_brake`) based on vehicle speed (`v`), torque demand, and battery State of Charge (`SoC`):
   * **Mode 1 — Pure Electric Vehicle (EV) Drive:** Motor propels the vehicle silently when vehicle speed is below the EV-to-engine threshold (`v < v_ev_limit`) and battery charge is above the minimum threshold (`SoC > SoC_min`), with automatic engine kick-down assist during hard acceleration.
   * **Mode 2 — Hybrid Drive & SoC-Regulated Charging:** Engine powers the wheels above the EV speed threshold (`v_ev_limit`) while applying smart SoC-dependent generator charging (+35 Nm below 58%, +10 Nm between 58%–65%, and 0 Nm above 65%).
   * **Mode 3 — Regenerative & Hydraulic Braking:** Captures 85% of braking torque via motor regeneration (up to motor torque limits while `SoC < 85%`), blending mechanical disc brakes for the remainder.
3. **Powertrain and Glider (Simscape Physical Plant)**
   * Models rotational wheel-axle inertia, ideal torque actuators, and non-linear longitudinal road loads: aerodynamic drag (`F_d = 0.5 * rho * Cd * A * v^2`, using air density `rho`, drag coefficient `Cd`, and frontal area `A`) and rolling resistance (`F_r = C_rr * m * g`, using rolling resistance coefficient `C_rr`, vehicle mass `m`, and gravitational acceleration `g`).
4. **Battery and Fuel Tracker**
   * Integrates electromechanical power flow into a 1.3 kWh Nickel-Metal Hydride / Lithium-ion (NiMH/Li-ion) hybrid battery pack model and maps engine power to an Atkinson-cycle Brake Specific Fuel Consumption (BSFC) curve (~225 g/kWh plus 0.12 g/s idle baseline).

---

## Key Calibration Findings

| Operating Regime | EV Threshold | Fuel Consumption | Final Battery SoC (Target: 60%) | Behavior |
| :--- | :---: | :---: | :---: | :--- |
| **Low-Speed Engine Bias** | 20–60 km/h | 5.7–6.0 L/100 km | 66.0%–68.5% | Early ICE engagement builds battery reserve at the cost of higher fuel burn. |
| **Charge-Sustaining Optimum** | **80 km/h** | **~4.9 L/100 km** | **~60.2%** | Net-zero battery depletion matching real-world Corolla Cross 1.8 HEV efficiency. |
| **High-Speed EV Bias** | 90 km/h | ~3.9 L/100 km | ~52.8% | Lower short-trip fuel burn, but depletes battery reserve (charge-depleting). |
