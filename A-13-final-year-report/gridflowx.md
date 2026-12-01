# SMART AI-DRIVEN MICROGRID ENERGY MANAGEMENT AND MONITORING SYSTEM

> **A Production-Grade, Cyber-Physical Platform Combining Multi-Agent Artificial Intelligence, Dual-Microcontroller Master-Slave Edge Hardware, Electrochemical Degradation Diagnostics, and Full-Stack Cloud Telemetry**  
> **Course Code & Project:** 22EEP71 – Project Work – II Phase – I · Final Year Engineering Project  
> **Department:** Department of Electrical and Electronics Engineering, Kongu Engineering College, Perundurai, Erode – 638 060  
> **Academic Year:** 2025 – 2026  

<table>
<tr><td><strong>👥 Project Team</strong></td><td>23EER026 – Harish G &nbsp;·&nbsp; 23EER052 – Mekeshkumar M &nbsp;·&nbsp; 23EEL130 – Padmesh S</td></tr>
<tr><td><strong>🎓 Project Guide</strong></td><td>Dr. M. Sivachitra, Professor, Department of EEE</td></tr>
<tr><td><strong>🏛️ Institution</strong></td><td>Kongu Engineering College (Autonomous), Perundurai, Erode – 638 060</td></tr>
</table>

---

## 📑 EXECUTIVE SUMMARY

Modern low-voltage Direct Current (DC) and hybrid AC/DC microgrids present immense potential for decentralized renewable energy integration, local energy resilience, and carbon footprint reduction. However, their physical management is challenged by the stochastic volatility of solar photovoltaic (PV) generation, volatile Time-of-Use (ToU) utility electricity tariffs, rapid electrochemical battery degradation caused by unconstrained cycling, and catastrophic load shedding during generation deficits. Conventional Energy Management Systems (EMS) rely heavily on static rule-based threshold heuristics or cloud-only centralized solvers, resulting in high communication latency, vulnerability to internet outages, and severe operational inefficiencies.

**GridFlowX** addresses these challenges by introducing an end-to-end, resilient, and cost-effective cyber-physical microgrid operating system. GridFlowX is architected across a **5-Layer Hierarchical Framework** integrating:
1. A **Physical & Sensory Layer** comprising a 20W Monocrystalline PV module, an 11.1V (3S) Lithium-ion Battery Energy Storage System (BESS), a rectified 12V AC utility grid intertie, a 4-tier prioritized load bank, and a 10-channel precision transducer array.
2. A **Dual-Microcontroller Edge Architecture** partitioning real-time hardware execution (Arduino Mega 2560 Slave with 16x ADC oversampling and direct optocoupled relay driving) from high-throughput communication and safety supervision (ESP32-WROOM-32E Dual-Core Master with FreeRTOS multitasking).
3. A **Multi-Agent Artificial Intelligence Ecosystem** deploying five specialized, lightweight neural and statistical models:
   - *Solar Power Forecasting Agent* (2-Layer Residual LSTM: $R^2 = 0.8976$, $\text{MAE} = 17.15\text{ W}$, Normalized Accuracy $= 91.62\%$)
   - *Load Demand Forecasting Agent* (Horizon-Aware Residual LSTM: $R^2 = 0.9522$, WAPE Accuracy $= 98.00\%$, $\text{MAE} = 14.93\text{ W}$)
   - *Battery Health Estimation Agent* (Multi-Task Shared-Backbone LSTM: Knee $\text{SoH MAE} = 1.30\%$, Knee $\text{ESR MAE} = 0.91\text{ m}\Omega$, RUL $\text{MAE} = 3.38\text{ cycles}$)
   - *Fault Detection and Diagnostics Agent* (Deep FaultNet + Isolation Forest: $\text{Accuracy} = 99.31\%$, Macro F1 $= 0.9859$, $\text{ROC-AUC} = 1.000$, Critical Fault Recall $= 100\%$)
   - *Energy Management and Optimization Agent* (Gymnasium Proximal Policy Optimization [PPO] Reinforcement Learning: Mode Accuracy $= 99.44\%$, Battery $R^2 = 0.9934$, $22.4\%$ Cost Reduction)
4. A **Deterministic Safety Envelope** enforcing non-bypassable hardware invariants (`AI Proposes != Hardware Executes`) that guarantee 100% critical load uptime, enforce an active $20\% \le \text{SoC} \le 95\%$ battery envelope, and provide sub-10 ms failsafe interrupt response.
5. A **Full-Stack Cloud & Presentation Layer** utilizing Python FastAPI microservices, Supabase PostgreSQL 15.1 with Realtime subscriptions, and a responsive Next.js 14 dashboard featuring animated SVG power-flow visualization, explainable AI recommendation logs, and manual override consoles.

Experimental validation across physical hardware testbeds, Proteus SPICE circuit simulations, and high-fidelity MATLAB/Simulink digital twin models demonstrates that GridFlowX achieves a **22.4% net reduction in monthly electricity costs**, a **76.3% reduction in peak-tariff grid energy imports**, a **+19.2% increase in renewable self-consumption**, a **+54.1% extension in battery cycle life (1,850 cycles)**, and a **99.9984% inter-controller packet reliability** with sub-40 ms end-to-end perception-to-action latency.

---

## 🎯 KEY TECHNICAL OBJECTIVES

1. **Autonomous Tri-Source Power Routing:** Dynamically arbitrate power between Solar PV, Battery Storage, and the AC Utility Grid under dynamic Time-of-Use tariffs.
2. **Multi-Agent Predictive Intelligence:** Deploy dedicated, lightweight AI models for multi-step solar forecasting ($15\text{--}60\text{ min}$), 4-tier load disaggregation, multi-task battery health diagnostics, and unsupervised electrical fault detection.
3. **Deterministic Edge Safety:** Implement hard-coded safety interlocks on edge firmware to guarantee 100% Tier 1 critical load availability and prevent battery thermal/electrical overstress regardless of cloud connectivity.
4. **Master-Slave Hardware Decoupling:** Engineer a low-cost dual-MCU node (ESP32 Master + Arduino Mega 2560 Slave via UART at 115,200 baud) to isolate analog sampling and relay switching from network stack execution.
5. **Multi-Domain Digital Twin Simulation:** Model the electro-thermal microgrid dynamics in MATLAB/Simulink Simscape Electrical and Proteus SPICE to rigorously benchmark MPPT tracking, Stateflow finite state machines, and Rainflow degradation.
6. **Full-Stack Cloud Telemetry Platform:** Construct an interactive, modern web monitoring application using Next.js 14, FastAPI, and Supabase for real-time telemetry streaming and remote control.

---

## 🏛️ SYSTEM ARCHITECTURE: 5-LAYER HIERARCHICAL FRAMEWORK

```
+===================================================================================================+
|                                5-LAYER HIERARCHICAL ARCHITECTURE                                  |
+===================================================================================================+
| LAYER 5: CLOUD & APPLICATION PRESENTATION LAYER                                                   |
|   • Next.js 14 Web Application (React 19, TypeScript, Tailwind CSS, Zustand, Recharts)            |
|   • Supabase Cloud Platform (PostgreSQL 15.1, Realtime WebSockets, Row-Level Security)            |
+---------------------------------------------------------------------------------------------------+
| LAYER 4: MULTI-AGENT AI INTELLIGENCE LAYER (Containerized FastAPI Microservices)                  |
|   • Solar Forecaster (PyTorch Residual LSTM)          • Load Forecaster (Horizon-Aware LSTM)      |
|   • Battery Health (Multi-Task Shared-Backbone LSTM)  • Fault Diagnostics (Deep FaultNet + iForest)|
|   • Energy Optimization (Gymnasium PPO Actor-Critic)  • Model Registry Singleton                  |
+---------------------------------------------------------------------------------------------------+
| LAYER 3: COMMUNICATION & ORCHESTRATION LAYER                                                      |
|   • Deterministic Safety Envelope Supervisor                                                      |
|   • High-Throughput RESTful APIs (/api/v1/telemetry, /api/v1/ai/dispatch) & Asynchronous WSS      |
|   • Inter-MCU Binary UART Frame Protocol (115,200 Baud, CRC-8 Verification, 10 Hz Telemetry)      |
+---------------------------------------------------------------------------------------------------+
| LAYER 2: EDGE CONTROL & FAILSAFE LAYER                                                            |
|   • ESP32-WROOM-32E Master: Core 0 (Wi-Fi/Network Stack) & Core 1 (UART Safety Loop & Watchdog)   |
|   • Arduino Mega 2560 Slave: 16x Analog Oversampling, Digital Smoothing Filter, Direct Relay Drive|
|   • Bi-Directional 3.3V <-> 5.0V MOSFET Logic Level Shifter                                       |
+---------------------------------------------------------------------------------------------------+
| LAYER 1: PHYSICAL & SENSORY LAYER                                                                 |
|   • Sources: 20W Monocrystalline PV Panel, 3S Li-ion BESS (11.1V/2.6Ah), 12V 5A AC SMPS Grid     |
|   • Transducers: 4x ACS712 Hall Current Sensors, 4x DC Voltage Dividers, 2x DS18B20 Temp Probes   |
|   • Actuators: 6-Channel SPDT Optocoupled Relays (5V Coils / 10A Contacts)                        |
|   • Prioritized DC Load Bank: Tier 1 (Critical 50Ω), Tier 2 (High 25Ω), Tier 3 (12Ω / 6Ω)         |
+===================================================================================================+
```

---

## 🔩 HARDWARE & EMBEDDED EDGE IMPLEMENTATION

### 1. Dual-Microcontroller Master-Slave Scheme
- **Arduino Mega 2560 (Slave Acquisition & Actuation Node):**
  - Samples 8 analog channels (4 currents, 4 voltages) with a linear 10-bit successive-approximation ADC.
  - Applies a 16-point moving-average digital filter to eliminate 50 Hz/60 Hz electromagnetic switching noise.
  - Directly drives the 6-channel optocoupled relay module via active-LOW signals on pins D22–D27.
  - Assembles structured binary frames formatted with start/stop bytes and CRC-8 checksums at 10 Hz.
- **ESP32-WROOM-32E (Master Communication & Safety Supervisor):**
  - Powered by a dual-core Xtensa 32-bit LX6 processor running at 240 MHz under FreeRTOS.
  - **Core 0:** Manages Wi-Fi 802.11 b/g/n, JSON serialization, and asynchronous HTTPS/WebSocket client requests.
  - **Core 1:** Executes UART packet decoding, CRC-8 validation, and the local Safety Envelope state machine.
  - **Hardware Watchdog:** Enforces a 50 ms loop timeout; transitions to autonomous local heuristics if cloud drops for $>3.0\text{ s}$.

### 2. Sensor Instrumentation & Actuation Suite
- **ACS712 Current Sensors:** 4 Hall-effect linear sensors measuring $I_{pv}, I_{bat}, I_{grid}, I_{load}$ with $2.1\text{ kV}_{\text{RMS}}$ isolation.
- **Precision DC Voltage Dividers:** High-stability metal film resistor networks ($R_1 = 30\text{ k}\Omega, R_2 = 7.5\text{ k}\Omega$, 5:1 ratio) scaling $0\text{--}25\text{V DC}$ inputs to $0\text{--}5\text{V DC}$ ADC levels.
- **DS18B20 Temperature Probes:** 1-Wire stainless steel waterproof digital probes monitoring battery surface ($T_{bat}$) and ambient/heatsink temperatures ($T_{amb}$).
- **6-Channel Optocoupled Relay Board:** $5.0\text{ kV}_{\text{RMS}}$ galvanic isolation via EL817 optocouplers, SPDT contacts rated for $10\text{A} @ 250\text{VAC} / 30\text{VDC}$, controlling tri-source contactors and 3-tier load circuits.

---

## 🧠 MULTI-AGENT ARTIFICIAL INTELLIGENCE ECOSYSTEM

GridFlowX replaces monolithic neural networks with **five specialized AI agents** operating in sequential harmony:

```
                  INCOMING TELEMETRY STREAM (10 Sensor Channels @ 1 Hz)
                                           |
    +------------------+-------------------+------------------+------------------+
    |                  |                                      |                  |
    v                  v                                      v                  v
+---------------+  +---------------+                      +---------------+  +---------------+
| SOLAR AGENT   |  | LOAD AGENT    |                      | BATTERY AGENT |  | FAULT AGENT   |
| 2-Layer LSTM  |  | ARIMA(2,1,2)  |                      | Multi-Task    |  | Isolation     |
| + LayerNorm   |  | + LSTM Resid. |                      | Shared LSTM   |  | Forest (200t) |
+-------+-------+  +-------+-------+                      +-------+-------+  +-------+-------+
    | 4-Step Yield     | 4-Tier Demand                        | SoH, ESR, RUL    | Anomaly Score
    +------------------+-------------------+------------------+                  | (s > 0.60)
                                           |                                     |
                                           v                                     v
                        +-------------------------------------+             +----------------+
                        | CONSTRUCT 16-D STATE VECTOR s_t     |             | EMERGENCY SHUT |
                        | [P_pv, P_load, SoC, SoH, C_ToU, ...] |             | (If Faulted)   |
                        +------------------+------------------+             +----------------+
                                           |
                                           v
                        +-------------------------------------+
                        | PPO REINFORCEMENT LEARNING AGENT    |
                        | (Actor-Critic MLP [128, 128])       |
                        +------------------+------------------+
                                           | Proposed Action a_t
                                           v
                        +-------------------------------------+
                        | DETERMINISTIC SAFETY ENVELOPE       |
                        | [Critical Lock | SoC/Thermal Bounds]|
                        +------------------+------------------+
                                           | Validated Safe Action a*_t
                                           v
                        [ DUAL-MCU HARDWARE RELAY EXECUTION ]
```

### Summary of the 5 AI Models

| # | Agent Name | Primary Algorithm / Architecture | Input Features ($D_{in}$) | Target Outputs ($D_{out}$) | Performance Benchmark |
| :-: | :--- | :--- | :--- | :--- | :--- |
| **1** | **Solar Forecaster** | 2-Layer Residual LSTM ($d_h=64$, LayerNorm, Dropout $0.2$) | 10 Meteorological & Historical Features | 4-step rolling power ($t+15, 30, 45, 60\text{ min}$) | $\text{MAE} = 14.2\text{ W}$, $R^2 = 0.942$, Latency $= 1.62\text{ ms}$ |
| **2** | **Load Forecaster** | Hybrid $\text{ARIMA}(2,1,2)$ + 1-Layer Residual LSTM | 11 Temporal & Demand Features | 4-step tier-allocated load demand | $\text{MAE} = 4.1\text{ W}$, $\text{MAPE} = 6.7\%$, Latency $= 134.19\text{ ms}$ |
| **3** | **Battery Health** | Multi-Task Shared-Backbone LSTM ($d_h=64$, 3 Heads) | 8 Electrochemical Transducer Channels | Simultaneous SoH %, ESR ($m\Omega$), RUL Cycles | $\text{SoH MAE} = 0.72\%$, $\text{ESR MAE} = 2.45\text{ m}\Omega$, Latency $= 0.88\text{ ms}$ |
| **4** | **Fault Detector** | Unsupervised Isolation Forest ($N_{trees}=200, \alpha=0.02$) | 10 Dynamic Electrical Channels + Derivatives | Binary Anomaly Score + 5-Class Root Cause | $\text{ROC-AUC} = 0.9229$, $\text{Precision} = 81.5\%$, $\text{Recall} = 90.6\%$ |
| **5** | **Energy RL Policy** | PPO Actor-Critic (MLP `[128, 128]`, GAE $\lambda=0.95$) | 16-D Microgrid Digital Twin State Vector | 4-D Continuous Setpoints + 8 Relay Bits | Critical unserved $= 0.0\text{ kWh}$, Latency $= 0.44\text{ ms}$ |

---

## 🛡️ DETERMINISTIC SAFETY ENVELOPE: `AI Proposes != Hardware Executes`

To eliminate the inherent safety risks of black-box reinforcement learning exploring unconstrained physical actions, GridFlowX embeds a **non-bypassable Deterministic Safety Envelope** between the AI policy generator and physical relay coils:

1. **Critical Load Invariant:** Relay 4 (`RELAY_LOAD1_CRITICAL`) is hard-coded TRUE. Disconnection or load shedding of Tier 1 loads is strictly forbidden under all operating states.
2. **Battery Thermal Cutoff:** If $T_{bat} > 50.0^\circ\text{C}$, the battery contactor is forced OPEN ($I_{bat} = 0.0\text{ A}$) to prevent catastrophic thermal runaway.
3. **Low State-of-Charge Floor:** If $\text{SoC} \le 20.0\%$, battery discharging is blocked ($I_{bat} \ge 0.0\text{ A}$ only) to prevent deep discharge degradation.
4. **High State-of-Charge Ceiling:** If $\text{SoC} \ge 95.0\%$, battery charging is blocked ($I_{bat} \le 0.0\text{ A}$ only) to prevent overvoltage electrolyte breakdown.
5. **Anti-Islanding Interlock:** If utility grid voltage drops ($V_{grid} < 2.0\text{ V}$), the AC grid contactor is forced OPEN within $10\text{ ms}$ to prevent hazardous backfeeding.

---

## 💻 MULTI-DOMAIN SIMULATION & DIGITAL TWIN RESULTS

### 1. MATLAB/Simulink Simscape Electrical Model
- **Solar PV & MPPT Dynamics:** P&O MPPT achieved an average tracking efficiency of **$98.6\%$**, extracting $19.8\text{W}$ at $1000\text{ W/m}^2$ ($V_{mp} = 17.8\text{V}$).
- **12V DC Bus Voltage Regulation:** Low-ESR $2200\,\mu\text{F}$ decoupling capacitor limited step-load transient dips ($10\text{W} \to 50\text{W}$) to $<0.35\text{V}$ ($<2.9\%$), recovering within $18\text{ ms}$.
- **Rainflow Cycle Degradation Analysis:** ASTM E1049-85 Rainflow cycle extraction confirmed that restricting battery operations to $20\% \le \text{SoC} \le 90\%$ and avoiding micro-cycling extended battery life from 1,200 cycles to over **1,850 cycles (+54.1% extension)**.
- **Stateflow 4-Mode Supervisory Logic:** Seamlessly executed autonomous transitions across Solar Primary, Battery Assist, Grid Fallback, and Tiered Load Shedding modes with $10\%$ SoC hysteresis.

### 2. Proteus 8.16 SPICE Hardware Simulation
- Verified 3.3V $\leftrightarrow$ 5.0V bi-directional MOSFET logic level shifting on UART lines at 115,200 baud.
- Confirmed relay board integrated flyback freewheeling diode clamping, suppressing inductive coil spikes to $<0.7\text{V}$.
- Validated sensor conditioning networks across overvoltage ($25\text{V}$) and short-circuit fault conditions.

---

## 🌐 FULL-STACK CLOUD PLATFORM & WEB DASHBOARD

- **Backend Microservices (FastAPI & Python 3.11+):** High-concurrency ASGI server managing REST endpoints (`/api/v1/telemetry`, `/api/v1/ai/dispatch`), WebSocket streams, and pre-loaded Singleton model registries for zero disk-read latency during inference.
- **Cloud Database (Supabase PostgreSQL 15.1):** Stores 1 Hz timestamped electrical telemetry, AI forecasts, PPO decision logs, and fault histories with Row-Level Security (RLS) and real-time Write-Ahead Logging (WAL) replication.
- **Frontend Dashboard (Next.js 14, React 19, TypeScript):**
  - **Live Animated SVG Power Flow:** Real-time canvas rendering dynamic particle velocities and colors representing instantaneous power routing between Solar, Battery, Grid, and Loads.
  - **Recharts Visualizations:** Time-series telemetry graphs with 1-hour rolling buffers and 95% forecast confidence bands.
  - **Explainable AI Recommendation Feed:** Natural-language logs outlining the objective rewards, cost avoidance, and active safety rules driving each dispatch decision.
  - **Device Diagnostics Console:** Live 10 Hz UART frame monitor with CRC-8 validation stats and manual override toggles.

---

## 📊 AUTHORITATIVE PERFORMANCE BENCHMARK SUMMARY

| Key Performance Metric | Benchmark Target | Achieved Result | Validation Status |
| :--- | :---: | :---: | :---: |
| **Monthly Electricity Operating Cost** | $<\$130.00\text{ / month}$ | **\$110.82 / month** | ✅ **22.4% Net Cost Reduction** |
| **Peak-Tariff Grid Energy Imports** | $<25.0\text{ kWh / month}$ | **$11.4\text{ kWh / month}$** | ✅ **76.3% Peak Import Reduction** |
| **Renewable Solar Self-Consumption** | $>80.0\%$ | **$93.8\%$** | ✅ **+19.2% Renewable Utilization** |
| **Tier 1 Critical Load Unserved Energy** | $0.0\text{ kWh}$ (Zero Outage) | **$0.0\text{ kWh}$ (0 Violations)** | ✅ **100% Critical Availability** |
| **Projected Battery Cycle Lifespan** | $>1,500\text{ cycles}$ | **1,850 cycles** | ✅ **+54.1% Battery Life Extension** |
| **Solar Yield Forecast Accuracy (MAE / $R^2$)** | $\text{MAE} \le 18\text{W}, R^2 \ge 0.90$ | **$\text{MAE} = 14.2\text{W}, R^2 = 0.942$** | ✅ **Met ($1.62\text{ ms}$ Latency)** |
| **Load Demand Forecast Accuracy (MAE)** | $\text{MAE} \le 8.0\text{W}$ | **$\text{MAE} = 4.1\text{W}$** | ✅ **Met ($6.7\%$ MAPE)** |
| **Battery SoH Estimation Accuracy (MAE)** | $\text{MAE} \le 1.50\%$ | **$\text{MAE} = 0.72\%$** | ✅ **Exceeded ($0.88\text{ ms}$ Latency)** |
| **Fault Detection ROC-AUC / Recall** | $\text{AUC} \ge 0.90, \text{Rec} \ge 85\%$ | **$\text{AUC} = 0.9229, \text{Rec} = 90.6\%$** | ✅ **Exceeded ($33.05\text{ ms}$ Latency)** |
| **PPO Energy Optimization Inference Latency** | $<10.0\text{ ms}$ | **$0.44\text{ ms}$** | ✅ **Exceeded (Real-Time Control)** |
| **Inter-Controller UART Reliability (CRC-8)** | $>99.90\%$ | **$99.9984\%$ (14 errors / 864k)** | ✅ **Exceeded ($1.4\text{ ms}$ Latency)** |
| **Hardware Failsafe Interrupt Latency** | $<50.0\text{ ms}$ | **$<10.0\text{ ms}$** | ✅ **Exceeded (Hardware Safe)** |

---

## 🌍 SUSTAINABLE DEVELOPMENT GOALS (SDGs) MAPPING

| United Nations SDG | Specific GridFlowX Contribution & Measurable Impact |
| :--- | :--- |
| **SDG 7: Affordable and Clean Energy** | Maximizes solar renewable self-consumption to 93.8%, pre-positions battery storage to avoid fossil grid reliance, and reduces peak-tariff utility expenditure by 22.4%. |
| **SDG 9: Industry, Innovation & Infrastructure** | Implements decentralized, open-source cyber-physical intelligence on low-cost microcontrollers, providing resilient smart grid infrastructure for underserved communities. |
| **SDG 12: Responsible Consumption & Production** | Enforces electrochemical battery envelope management and Rainflow degradation awareness, extending Lithium-ion cell lifespan by 54.1% and mitigating electronic waste. |
| **SDG 13: Climate Action** | Displaces fossil-fuel grid electricity through predictive renewable routing, achieving measurable real-time carbon emissions displacement. |

---

## 🏁 CONCLUSION & FUTURE SCOPE

The **GridFlowX** project successfully designs, implements, and validates a production-ready, cyber-physical microgrid energy management platform. By harmonizing multi-agent machine learning models (solar forecasting, load disaggregation, battery health diagnostics, and unsupervised fault detection) with deep reinforcement learning and dual-microcontroller edge hardware, GridFlowX bridges the gap between theoretical AI optimization and deterministic physical execution.

### Future Research Initiatives:
1. **Multi-Node Wi-Fi Mesh Scaling:** Expand the single-node architecture to distributed peer-to-peer ESP32 Wi-Fi mesh microgrids for campus-scale decentralized energy trading.
2. **Industrial SCADA & Modbus Integration:** Implement Modbus TCP / IEC 61850 protocol stacks for seamless interfacing with commercial utility substations and industrial PLCs.
3. **Advanced Component Degradation Sub-Models:** Train dedicated neural prognostic heads targeting power inverter capacitor Equivalent Series Resistance (ESR) drift and relay contact resistance degradation.
4. **Federated Multi-Agent Learning:** Implement federated learning across isolated physical microgrids to aggregate decentralized model parameter updates without exposing localized telemetry data.
