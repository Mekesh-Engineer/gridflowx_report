# CHAPTER 4: MODELLING AND SIMULATION

## 4.1 Simulation Environment and Parameters

To validate the electro-thermal behavior, power electronics transients, dynamic power flows, and supervisory control logic of the GridFlowX microgrid prior to physical prototype commissioning, a high-fidelity numerical simulation model was developed in **MATLAB R2024b / Simulink** using the **Simscape Electrical Specialized Power Systems** library (`gridflowx_microgrid.slx`).

The simulation model captures the multi-domain dynamics of a hybrid DC microgrid comprising a 20 W monocrystalline photovoltaic generation stage with Perturb and Observe (P&O) Maximum Power Point Tracking (MPPT), a 12.0 V, 10 Ah Lithium-ion / LiFePO4 Battery Energy Storage System (BESS) governed by a non-linear Shepherd electrochemical equivalent circuit, a single-phase AC utility grid intertie emulated through a step-down transformer and silicon bridge rectifier, an active 12 V DC common distribution bus with low-ESR capacitive filtering, a 3-tier prioritized dynamic resistive load bank, an autonomous Stateflow Finite State Machine (FSM) supervisory controller, and an online ASTM E1049-85 Rainflow cycle-counting battery degradation evaluator.

![Figure 4.1 Top-Level MATLAB/Simulink Microgrid System Simulation Schematic](../image/matlab/diagrams/00_gridflowx_top_level_system.svg)  
_Figure 4.1: Top-Level MATLAB/Simulink Microgrid System Simulation Schematic_

The simulation operates using a variable-step numerical solver (`ode23t` / moderately stiff trapezoidal rule) with a maximum step size $\Delta t_{\text{max}} = 10\ \mu\text{s}$ to capture fast semiconductor switching transients while enabling 24-hour continuous quasi-steady-state dispatch evaluation. Table 4.1 summarizes the key physical ratings, component specifications, and numerical parameters configured in the Simulink simulation environment.

**Table 4.1: Microgrid Simulation Parameters and Subsystem Ratings**

| Subsystem / Domain           | Parameter Identifier        |        Mathematical Symbol        | Configured Simulation Value                                               |
| :--------------------------- | :-------------------------- | :-------------------------------: | :------------------------------------------------------------------------ |
| **Simulation Engine**        | Simulink Model Name         |                 —                 | `gridflowx_microgrid.slx`                                                 |
|                              | Numerical Solver Type       |                 —                 | `ode23t` (Trapezoidal Rule / Moderately Stiff)                            |
|                              | Max / Min Time Step Size    |    $\Delta t_{\text{max/min}}$    | $10\ \mu\text{s} \ / \ 0.1\ \mu\text{s}$                                  |
|                              | Total Simulation Horizon    |                $T$                | $24.0\text{ hours}$ ($86,400\text{ s}$)                                   |
| **Solar Photovoltaic Array** | Nominal Peak Power          |          $P_{\text{mp}}$          | $20.0\text{ W}$ (@ $1000\text{ W/m}^2, 25^\circ\text{C}$)                 |
|                              | Voltage at Maximum Power    |          $V_{\text{mp}}$          | $18.0\text{ V DC}$                                                        |
|                              | Current at Maximum Power    |          $I_{\text{mp}}$          | $1.11\text{ A DC}$                                                        |
|                              | Open-Circuit Voltage        |          $V_{\text{oc}}$          | $21.6\text{ V DC}$                                                        |
|                              | Short-Circuit Current       |          $I_{\text{sc}}$          | $1.28\text{ A DC}$                                                        |
|                              | Diode Ideality Factor       |                $A$                | $1.30$                                                                    |
|                              | Series / Shunt Resistance   |          $R_s / R_{sh}$           | $0.28\ \Omega / 1250\ \Omega$                                             |
| **MPPT DC-DC Converter**     | Converter Topology          |                 —                 | Synchronous Buck Converter                                                |
|                              | Switching Frequency         |          $f_{\text{sw}}$          | $20.0\text{ kHz}$                                                         |
|                              | Tracking Algorithm          |                 —                 | Perturb & Observe (P&O, $\Delta D = 0.5\%$, $f = 1\text{ kHz}$)           |
| **Battery Storage (BESS)**   | Cell Chemistry              |                 —                 | Lithium-ion (LiFePO4 / NMC equivalent)                                    |
|                              | Nominal Pack Voltage        |       $V_{\text{batt,nom}}$       | $12.0\text{ V DC}$ (Operating range: $9.6\text{--}12.6\text{ V}$)         |
|                              | Rated Storage Capacity      |         $Q_{\text{nom}}$          | $10.0\text{ Ah}$ ($120.0\text{ Wh}$)                                      |
|                              | Internal Series Resistance  |      $R_{\text{int}}$ / ESR       | $25.0\text{ m}\Omega$                                                     |
|                              | Coulombic Efficiency        |       $\eta_{\text{coul}}$        | $98.0\%$ (Charge/Discharge)                                               |
|                              | Round-Trip Efficiency       |        $\eta_{\text{rt}}$         | $96.00\%$                                                                 |
|                              | Allowable SoC Range         |        $\text{SoC}$ Bounds        | $15.0\% \le \text{SoC} \le 100.0\%$ (Active: $41.8\%\text{--}85.0\%$)     |
| **AC Utility Grid Intertie** | Secondary Grid Voltage      |       $V_{\text{grid,ac}}$        | $12.0\text{ V AC RMS}$ ($50.0\text{ Hz}$)                                 |
|                              | Rectifier Topology          |                 —                 | Single-Phase Full-Wave Silicon Bridge (W10 Model)                         |
|                              | Forward Diode Drop          |               $V_F$               | $0.85\text{ V}$ per diode                                                 |
| **Common DC Power Bus**      | Nominal Bus Voltage         |         $V_{\text{bus}}$          | $12.0\text{ V DC}$ (Regulated $\pm 5\%$)                                  |
|                              | Bus Capacitance             |         $C_{\text{bus}}$          | $2200\ \mu\text{F}, 25\text{ V}$ (Low-ESR Electrolytic)                   |
|                              | Peak Voltage Ripple Target  |      $\Delta V_{\text{bus}}$      | $\le 8.33\%$ ($\le 1.0\text{ V}$, Measured: $2.00\%$)                     |
| **3-Tier Load Resistors**    | Tier 1 (Critical Load)      |        $R_{\text{load,1}}$        | $50.0\ \Omega$ ($2.88\text{ W}$, 100.00% Uptime Invariant)                |
|                              | Tier 2 (High-Priority Load) |        $R_{\text{load,2}}$        | $25.0\ \Omega$ ($5.76\text{ W}$, Essential Appliances)                    |
|                              | Tier 3 (Sheddable Load)     |        $R_{\text{load,3}}$        | $12.0\ \Omega / 6.0\ \Omega$ ($12.0\text{ W} / 24.0\text{ W}$ Deferrable) |
| **Supervisory Controller**   | Stateflow Loop Frequency    |         $f_{\text{ctrl}}$         | $10.0\text{ Hz}$ ($\Delta t = 100\text{ ms}$)                             |
|                              | State Transition Hysteresis | $\Delta \text{SoC}_{\text{hyst}}$ | $10.0\%$ (Anti-Chattering)                                                |

---

## 4.2 Solar PV and MPPT Model

### 4.2.1 PV Array Mathematical Model

The solar generation subsystem models a 20 W monocrystalline photovoltaic panel using the standard single-diode five-parameter equivalent circuit shown in Figure 4.2.

![Figure 4.2 Solar Photovoltaic Generation and P&O MPPT Subsystem Schematic](../image/matlab/diagrams/01_sub_pv_generation.svg)  
_Figure 4.2: Solar Photovoltaic Generation and P&O MPPT Subsystem Schematic_

The current–voltage ($I\text{-}V$) relationship is governed by:

$$I_{pv} = I_{ph} - I_0 \left[ \exp\left( \frac{q(V_{pv} + I_{pv} R_s)}{A k T_{cell}} \right) - 1 \right] - \frac{V_{pv} + I_{pv} R_s}{R_{sh}}$$

where:

- $I_{ph}$ is the light-generated photocurrent (A), proportional to global horizontal solar irradiance $G(t)$:
  $$I_{ph} = \left[ I_{sc,n} + K_I (T_{cell} - T_{ref}) \right] \frac{G}{G_{ref}}$$
- $I_0$ is the diode reverse saturation current (A):
  $$I_0 = I_{0,n} \left( \frac{T_{cell}}{T_{ref}} \right)^3 \exp\left[ \frac{q E_g}{A k} \left( \frac{1}{T_{ref}} - \frac{1}{T_{cell}} \right) \right]$$
- $q = 1.602 \times 10^{-19}\text{ C}$ is the elementary electron charge,
- $k = 1.381 \times 10^{-23}\text{ J/K}$ is Boltzmann's constant,
- $T_{cell}$ is the absolute p-n junction temperature (K),
- $E_g = 1.12\text{ eV}$ is the bandgap energy of monocrystalline silicon,
- $A = 1.30$ is the diode ideality factor,
- $R_s = 0.28\ \Omega$ is the internal series resistance, and $R_{sh} = 1250\ \Omega$ is the parallel shunt resistance.

### 4.2.2 Irradiance Modelling and MPPT Control

Under ambient conditions, the cell temperature $T_{cell}$ varies dynamically with solar irradiance $G$ and ambient temperature $T_{amb}$ according to the Nominal Module Operating Temperature (NMOT) relationship:

$$T_{cell} = T_{amb} + \left( \frac{\text{NMOT} - 20^\circ\text{C}}{800\text{ W/m}^2} \right) G$$

To extract the maximum available power under changing irradiance and temperature trajectories, a high-speed Perturb and Observe (P&O) MPPT tracking block continuously samples instantaneous panel terminal voltage $V_{pv}(k)$ and current $I_{pv}(k)$, computing instantaneous power $P_{pv}(k) = V_{pv}(k) \times I_{pv}(k)$. The perturbation logic adjusts the converter duty cycle $D(k)$:

$$D(k) = \begin{cases} D(k-1) + \Delta D, & \text{if } \Delta P_{pv} \times \Delta V_{pv} > 0 \\ D(k-1) - \Delta D, & \text{if } \Delta P_{pv} \times \Delta V_{pv} < 0 \end{cases}$$

where $\Delta D = 0.005$ ($0.5\%$ step size) executed at $1\text{ kHz}$. A saturation limiter enforces $0.05 \le D \le 0.95$, preventing converter instability.

---

## 4.3 Battery Energy Storage System Model

### 4.3.1 Battery Equivalent Circuit and SOC Estimation

The Lithium-ion Battery Energy Storage System (BESS) subsystem, illustrated in Figure 4.3, is implemented using the non-linear Shepherd electrochemical equivalent circuit model.

![Figure 4.3 Lithium-Ion Battery Energy Storage System (BESS) Subsystem Schematic](../image/matlab/diagrams/02_sub_bess_battery.svg)  
_Figure 4.3: Lithium-Ion Battery Energy Storage System (BESS) Subsystem Schematic_

The terminal voltage during discharge ($i_{\text{batt}} > 0$) is expressed as:

$$V_{\text{batt,dis}} = E_0 - K \left( \frac{Q}{Q - it} \right) i^* - K \left( \frac{Q}{Q - it} \right) it + A \exp(-B \cdot it) - R_{\text{int}} \cdot i_{\text{batt}}$$

and during charging ($i_{\text{batt}} < 0$) as:

$$V_{\text{batt,chg}} = E_0 - K \left( \frac{Q}{it + 0.1 Q} \right) i^* - K \left( \frac{Q}{Q - it} \right) it + A \exp(-B \cdot it) - R_{\text{int}} \cdot i_{\text{batt}}$$

where $E_0 = 12.82\text{ V}$ is the open-circuit voltage, $K = 0.0085\text{ V}$ is the polarization constant, $Q = 10.0\text{ Ah}$ is nominal capacity, $it = \int i_{\text{batt}} dt$ is extracted charge ($\text{Ah}$), $A = 0.95\text{ V}$ is exponential zone amplitude, $B = 2.45\ (\text{Ah})^{-1}$ is exponential zone time constant inverse, $i^*$ is filtered low-frequency current, and $R_{\text{int}} = 25\text{ m}\Omega$ is the internal series resistance.

The instantaneous State of Charge ($\text{SoC}$) is computed continuously via Coulomb counting:

$$\text{SoC}(t) = \text{SoC}(t_0) - \frac{1}{Q_{\text{nom}}} \int_{t_0}^t \eta_{\text{coul}} i_{\text{batt}}(\tau) d\tau \times 100\%$$

where $\eta_{\text{coul}} = 0.98$ for charging ($i_{\text{batt}} < 0$) and $\eta_{\text{coul}} = 1.00$ for discharging ($i_{\text{batt}} > 0$).

### 4.3.2 Battery Thermal and Degradation Analysis

The battery charger executes an automated 2-stage Constant-Current Constant-Voltage (CC-CV) charging profile:

1. **Constant-Current (CC) Stage:** Charges at a fixed bulk rate $I_{\text{chg}} = 1.5\text{ A}$ until terminal voltage reaches the absorption setpoint $V_{\text{abs}} = 12.60\text{ V}$.
2. **Constant-Voltage (CV) Stage:** Clamps voltage at $12.60\text{ V}$, letting current taper exponentially until $I_{\text{chg}} < 0.10\text{ A}$ (Float Transition).

The thermal behavior of the cell is modeled via a lumped-parameter first-order thermal network:

$$C_{\text{th}} \frac{d T_{\text{batt}}}{dt} = I_{\text{batt}}^2 R_{\text{int}} - \frac{T_{\text{batt}} - T_{\text{amb}}}{R_{\text{th}}}$$

where thermal capacitance $C_{\text{th}} = 120.0\text{ J/K}$ and thermal resistance to ambient $R_{\text{th}} = 4.2\text{ K/W}$.

#### Rainflow Cycle Counting Degradation Model:

To evaluate long-term electrochemical capacity fade, an online ASTM E1049-85 Rainflow Cycle Counting algorithm extracts discrete half-cycles and full-cycles from continuous $\text{SoC}(t)$ trajectories. Cumulative capacity degradation $\Delta C_{\text{deg}}$ is computed using the Wöhler-Miner linear damage accumulation rule:

$$\Delta C_{\text{deg}} = \sum_{j=1}^{M} \frac{1}{N_{\text{fail}}(\text{DoD}_j, T_j, \bar{\text{SoC}}_j)}$$

where cycle life to failure $N_{\text{fail}}$ under depth of discharge $\text{DoD}_j$, cell temperature $T_j$, and average state of charge $\bar{\text{SoC}}_j$ is given by the modified Arrhenius-power law:

$$N_{\text{fail}} = N_0 \left( \frac{\text{DoD}_j}{\text{DoD}_0} \right)^{-k_{\text{DoD}}} \exp\left[ \frac{E_a}{R} \left( \frac{1}{T_j} - \frac{1}{T_{\text{ref}}} \right) \right] \cdot f(\bar{\text{SoC}}_j)$$

with $N_0 = 2000\text{ cycles}$ at $\text{DoD}_0 = 80\%$, $k_{\text{DoD}} = 1.45$, and activation energy $E_a = 31.4\text{ kJ/mol}$.

---

## 4.4 Grid Interface and DC Bus Model

### 4.4.1 Grid Interface, Rectifier and DC Bus

Figure 4.4 shows the AC utility grid interface subsystem, which converts single-phase AC utility mains into a regulated DC power source for the common microgrid bus.

![Figure 4.4 AC Utility Grid Interface, Step-Down Transformer, and Rectifier Subsystem Schematic](../image/matlab/diagrams/03_sub_ac_grid_rectifier.svg)  
_Figure 4.4: AC Utility Grid Interface, Step-Down Transformer, and Rectifier Subsystem Schematic_

The AC grid feed is modeled as an ideal single-phase voltage source ($230\text{ V AC RMS}, 50\text{ Hz}$) coupled to an isolation step-down transformer ($230\text{ V} \to 12\text{ V AC RMS}$). The secondary output feeds an uncontrolled full-wave silicon bridge rectifier (W10 bridge model) with forward diode conduction voltage $V_F = 0.85\text{ V}$.

The rectified pulsating DC output is smoothed by a parallel reservoir inductor-capacitor ($LC$) filter before coupling to the common DC bus through the grid contactor relay switch ($S_3$).

#### Common DC Distribution Bus Dynamics:

The common 12 V DC microgrid bus interconnects all generation sources, energy storage, and load circuits, as depicted in Figure 4.5.

![Figure 4.5 Multi-Tier Prioritized Dynamic Load Bank and DC Bus Subsystem Schematic](../image/matlab/diagrams/04_sub_dc_bus_loads.svg)  
_Figure 4.5: Multi-Tier Prioritized Dynamic Load Bank and DC Bus Subsystem Schematic_

The transient dynamics of the DC bus voltage $V_{\text{bus}}$ obey the Kirchhoff current law (KCL) differential equation:

$$C_{\text{bus}} \frac{d V_{\text{bus}}}{dt} = I_{\text{pv}} + I_{\text{batt}} + I_{\text{grid}} - \sum_{k=1}^3 I_{\text{load}, k}$$

where $C_{\text{bus}} = 2200\ \mu\text{F}$ is the total bus capacitance, $I_{\text{pv}}$ is the net MPPT output current injected into the bus, $I_{\text{batt}}$ is the battery current (positive for discharging, negative for charging), $I_{\text{grid}}$ is the rectified grid current, and $I_{\text{load}, k} = V_{\text{bus}} / R_{\text{load}, k}$ represents the current drawn by load tier $k$.

### 4.4.2 Sensor Conditioning and ADC Model

To capture the physical fidelity of embedded edge measurement, Figure 4.6 illustrates the sensor conditioning and ADC quantization subsystem (`05_sub_sensor_conditioning.svg`), which models voltage division, ACS712 Hall-effect current sensing, analog low-pass filtering, and 10-bit successive approximation quantization.

![Figure 4.6 Sensor Conditioning, Transduction, and ADC Quantization Subsystem Schematic](../image/matlab/diagrams/05_sub_sensor_conditioning.svg)  
_Figure 4.6: Sensor Conditioning, Transduction, and ADC Quantization Subsystem Schematic_

---

## 4.5 Load Prioritization and Supervisory Control

### 4.5.1 Multi-Tier Dynamic Load Model

The electrical load bank is structured into three discrete priority tiers:

1. **Tier 1 — Critical Load ($R_1 = 50.0\ \Omega, P_1 \approx 2.88\text{ W}$):** High-priority emergency communication controllers, sensory transducers, and monitoring microcontrollers. Hardcoded invariant: Never shed under any operating scenario ($100.00\%$ uptime guaranteed).
2. **Tier 2 — High-Priority Load ($R_2 = 25.0\ \Omega, P_2 \approx 5.76\text{ W}$):** Essential operational loads and ventilation fans. Maintained during moderate generation deficits; shed only during severe battery depletion ($\text{SoC} < 25\%$) when the grid is offline.
3. **Tier 3 — Sheddable / Deferrable Load ($R_3 = 12.0\ \Omega / 6.0\ \Omega, P_3 \approx 12.0\text{ W} / 24.0\text{ W}$):** Secondary lighting and auxiliary loads. Dynamically shed during high ToU electricity tariff intervals or renewable generation deficits.

### 4.5.2 Stateflow Control and Load Shedding

The supervisory control logic is implemented using a **Stateflow Finite State Machine (FSM)** operating at $10\text{ Hz}$ (Figure 4.7) paired with the Rainflow Degradation Evaluator (Figure 4.8).

![Figure 4.7 Stateflow Finite State Machine (FSM) Supervisory Controller Subsystem Schematic](../image/matlab/diagrams/06_sub_stateflow_ctrl.svg)  
_Figure 4.7: Stateflow Finite State Machine (FSM) Supervisory Controller Subsystem Schematic_

![Figure 4.8 Online ASTM E1049-85 Rainflow Cycle Counting and Degradation Evaluator Schematic](../image/matlab/diagrams/07_sub_rainflow_evaluator.svg)  
_Figure 4.8: Online ASTM E1049-85 Rainflow Cycle Counting and Degradation Evaluator Schematic_

Figure 4.9 outlines the complete operational mode transition logic executed by the Stateflow FSM.

```mermaid
flowchart TD
    START(["Start 10 Hz Control Cycle"]) --> S1["Read Telemetry: P_pv, P_load, SoC, V_grid, T_batt"]

    S1 --> DEC1{"Is P_pv &ge; P_load?"}

    DEC1 -- "Yes (Surplus Generation)" --> M1["MODE 1: SOLAR PRIMARY MODE<br/>• Relays: Solar ON, Grid OFF<br/>• Direct solar-to-load consumption<br/>• Route surplus power (P_pv - P_load) to BESS"]

    DEC1 -- "No (Deficit Generation)" --> DEC2{"Is Battery SoC > 30%<br/>AND T_batt &le; 50°C?"}

    DEC2 -- "Yes (Sufficient Storage)" --> M2["MODE 2: BATTERY ASSIST MODE<br/>• Relays: Solar ON, Battery Discharging, Grid OFF<br/>• Battery discharges (P_load - P_pv) to DC Bus<br/>• All Load Tiers 1, 2, 3 Active"]

    DEC2 -- "No (Depleted or Overheated)" --> DEC3{"Is AC Grid Healthy?<br/>(180V &le; V_grid &le; 260V)"}

    DEC3 -- "Yes (Grid Available)" --> M3["MODE 3: GRID FALLBACK MODE<br/>• Relays: Grid Contactor CLOSED, Battery IDLE<br/>• Rectified AC Grid supplies deficit<br/>• If Off-Peak ToU Tariff: Pre-charge Battery"]

    DEC3 -- "No (Grid Outage / Islanded)" --> M4["MODE 4: TIERED LOAD SHEDDING MODE<br/>• Anti-Islanding: Open Grid Contactor<br/>• Open Relay 5: Shed Tier 3 (Secondary Loads)<br/>• If Deficit Persists: Open Relay 4 (Tier 2)<br/>• INVARIANT: Sustain Tier 1 Critical Load ALWAYS"]

    M1 --> HYST{"Battery SoC Reached 95%?"}
    HYST -- "Yes" --> S_FLOAT["Switch MPPT to Float Voltage Regulation<br/>Prevent Battery Overcharge"]
    HYST -- "No" --> END_LOOP(["End Control Cycle"])
    S_FLOAT --> END_LOOP
    M2 --> END_LOOP
    M3 --> END_LOOP
    M4 --> END_LOOP
```

_Figure 4.9: Stateflow Finite State Machine (FSM) Microgrid Operational Mode Transition Decision Flowchart_

The Stateflow controller transitions across four primary operating modes:

- **Mode 1: Solar Primary Mode:** Active when $P_{pv} \ge P_{load}$. Solar PV supplies total load directly; surplus power $(P_{pv} - P_{load})$ charges the battery up to $95\%$ SoC.
- **Mode 2: Battery Assist Mode:** Active during solar deficits when battery $\text{SoC} > 30\%$ and $T_{\text{batt}} \le 50^\circ\text{C}$. The battery discharges to supply the deficit $(P_{load} - P_{pv})$, maintaining zero grid import.
- **Mode 3: Grid Fallback Mode:** Active when solar and battery reserves are insufficient and the AC grid is healthy ($180\text{ V} \le V_{\text{grid}} \le 260\text{ V}$). The rectified grid supplies the required deficit; if off-peak tariffs prevail, the battery is charged.
- **Mode 4: Tiered Load Shedding Mode:** Triggered during grid loss ($V_{\text{grid}} < 180\text{ V}$) when battery storage is depleted. The controller sheds Tier 3, then Tier 2 if necessary, while strictly preserving Tier 1 critical load.

A $\Delta \text{SoC}_{\text{hyst}} = 10\%$ hysteresis band is enforced around mode switching boundaries, eliminating high-frequency relay contactor chattering.

---

## 4.6 Simulation Summary

Chapter 4 presented the comprehensive mathematical modelling, Simscape physical component design, and dynamic system simulation of the GridFlowX microgrid platform using MATLAB/Simulink (`gridflowx_microgrid.slx`) and the moderately stiff `ode23t` trapezoidal solver. The simulation models establish rigorous electro-thermal and dynamic baselines for power electronic maximum power tracking, electrochemical storage degradation bounding, DC bus capacitive regulation, and 10 Hz Stateflow supervisory load arbitration. The quantitative Key Performance Indicator (KPI) verification matrix, dynamic waveforms, transient step responses, battery cycling degradation curves, and economic cost reductions generated by this simulation model are presented and evaluated in detail within Chapter 7 (Section 7.3: MATLAB/Simulink Simulation Results, Table 7.2). These numerical models establish the authoritative cyber-physical benchmarks that directly guide the physical hardware prototyping in Chapter 5 and embedded control software implementation in Chapter 6.

---

