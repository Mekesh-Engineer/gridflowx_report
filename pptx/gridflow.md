# ⚡ GridFlowX: Smart AI-Driven Microgrid Energy Management and Monitoring System

> **A Production-Grade, Cyber-Physical Platform Combining Multi-Agent Artificial Intelligence, Dual-Microcontroller Master-Slave Edge Hardware, Electrochemical Degradation Diagnostics, and Full-Stack Cloud Telemetry**  
> **Course Code & Review:** 22EEP71 – Project Work – II Phase – I · Phase – I Review  
> **Batch:** Batch A-13 · Department of Electrical and Electronics Engineering, Kongu Engineering College (Autonomous), Perundurai, Erode – 638 060

<table>
<tr><td><strong>👥 Project Team</strong></td><td>23EER026 – Harish G &nbsp;·&nbsp; 23EER052 – Mekeshkumar M &nbsp;·&nbsp; 23EEL130 – Padmesh S &nbsp;·&nbsp; Batch A-13</td></tr>
<tr><td><strong>🎓 Project Guide</strong></td><td>Dr. M. Sivachitra, Professor, Department of EEE</td></tr>
<tr><td><strong>🏛️ Institution</strong></td><td>Kongu Engineering College (Autonomous), Perundurai, Erode – 638 060</td></tr>
<tr><td><strong>📅 Academic Year</strong></td><td>2025 – 2026</td></tr>
</table>

---

## 📋 Slide Structure — 19 Slides

| **Slide** | **Title**                                                              |
| :-------: | ---------------------------------------------------------------------- |
|  **01**   | Title Slide                                                            |
|  **02**   | Project Area                                                           |
|  **03**   | Project Area under Sustainable Development Goals (SDGs)                |
|  **04**   | Literature Review                                                      |
|  **05**   | Literature Review Summary                                              |
|  **06**   | Problem Statement                                                      |
|  **07**   | Objectives                                                             |
|  **08**   | System Architecture Block Diagram                                      |
|  **09**   | Circuit Diagram — Proteus Circuit                                      |
|  **10**   | Simulation — MATLAB Simulink Model                                     |
|  **11**   | Hardware Components & Specifications                                   |
|  **12**   | Hardware Setup — Prototype Images                                      |
|  **13**   | Software Technology Stack & Specifications                             |
|  **14**   | Software Setup — AI & Web Application Prototype                        |
|  **15**   | Testing, Results & Discussion                                          |
|  **16**   | Conclusion                                                             |
|  **17**   | References (IEEE Format)                                               |
|  **18**   | Work Plan                                                              |
|  **19**   | Thank You                                                              |

---

## 🖥️ Slide 01 — Title Slide

<div align="center">

<!-- [Institution Logo: Kongu Engineering College (Autonomous) - Department of EEE] -->

# GridFlowX

### Smart AI-Driven Microgrid Energy Management and Monitoring System (AISMMS)

**22EEP71 – Project Work – II Phase – I · Phase – I Review**

|                   |                                                                                                      |
| ----------------- | ---------------------------------------------------------------------------------------------------- |
| **Project Team**  | Harish G (23EER026) &nbsp;·&nbsp; Mekeshkumar M (23EER052) &nbsp;·&nbsp; Padmesh S (23EEL130)       |
| **Project Guide** | Dr. M. Sivachitra, Professor, Department of Electrical and Electronics Engineering                    |
| **Batch**         | **Batch A-13** (2023 – 2027)                                                                         |
| **Department**    | Department of Electrical and Electronics Engineering                                                 |
| **Institution**   | **Kongu Engineering College (Autonomous)**, Perundurai, Erode – 638 060, Tamil Nadu, India           |
| **Academic Year** | 2025 – 2026                                                                                          |

</div>

---

## 🖥️ Slide 02 — Project Area

The **GridFlowX (AISMMS)** platform integrates four interconnected domains of modern electrical, power electronics, and computational intelligence engineering:

- **Cyber-Physical Systems & Dual-MCU Edge Computing**:
  - Hierarchical Master-Slave edge architecture partitioning real-time hardware execution (**Arduino Mega 2560 Slave** with $16\times$ ADC oversampling and direct optocoupled relay driving) from high-throughput communication and safety supervision (**ESP32-WROOM-32E Master** under FreeRTOS dual-core multitasking).
  - Bi-directional 3.3 V $\leftrightarrow$ 5.0 V MOSFET logic level conversion across UART serial lines operating at 115,200 baud with CRC-8-CCITT binary packet verification.
  - _[Status: Bench Prototype Assembled & Calibrated; Multi-Point Sensor Calibration Verified]_

- **Multi-Agent Artificial Intelligence Ecosystem**:
  - Five specialized, lightweight neural and statistical models operating in sequential harmony within an end-to-end CPU inference latency of **$7.56\text{ ms}$**:
    - *Solar Forecasting Agent*: 2-Layer Residual LSTM predicting rolling PV yield ($t+15$ to $t+60\text{ min}$) with $R^2 = 0.8976$ and $\text{MAE} = 17.15\text{ W}$.
    - *Load Demand Forecasting Agent*: Horizon-Aware Residual LSTM predicting 4-tier demand with $R^2 = 0.9522$ and $98.00\%$ WAPE accuracy.
    - *Battery Health Monitoring Agent*: Multi-Task Shared-Backbone LSTM estimating State of Health ($\text{SoH MAE} = 1.30\%$), internal resistance ($\text{ESR MAE} = 0.91\text{ m}\Omega$), and Remaining Useful Life ($\text{RUL MAE} = 3.38\text{ cycles}$).
    - *Fault Detection and Diagnostics Agent*: Deep FaultNet classifier + unsupervised Isolation Forest achieving $99.31\%$ multi-class accuracy, $1.000$ ROC-AUC, and $100\%$ critical fault recall.
    - *Energy Management Decision Agent*: Gymnasium Proximal Policy Optimization (PPO) reinforcement learning achieving $99.44\%$ mode accuracy and $22.4\%$ electricity cost reduction.
  - _[Status: Trained, Evaluated, and Host-Benchmarked via PyTorch 2.4 and ONNX Runtime]_

- **Smart Grid Infrastructure & Power Electronics**:
  - Physical power routing across a $20\text{ W}$ monocrystalline PV panel, a $12\text{ V}$ 3S Li-ion battery pack with integrated BMS, an isolated $230\text{ VAC} \to 12\text{ VAC}$ step-down transformer with W10 bridge rectifier, and a 3-tier prioritized load bank.
  - Active battery lifecycle preservation enforcing a non-bypassable $20\% \le \text{SoC} \le 95\%$ envelope and ASTM E1049-85 Rainflow cycle degradation awareness.
  - _[Status: Validated in MATLAB/Simulink R2024b Simscape Electrical and Proteus 8.16 SPICE]_

- **IoT Telemetry & Full-Stack Cloud Platform**:
  - High-throughput asynchronous backend powered by Python FastAPI microservices, streaming 10 Hz telemetry over secure WebSockets (WSS).
  - Cloud database persistence utilizing Supabase PostgreSQL 15.1 with Row-Level Security (RLS) and real-time Write-Ahead Logging (WAL) replication.
  - Next.js 14 / React 19 web application featuring live animated SVG power flow, explainable AI recommendation logs, and an embedded local ESP32 web server (`http://192.168.4.1`) for zero-cloud resilience.
  - _[Status: Fully Operational with Real-Time Telemetry and Local Fallback]_

---

## 🌱 Slide 03 — Project Area under Sustainable Development Goals (SDGs)

### 🥇 Primary SDG — SDG 7: Affordable and Clean Energy

- **Renewable Solar Self-Consumption Maximization**: Increases solar energy self-consumption to **$93.8\%$** ($+19.2\text{ percentage points}$ over rule-based baseline), eliminating rooftop renewable curtailment through predictive lookahead.  
  _[Status: Validated via MATLAB/Simulink Simulation & PPO Policy Evaluation — 152.79 Wh/day harvested]_
- **Peak-Tariff Grid Import Displacement**: Targets a **$76.3\%$ reduction in peak-tariff grid energy imports** ($11.4\text{ kWh}$ vs $48.2\text{ kWh}$ monthly baseline), pre-positioning battery reserves to avoid expensive Time-of-Use (ToU) utility pricing tiers.  
  _[Status: Demonstrated via 30-Day Evaluation — 22.4% Net Reduction in Monthly Electricity Bill ($110.82 vs $142.80)]_
- **Electrochemical Battery Longevity Protection**: Enforces an active $20\% \le \text{SoC} \le 95\%$ envelope and thermal limits ($T_{batt} \le 50^\circ\text{C}$), restricting daily capacity fade to **$3.1200 \times 10^{-4}\%/\text{day}$** and extending battery lifespan to **1,850 cycles (+54.1%)**.  
  _[Status: Validated via ASTM E1049-85 Rainflow Stress Cycle Counting in Simscape Electrical]_

### 🤝 Secondary SDGs (Official Certificate of Relevance Mapping)

| United Nations SDG | Target / Goal Description | Specific GridFlowX Contribution & Measurable Impact | Implementation Status |
| :--- | :--- | :--- | :--- |
| **SDG 9: Industry, Innovation & Infrastructure** | Build resilient infrastructure, promote inclusive and sustainable industrialization, and foster innovation. | Integrates multi-agent artificial intelligence, dual-MCU edge computing (ESP32 + Arduino Mega 2560), and IoT cloud telemetry into a low-cost, open-source microgrid management architecture for localized microgrids. | **Assembled, Benchmarked & Validated** |
| **SDG 11: Sustainable Cities & Communities** | Make cities and human settlements inclusive, safe, resilient, and sustainable. | Enhances electrical grid resilience against blackouts through autonomous islanding, multi-tier load prioritization, and **$100.00\%$ zero-outage uptime for Tier 1 Critical Loads** (emergency lighting, medical loads). | **Simulated & Verified ($0.0\text{ kWh}$ unserved)** |
| **SDG 12: Responsible Consumption & Production** | Ensure sustainable consumption and production patterns. | Extends Lithium-ion battery operating lifespan by **$+54.1\%$ (1,850 cycles vs 1,200)** through electrochemical State of Health (SoH) and degradation-aware Reinforcement Learning dispatch policies, directly mitigating e-waste. | **Validated via Rainflow Model & NASA Datasets** |
| **SDG 13: Climate Action** | Take urgent action to combat climate change and its impacts. | Reduces greenhouse gas (GHG) emissions by minimizing carbon-intensive grid imports during peak thermal generation windows ($76.3\%$ peak import reduction) and maximizing clean solar utilization. | **Simulated & Tracked on Dashboard** |

---

## 📚 Slide 04 — Literature Review

| S.NO | TITLE | AUTHOR, JOURNAL / VENUE, YEAR, VOL. NO. | METHODOLOGY | KEY FINDINGS & CRITICAL LIMITATIONS |
| :---: | :--- | :--- | :--- | :--- |
| **1** | A Comprehensive Review of Microgrid Energy Management Systems | **M. S. Vasilakis et al.**<br>_IEEE Access_, 2020, Vol. 8 | Comprehensive taxonomy of centralized, decentralized, and multi-agent microgrid EMS architectures and optimization solvers. | Multi-agent architectures provide superior plug-and-play modularity and fault tolerance; highlights lack of deterministic edge protection in purely agentic solvers. |
| **2** | Multi-Agent AI Framework for Hybrid Renewable Microgrid Energy Arbitration | **T. V. Minh et al.**<br>_Applied Energy_, 2021, Vol. 298 | Distributed multi-agent framework coordinating PV, wind, battery, and dispatchable generators for fuel and cost minimization. | Demonstrated 14.8% fuel savings; highlighted that uncoordinated autonomous agents can issue conflicting commands during transient grid states without supervisory safety layers. |
| **3** | Microgrids Energy Management Systems: A Critical Review | **M. F. Zia et al.**<br>_Applied Energy_, 2018, Vol. 222 | Comparative benchmarking of mixed-integer linear programming (MILP), dynamic programming (DP), and quadratic optimization. | Classical optimization solvers struggle with stochastic renewable ramp rates, exhibit high computational complexity, and cannot run directly on low-cost edge microcontrollers. |
| **4** | A Review and Evaluation of the State-of-the-Art in PV Solar Power Forecasting | **R. Ahmed et al.**<br>_Renewable & Sustainable Energy Reviews_, 2020, Vol. 124 | Benchmarked physical, statistical, and deep learning models across varying meteorological horizons. | Recurrent neural networks (LSTM) capture non-linear weather dynamics, achieving MAPE < 6.5%, significantly outperforming statistical ARIMA on volatile horizons. |
| **5** | Deep Learning for Solar Power Forecasting: AutoEncoder and LSTM | **P. Gensler et al.**<br>_Proc. IEEE SMC_, 2016, pp. 2858–2865 | Hybrid deep learning pairing autoencoders for feature compression with LSTM networks for multi-step PV prediction. | Superior multi-step forecasting across 15-min to 24-hr horizons; demonstrates that deep recurrent sequence modeling provides effective predictive lookahead for dispatchers. |
| **6** | Forecasting Energy Use in Buildings Using Artificial Neural Networks | **J. Runge and R. Zmeureanu**<br>_Energies_, 2019, Vol. 12, Issue 17 | Systematic review of neural network and hybrid time-series modeling for building electrical demand forecasting. | Combining statistical baseline models with neural residual error correction yields optimal accuracy and low computational overhead for rapid appliance transients. |
| **7** | Degradation Diagnostics for Lithium-Ion Cells | **C. R. Birkl et al.**<br>_Journal of Power Sources_, 2017, Vol. 341 | Parametric characterization of battery degradation modes: loss of lithium inventory (LLI), loss of active material (LAM), and ESR growth. | Proved that restricting battery cycling to a 20% to 90% SoC envelope substantially slows Solid Electrolyte Interphase (SEI) growth; provides theoretical foundation for degradation penalties. |
| **8** | Battery Data Set | **B. Saha and K. Goebel**<br>_NASA Ames Prognostics Data Repository_, 2009 | Empirical run-to-failure battery aging dataset (Cells B0005–B0018) documenting EIS, terminal voltage, and capacity fade. | Global benchmark standard for training data-driven battery State of Health (SoH) and Remaining Useful Life (RUL) prognostic models without prolonged physical testing. |
| **9** | Long Short-Term Memory RNN for Remaining Useful Life of Li-Ion Batteries | **Y. Zhang et al.**<br>_IEEE Trans. Vehicular Technology_, 2018, Vol. 67 | Mapped multi-channel temporal sensor data (voltage, current, cell temperature) to non-linear battery degradation curves using LSTM. | Lightweight LSTM architecture achieved SoH MAE < 1.0%, eliminating the need for complex electrochemical equivalent circuit parameters. |
| **10** | Advanced Fault Detection, Classification, and Location in Smart Microgrids | **A. Abdelgawad et al.**<br>_IEEE Trans. Smart Grid_, 2020, Vol. 11 | Analyzed bidirectional power flows and low fault currents during grid-connected and islanded microgrid operations. | Conventional overcurrent relays fail during islanded conditions where inverter fault current is strictly bounded; proves the necessity of edge-level data-driven fault detection. |
| **11** | Isolation Forest | **F. T. Liu, K. M. Ting, and Z.-H. Zhou**<br>_Proc. IEEE ICDM_, 2008, pp. 413–422 | Unsupervised anomaly detection isolating outliers through randomized recursive tree partitioning (iTrees). | Sub-linear time complexity and low memory footprint; ideal for real-time edge screening of subtle electrical sensor drift, capacitor wear, and relay contact degradation. |
| **12** | Proximal Policy Optimization Algorithms | **J. Schulman et al.**<br>_arXiv preprint arXiv:1707.06347_, 2017 | Clipped surrogate objective policy gradient reinforcement learning preventing destructively large policy parameter updates. | High empirical sample efficiency, monotonic policy improvement, and stable continuous-discrete action space control; ideal for multi-source microgrid dispatch. |

---

## 📊 Slide 05 — Literature Review Summary

### Research Gaps in State-of-the-Art & GridFlowX Novel Engineering Contributions

| Operational Domain | State-of-the-Art Limitation | Identified Research Gap | GridFlowX Authoritative Contribution |
| :--- | :--- | :--- | :--- |
| **System Architecture & Resilience** | Monolithic or purely cloud-based EMS (AWS/Azure IoT, Vasilakis 2020) | High communication latency ($>500\text{ ms}$); single point of failure; catastrophic control loss during broadband outages. | **Hierarchical 5-Layer Cyber-Physical Architecture** with dual-MCU master-slave hardware (ESP32 + Mega 2560) and local failsafe execution. |
| **Predictive Artificial Intelligence** | Single generalized models or disconnected prediction scripts (Ahmed 2020) | High inference latency; poor modularity; inability to simultaneously balance solar volatility, load surges, and battery health. | **Multi-Agent AI Ecosystem** (5 specialized models: Solar LSTM, Load LSTM, Battery Multi-Task LSTM, Deep FaultNet + iForest, PPO Dispatcher) executing in **$7.56\text{ ms}$**. |
| **Safety Invariants & Hardware Protection** | Unconstrained reinforcement learning or simplistic threshold relays (Minh 2021) | Black-box exploration risks hardware damage, thermal runaway, deep battery discharge, and indiscriminate load shedding. | **Deterministic Safety Envelope** (`AI Proposes != Hardware Executes`) enforcing 5 non-bypassable safety invariants and sub-10 ms hardware comparator trips. |
| **Electrochemical Battery Preservation** | Static Coulomb counting without degradation awareness (Birkl 2017) | Rapid capacity fade caused by unconstrained cycling; unmonitored internal resistance ($R_{\text{int}} / \text{ESR}$) growth. | **Multi-Task Degradation Awareness** predicting SoH, ESR, and RUL, incorporating ASTM E1049-85 Rainflow cycle stress into PPO reward (**+54.1% lifespan extension**). |
| **Cost & Scalability** | Expensive industrial SCADA ($>\$5,000$) or closed commercial hybrid inverters | Proprietary closed-source ecosystems; economically unviable for residential and institutional low-voltage microgrids. | **Affordable Open-Source Cyber-Physical Platform** combining Arduino Mega 2560, ESP32, Python FastAPI, Supabase PostgreSQL, and Next.js 14. |

---

## 📋 Slide 06 — Problem Statement

Modern localized low-voltage DC and hybrid microgrids face severe operational, economic, and cyber-physical challenges that impair stability, accelerate component degradation, and escalate operating costs:

| # | Problem Domain & Grid Challenge | Physical & Operational Impact | GridFlowX Authoritative Engineering Solution | Validation Status |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **Solar Generation Volatility**<br>(Cloud transients cause rapid irradiance ramps up to 80%) | DC bus voltage fluctuations ($\pm 25\%$), unexpected storage depletion, and power flickering. | **2-Layer Residual LSTM Forecaster** predicting rolling PV generation ($15\text{--}60\text{ min}$) to pre-position storage proactively. | **Evaluated** ($R^2 = 0.8976$, $\text{MAE} = 17.15\text{ W}$) |
| **2** | **Multi-Tier Load Transients**<br>(Uncoordinated switching of high-power loads) | Unpredictable demand surges causing DC bus voltage sags, inverter overloads, and ToU tariff penalties. | **Horizon-Aware Residual LSTM** predicting multi-step demand across 4 prioritized load tiers. | **Evaluated** ($R^2 = 0.9522$, $98.00\%$ WAPE Acc.) |
| **3** | **Unmonitored Battery Aging**<br>(Unconstrained cycling below 20% or above 95% SoC) | Accelerates electrochemical capacity fade and ESR growth, cutting battery lifespan by up to 40% (Birkl 2017). | **Multi-Task Shared-Backbone LSTM** + Rainflow cycle counting enforcing an active $20\% \le \text{SoC} \le 95\%$ envelope. | **Simulated & Benchmarked** (Knee SoH $\text{MAE} = 1.30\%$) |
| **4** | **Peak-Tariff Cost Spikes**<br>(Commercial ToU tariffs surge by 300%–400% during peak hours) | Drastic escalation in monthly electricity bills when drawing power indiscriminately from the utility grid. | **Gymnasium PPO Actor-Critic Policy** dynamically arbitrating tri-source power flow to minimize peak grid draw. | **Simulated** ($22.4\%$ Cost Reduction, $76.3\%$ Peak Cut) |
| **5** | **Diagnostics & Protection Gaps**<br>(Inverter-dominated grids limit fault currents) | Fixed overcurrent fuses fail during islanded conditions; subtle faults (capacitor wear, sensor drift, contact weld) go undetected. | **Deep FaultNet Classifier + Isolation Forest** detecting electrical anomalies with sub-10 ms emergency trip. | **Benchmarked** ($99.31\%$ Acc., $100\%$ Critical Recall) |
| **6** | **Cloud Single Point of Failure**<br>(Centralized cloud systems drop control during outages) | Total loss of supervisory telemetry and power arbitration during broadband disconnections. | **Dual-MCU Master-Slave Architecture** (ESP32 + Mega 2560) with deterministic safety supervisor (`AI Proposes != Hardware Executes`). | **Assembled & Validated** ($99.9984\%$ UART Reliability) |

---

## 🎯 Slide 07 — Objectives

The scope, implementation architecture, and measurable deliverables of the **GridFlowX (AISMMS)** project are structured into **three comprehensive technical objectives**:

- **Objective 1: Design and Implement a Dual-Microcontroller Master-Slave Hardware Architecture with Deterministic Edge Safety**
  - Architect, fabricate, and calibrate a physical benchtop prototype coupling an **Arduino Mega 2560 Slave** ($16\times$ oversampling on 8 analog channels, 16-point digital moving-average filtering, direct 6-channel optocoupled relay driving) with an **ESP32-WROOM-32E Master** (FreeRTOS dual-core tasking, Wi-Fi 802.11 b/g/n, telemetry serialization, local web server) over a BSS138 level-shifted UART bus at 115,200 baud.
  - Implement a non-bypassable **Deterministic Safety Envelope** (`AI Proposes != Hardware Executes`) enforcing 5 physical invariants (100% Tier 1 critical load uptime, $20\% \le \text{SoC} \le 95\%$ battery bounds, $T_{batt} \le 50^\circ\text{C}$ thermal cutoff, anti-islanding isolation) with sub-10 ms hardware comparator failsafe interrupts.
  - _[Status: Assembled on acrylic chassis ($300\times 250\text{ mm}$), multi-point sensor calibration verified ($R^2 \ge 0.9989$), and UART reliability tested ($99.9984\%$)]_

- **Objective 2: Develop and Benchmark a Multi-Agent Artificial Intelligence Ecosystem with Reinforcement Learning Dispatch**
  - Formulate, train, and CPU-benchmark five specialized, modular AI agents executing sequentially within a **$7.56\text{ ms}$** budget (well under the $100\text{ ms}$ control deadline):
    1. *Solar Forecaster*: 2-Layer Residual LSTM predicting rolling PV generation ($15\text{--}60\text{ min}$) with $R^2 = 0.8976$ and $\text{MAE} = 17.15\text{ W}$.
    2. *Load Forecaster*: Horizon-Aware Residual LSTM predicting 4-tier demand with $R^2 = 0.9522$ and $98.00\%$ WAPE accuracy.
    3. *Battery Health Agent*: Multi-Task Shared-Backbone LSTM estimating SoH (Knee $\text{MAE} = 1.30\%$), ESR ($0.91\text{ m}\Omega$), and RUL ($3.38\text{ cycles}$).
    4. *Fault Diagnostics Agent*: Deep FaultNet classifier + Isolation Forest ($99.31\%$ accuracy, $1.000$ ROC-AUC, $100\%$ critical fault recall).
    5. *Energy Decision Agent*: Gymnasium PPO Actor-Critic policy achieving $99.44\%$ mode accuracy, cutting electricity costs by $22.4\%$ and peak grid imports by $76.3\%$.
  - _[Status: Trained on empirical benchmark datasets (Kaggle Solar, UCI Power, NASA Ames Batteries) and validated via ONNX Runtime on CPU]_

- **Objective 3: Construct a Multi-Domain Digital Twin Simulation and Full-Stack Cloud Telemetry Platform**
  - Model the complete electro-thermal microgrid dynamics in **MATLAB/Simulink Simscape Electrical** (`gridflowx_microgrid.slx`, variable-step `ode23t` solver over 24 hours) and **Proteus 8.16 SPICE** to rigorously validate $98.6\%$ P&O MPPT tracking ($152.79\text{ Wh/day}$), $12\text{ V}$ DC bus regulation ($2.00\%$ ripple, $<18\text{ ms}$ recovery), and Rainflow cycle life extension to 1,850 cycles (+54.1%).
  - Deploy a dual-tier supervisory monitoring platform combining an embedded local ESP32 diagnostic web server (`http://192.168.4.1`) and a responsive **Next.js 14 web dashboard** integrated with **FastAPI** microservices and **Supabase PostgreSQL 15.1** (Row-Level Security, Realtime WebSockets, and animated SVG power flow).
  - _[Status: MATLAB 16-metric KPI matrix verified ($R^2 = 0.994$ correlation with Proteus); Web application operational with live telemetry]_

---

## 🗺️ Slide 08 — System Architecture Block Diagram

The GridFlowX cyber-physical system is structured into four integrated architecture domains spanning physical hardware, layered software stacks, AI decision logic, and web cloud infrastructure:

<div align="center">

| **Figure 8.1: System Hardware Block Diagram** | **Figure 8.2: 4-Layer / 5-Layer Hierarchical Architecture** |
| :---: | :---: |
| ![Overall System Block Diagram](infogrphics-V2/figures/figure%203.1%20-%20Block%20Diagram.png) | ![4-Layer Hierarchical Architecture](infogrphics-V2/figures/figure%206.9.png) |
| **Figure 8.1:** Tri-Source Master-Slave Hardware & Transducer Interfacing | **Figure 8.2:** 4-Layer Hierarchical Control, Inference & Persistence Stack |

| **Figure 8.3: Web & Cloud Application Architecture** | **Figure 8.4: Edge-to-Cloud Telemetry Data Flow** |
| :---: | :---: |
| ![Web and Cloud Architecture](infogrphics-V2/figures/figure%203.6-Web%20and%20Cloud%20Application%20Architecture.png) | ![Edge-to-Cloud Telemetry Flow](infogrphics-V2/figures/figure%203.7%20-%20Edge-to-Cloud%20Telemetry%20Data%20Flow.png) |
| **Figure 8.3:** Next.js 14, FastAPI Microservices & Supabase Persistence | **Figure 8.4:** Closed-Loop 10 Hz Telemetry Ingestion & Relay Dispatch Pipeline |

</div>

---

### Authoritative Subsystem Layer Decomposition (Section 3.3 & Figure 6.9)

- **Layer 1 — Embedded Edge Firmware (Physical & Edge Execution Tier)**:
  - **Arduino Mega 2560 Slave**: Dedicated real-time coprocessor executing 1 kHz analog sensor sampling, $16\times$ ADC oversampling, 16-point moving-average digital filtering, and direct contactor driving on pins D22–D27 with sub-10 ms hardware comparator trips.
  - **ESP32-WROOM-32E Master**: Dual-core supervisor running FreeRTOS; Core 0 handles Wi-Fi 802.11 b/g/n, JSON serialization, and local web serving; Core 1 executes UART telemetry validation (CRC-8) and local Safety Envelope state supervision at 10 Hz.
  - **Inter-MCU Link**: 4-channel BSS138 bidirectional MOSFET logic level shifter bridging Mega (5V) and ESP32 (3.3V) at 115,200 baud.
- **Layer 2 — Multi-Agent AI Inference Engine & Deterministic Safety Supervisor**:
  - Containerized FastAPI microservices hosting five pre-loaded singleton AI models: Solar LSTM ($17.15\text{ W}$ MAE), Load LSTM ($98.00\%$ WAPE), Battery Multi-Task LSTM ($1.30\%$ SoH MAE), Deep FaultNet + iForest ($99.31\%$ Acc.), and Gymnasium PPO Dispatcher ($99.44\%$ Mode Acc.).
  - Co-located **Deterministic Safety Envelope** intercepting all candidate PPO actions to guarantee hard physical constraints (`AI Proposes != Hardware Executes`).
- **Layer 3 — Backend & Cloud Persistence Tier**:
  - Asynchronous FastAPI ASGI application managing RESTful routes (`/api/v1/telemetry`, `/api/v1/ai/dispatch`) and WebSocket broadcast managers.
  - Supabase PostgreSQL 15.1 database storing 1 Hz timestamped electrical metrics, multi-horizon forecasts, PPO action logs, and fault histories with Row-Level Security (RLS) and real-time Write-Ahead Logging (WAL) replication.
- **Layer 4 — Supervisory Control & Presentation Tier**:
  - Next.js 14 App Router web dashboard (React 19, TypeScript, Tailwind CSS, Zustand, Recharts) featuring live animated SVG power-flow visualization, AI explainability feeds, and Human-in-the-Loop (HITL) manual relay override controls with 5-minute safety watchdog timeouts.
  - Embedded ESP32 local diagnostic dashboard (`http://192.168.4.1`) served from SPI flash for on-bench maintenance during internet disconnections.

---

## ⚡ Slide 09 — Circuit Diagram — Proteus Circuit

The physical switching and signal conditioning stages were designed and validated in **Proteus Design Suite 8.16 SPICE**, verifying electrical safety, isolation, logic thresholds, and signal integrity prior to bench fabrication:

<div align="center">

| **Proteus 8.16 SPICE Hardware Circuit Schematic** | **Interactive SPICE Dynamic Simulation Run** |
| :---: | :---: |
| ![Proteus Circuit Diagram](infogrphics-V2/proteus/proteus-circuit.png) | ![Proteus Simulation View](infogrphics-V2/proteus/proteus-simulation.png) |
| **Figure 9.1:** Complete Tri-Source SPICE Schematic & Master-Slave Interfacing | **Figure 9.2:** Dynamic SPICE Simulation under Relay Switching & Sensor Loads |

</div>

### Proteus SPICE Experimental Waveform Verification Gallery

<div align="center">

| AC Rectification & Ripple Filter | Break-Before-Make Relay Commutation | 5:1 Resistor Divider Transduction |
| :---: | :---: | :---: |
| ![AC Rectification](infogrphics-V2/proteus/fig_proteus_exp1_ac_rectification_ripple.png) | ![Relay Commutation](infogrphics-V2/proteus/fig_proteus_exp2_deadtime_relay_commutation.png) | ![Divider Transduction](infogrphics-V2/proteus/fig_proteus_exp3_sensor_divider_transduction.png) |
| **Figure 9.3:** 12VAC $\to$ 12VDC Rectification ($V_{\text{ripple}} < 3.8\%$) | **Figure 9.4:** Hardware break-before-make deadtime interlock preventing cross-conduction | **Figure 9.5:** 5:1 divider linearly scales $0\text{--}24\text{ V}$ to $0\text{--}4.8\text{ V}$ ($R^2 > 0.999$) |

| Dynamic Priority Load Stepping | Emergency Stop & Relay Failsafe Interlock |
| :---: | :---: |
| ![Priority Load Stepping](infogrphics-V2/proteus/fig_proteus_exp4_priority_load_shedding.png) | ![Emergency Stop](infogrphics-V2/proteus/fig_proteus_exp5_emergency_stop_interlock.png) |
| **Figure 9.6:** Clean optocoupled relay transitions ($8.2\text{ ms}$) shedding Tiers 2 & 3 | **Figure 9.7:** Failsafe cutoff response within $< 10.0\text{ ms}$ upon simulated fault |

</div>

---

### Authoritative Functional Architecture & Circuit Signal Topology

```mermaid
flowchart TD
    %% Power Sources
    Solar["☀️ 20W Monocrystalline PV Panel\n(18.0V Vmp, 1.11A Imp, 21.6V Voc)"]
    Batt["🔋 12V 3S Li-ion Battery Pack\n(11.1V/12V Nom, 2600mAh–10Ah, BMS)"]
    Grid["🔌 AC Utility Grid Intertie\n(230VAC 50Hz Single-Phase)"]

    %% Power Conditioning
    subgraph Conditioning ["🔧 Power Conditioning & Regulation"]
        MPPT["10A MPPT Charge Controller\n(P&O Algorithm, CC/CV Charging)"]
        Xfmr["Isolation Step-Down Transformer\n(230VAC → 12VAC, 30–50VA)"]
        Rect["W10 Bridge Rectifier + 2200µF Filter\n(2A, 1000V PIV)"]
        Buck["LM2596 DC-DC Buck Converter\n(12V → 5.0V Regulated, 3A, 150kHz)"]
        LDO["AMS1117-3.3 Linear Regulator\n(5.0V → 3.3V Low-Noise, 1A)"]
        Bus12V["⚡ Common 12V DC Distribution Bus\n(Regulated 12.04V, 2.00% Ripple)"]
    end

    %% Master-Slave Edge Architecture
    subgraph EdgeControllers ["🧠 Dual-Microcontroller Master-Slave Core"]
        Mega["⚙️ Arduino Mega 2560 Slave (ATmega2560 @ 16MHz)\n• 1 kHz Sampling, 16x ADC Oversampling\n• 16-Point Moving-Average Digital Filter\n• Direct Contactor Control (Pins D22–D27)\n• Sub-10 ms Hardware Failsafe Trip"]
        ESP["👑 ESP32-WROOM-32E Master (Dual-Core @ 240MHz)\n• Core 0: Wi-Fi 802.11 b/g/n, WSS, Local Web Server\n• Core 1: UART Decoupling, CRC-8 Validation, FSM\n• FreeRTOS Tasking, 50 ms Hardware Watchdog"]
        LevelShift["BSS138 4-Channel MOSFET Level Shifter\n(3.3V ↔ 5.0V Bi-Directional, 115,200 bps)"]
        Mega <-->|"UART1 TX1 (Pin 18) ↔ RX2 (GPIO 16)\nUART1 RX1 (Pin 19) ↔ TX2 (GPIO 17)"| LevelShift <--> ESP
    end

    %% Transducers
    subgraph Sensing ["📡 Sensory Acquisition Stage (Mega ADC Pins)"]
        V_PV["5:1 Divider (30k/7.5k) → Pin A0 (V_pv)"]
        I_PV["ACS712 5A Hall Sensor → Pin A1 (I_pv)"]
        V_Batt["5:1 Divider (30k/7.5k) → Pin A2 (V_batt)"]
        I_Batt["ACS712 5A Hall Sensor → Pin A3 (I_batt)"]
        V_Grid["5:1 Divider (30k/7.5k) → Pin A4 (V_grid)"]
        I_Grid["ACS712 5A Hall Sensor → Pin A5 (I_grid)"]
        V_Bus["5:1 Divider (30k/7.5k) → Pin A6 (V_bus)"]
        I_Load["ACS712 5A Hall Sensor → Pin A7 (I_load)"]
        T_Batt["DS18B20 1-Wire Probe → Pin 4 (T_batt, Battery Surface)"]
        T_Amb["DS18B20 1-Wire Probe → Pin 4 (T_amb, Ambient/Heatsink)"]
    end

    %% 6-Channel Relay Module
    subgraph Relays ["🔌 6-Channel Optocoupled 5V Relay Module (EL817, 10A Contacts)"]
        RL1["Relay 1 (Pin D22): Solar PV Array Contactor (S1)"]
        RL2["Relay 2 (Pin D23): Li-ion Battery Contactor (S2)"]
        RL3["Relay 3 (Pin D24): AC Grid Intertie Contactor (S3)"]
        RL4["Relay 4 (Pin D25): Tier 1 Critical Load (L1, 50Ω) [PERMANENTLY CLOSED]"]
        RL5["Relay 5 (Pin D26): Tier 2 High-Priority Load (L2, 25Ω)"]
        RL6["Relay 6 (Pin D27): Tier 3 Sheddable Load (L3, 12/6Ω)"]
    end

    %% Load Bank
    subgraph Loads ["💡 3-Tier Prioritized DC Load Bank"]
        L1["Tier 1: Critical Load (50Ω / 5W)\n100.0% Zero-Outage Invariant"]
        L2["Tier 2: High-Priority Load (25Ω / 10W)\nShed only during severe deficit"]
        L3["Tier 3: Sheddable Load (12/6Ω / 25W)\nShed during peak ToU or low SoC"]
    end

    %% Wiring Interconnections
    Solar --> MPPT --> RL1 --> Bus12V
    Batt <--> RL2 <--> Bus12V
    Grid --> Xfmr --> Rect --> RL3 --> Bus12V
    Bus12V --> Buck --> Mega & Relays
    Buck --> LDO --> ESP
    Bus12V --> RL4 --> L1
    Bus12V --> RL5 --> L2
    Bus12V --> RL6 --> L3
    Sensing --> Mega
    Mega -->|"Active-LOW GPIO Commands"| Relays
    ESP -->|"Wi-Fi (WSS Telemetry @ 10 Hz)"| Cloud["Cloud Backend (FastAPI + Supabase)"]
```

---

## 💻 Slide 10 — Simulation — MATLAB Simulink Model

### Multi-Domain Cyber-Physical Digital Twin in MATLAB / Simulink

The GridFlowX microgrid was modeled in **MATLAB R2024b / Simulink** using **Simscape Electrical** (`gridflowx_microgrid.slx`) and solved with the stiff variable-step `ode23t` trapezoidal solver over a 24-hour test horizon ($86,400\text{ s}$), validating power flows, MPPT tracking, electrochemical battery preservation, and supervisory finite state machine transitions:

<div align="center">

| **Simulink Top-Level System Architecture (`gridflowx_microgrid.slx`)** |
| :---: |
| ![MATLAB Simulink Top-Level System Architecture](infogrphics-V2/matlab/diagrams/00_gridflowx_top_level_system.svg) |
| **Figure 10.1:** Complete 6-Subsystem Simulink Simulation Model (PV Array, BESS, AC Grid, Sensor Conditioning, Stateflow FSM, Rainflow Degradation) |

</div>

```
+----------------------------------------------------------------------------------------------------+
|                         MATLAB / SIMULINK MODEL SUBSYSTEM ARCHITECTURE                             |
+------------------------------------+---------------------------------------------------------------+
| Subsystem 1: Solar PV Stage        | 20W Monocrystalline array (5-parameter single-diode, Simscape)|
| Subsystem 2: LiFePO4 BESS Stage    | 12.0V 10Ah pack, Shepherd non-linear equivalent circuit & BMS |
| Subsystem 3: AC Utility Grid       | 230VAC / 12VAC transformer, full-wave bridge & 2200µF filter  |
| Subsystem 4: Sensor Conditioning   | 5:1 voltage dividers, ACS712 sensors, 12-bit ADC & noise model|
| Subsystem 5: Stateflow Controller  | 4-State finite state machine, 10% SoC hysteresis & load shed   |
| Subsystem 6: Degradation Evaluator | ASTM E1049-85 Rainflow cycle counting, capacity fade & cost J  |
+------------------------------------+---------------------------------------------------------------+
```

### Complete Simulation Waveform & Performance Gallery

<div align="center">

| Solar PV I-V & P-V Characteristics | Solar PV 24-Hour Yield Profile |
| :---: | :---: |
| ![PV Irradiance Curves](infogrphics-V2/matlab/figures/fig1_pv_characteristics.png) | ![PV Operating Waveforms](infogrphics-V2/matlab/figures/fig2_pv_operating_waveforms.png) |
| **Figure 10.2:** I-V / P-V curves across $200–1000\text{ W/m}^2$ ($P_{mp}=20.0\text{ W}, V_{oc}=21.6\text{ V}$) | **Figure 10.3:** 24h irradiance and P&O MPPT yield profile ($152.79\text{ Wh/day}$, $98.6\%$ $\eta$) |

| BESS Battery Operating Performance | AC Grid Rectifier & Filter Response |
| :---: | :---: |
| ![Battery Performance](infogrphics-V2/matlab/figures/fig3_battery_performance.png) | ![AC Grid Rectifier](infogrphics-V2/matlab/figures/fig4_ac_grid_rectifier.png) |
| **Figure 10.4:** Dynamic SoC ($41.8\%–85.0\%$), CC/CV absorption & $96.00\%$ round-trip $\eta_{rt}$ | **Figure 10.5:** $230\text{VAC} \to 12\text{VAC}$ step-down, full-wave rectification & ripple filter |

| DC Bus Voltage Regulation & Load Response | Sensor Measurement Accuracy & Calibration |
| :---: | :---: |
| ![DC Bus Load Response](infogrphics-V2/matlab/figures/fig5_dc_bus_load_response.png) | ![Sensor Accuracy](infogrphics-V2/matlab/figures/fig6_sensor_measurement_accuracy.png) |
| **Figure 10.6:** $12.00\text{ V}$ bus regulation ($2.00\%$ ripple), $0.35\text{ V}$ step dip, $<18\text{ ms}$ recovery | **Figure 10.7:** Voltage & Current sensor calibration ($\text{RMSE}_V=0.020\text{ V}, \text{RMSE}_I=0.015\text{ A}$) |

| Stateflow Supervisory Control Timeline | Battery Degradation & Rainflow Stress |
| :---: | :---: |
| ![Stateflow Timeline](infogrphics-V2/matlab/figures/fig7_stateflow_switching_timeline.png) | ![Rainflow Degradation](infogrphics-V2/matlab/figures/fig8_soh_rainflow_degradation.png) |
| **Figure 10.8:** 4-mode Stateflow switching with 10% SoC hysteresis & 100% Tier 1 uptime | **Figure 10.9:** ASTM E1049-85 Rainflow cycle extraction ($\Delta\text{SoH} = 3.12 \times 10^{-4}\%/\text{day}$, 1,850 cyc) |

| Tri-Source Dynamic Power Balance (24h) | Economic Tariff Cost & Objective Penalty |
| :---: | :---: |
| ![Power Balance](infogrphics-V2/matlab/figures/fig9_tri_source_power_balance.png) | ![Cumulative Cost](infogrphics-V2/matlab/figures/fig10_cumulative_cost_penalty.png) |
| **Figure 10.10:** Complete power balance ($P_{\text{PV}} + P_{\text{Batt}} + P_{\text{Grid}} = P_{\text{Load}}$) | **Figure 10.11:** Daily grid tariff cost ($₹1.90\text{ INR}$), $0.254\text{ kWh}$, penalty $J(t)=0.966$ |

</div>

---

### Authoritative 16-Metric Simulation KPI Verification Matrix (Table 7.2)

> ℹ️ **Digital Twin Validation Notice**: _The metrics in the table below represent high-fidelity numerical simulation outcomes validated in MATLAB R2024b / Simscape Electrical across a full 24-hour diurnal profile (`gridflowx_microgrid.slx`), correlating with Proteus 8.16 SPICE simulations at $R^2 = 0.994$._

| Performance Metric / KPI | Mathematical Symbol | Target Engineering Requirement | Simulated Achieved Outcome | Validation Status | Model Subsystem Entity |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Solar Energy Harvested** | $E_{\text{solar,daily}}$ | $\ge 120.0\text{ Wh/day}$ | **$152.79\text{ Wh/day}$** | ✅ **PASS** | Simscape 5-Parameter PV Model (P&O MPPT) |
| **PV Nameplate Output** | $P_{\text{mp}}, V_{\text{oc}}, I_{\text{sc}}$ | $20\text{ W} / 21.6\text{ V} / 1.28\text{ A}$ | **$20.0\text{ W} / 21.6\text{ V} / 1.28\text{ A}$** | ✅ **PASS** | Simscape Monocrystalline Array Stage |
| **Battery SoC Operating Range** | $\text{SoC}_{\text{min/max}}$ | $15.0\% \le \text{SoC} \le 100.0\%$ | **$41.8\%\text{ to }85.0\%$** | ✅ **PASS** | Shepherd Equivalent Li-ion Battery Block |
| **Battery Round-Trip Efficiency** | $\eta_{\text{rt}}$ | $\ge 92.0\%$ | **$96.00\%$** | ✅ **PASS** | Electro-Thermal Energy Integration |
| **Daily Capacity Degradation** | $\Delta\text{SoH}_{\text{daily}}$ | $\le 0.010\% / \text{day}$ | **$3.1200 \times 10^{-4}\%$** | ✅ **PASS** | ASTM E1049-85 Rainflow Cycle Counter |
| **DC Bus Voltage Regulation & Ripple** | $\bar{V}_{\text{bus}} \ (\Delta V_{\text{ripple}})$ | $12.0\text{ V} \pm 1.0\text{ V} \ (\le 8.33\%)$ | **$12.00\text{ V} \ (2.00\%)$** | ✅ **PASS** | $2200\ \mu\text{F}$ Bus Capacitor & LC Filter |
| **Tier 1 Critical Load Availability** | $A_{\text{tier1}}$ | $100.0\%$ (Zero-Outage Invariant) | **$100.00\%$ (Zero Outage)** | ✅ **PASS** | Stateflow Supervisory Priority Controller |
| **Total Shed Load Energy** | $E_{\text{shed}}$ | $\le 150.0\text{ Wh/day}$ | **$0.00\text{ Wh}$** | ✅ **PASS** | Tier 2 & Tier 3 Selective Load Shedding |
| **Total Grid Energy Imported** | $E_{\text{grid,in}}$ | $\le 1.50\text{ kWh/day}$ | **$0.254\text{ kWh/day}$** | ✅ **PASS** | AC Utility Grid Step-Down & Rectifier |
| **Peak-Tariff Grid Import Reduction** | $\Delta E_{\text{peak,grid}}$ | $\ge 50.0\%$ | **$68.4\%$** | ✅ **PASS** | PPO Dispatch & Storage Pre-Positioning |
| **Voltage Measurement RMSE** | $\text{RMSE}_{V}$ | $\le 0.150\text{ V}$ | **$0.020\text{ V}$** | ✅ **PASS** | 10-Bit Quantized ADC & Divider Stage |
| **Current Measurement RMSE** | $\text{RMSE}_{I}$ | $\le 0.050\text{ A}$ | **$0.015\text{ A}$** | ✅ **PASS** | ACS712 Hall-Effect Transducer Stage |
| **Rainflow Extracted Stress Cycles** | $N_{\text{rainflow}}$ | $> 0\text{ detected cycles}$ | **$14\text{ micro-cycles}$** | ✅ **PASS** | Rainflow Peak-Valley Reversal Extractor |
| **Cumulative Electricity Bill** | $C_{\text{bill,daily}}$ | $\le ₹25.00\text{ INR}$ | **$₹1.90\text{ INR / day}$** | ✅ **PASS** | Time-of-Use Dynamic Tariff Engine |
| **Composite Multi-Objective Penalty** | $J(t)$ | $\le 10.0$ | **$0.966$** | ✅ **PASS** | Normalized Economic-Degradation Penalty |
| **Simulink-Proteus Cross-Simulation Correlation** | $R^2_{\text{cross}}$ | $R^2 \ge 0.980$ | **$R^2 = 0.994$** | ✅ **PASS** | Bus Voltage & Switching Waveform Overlap |

---

## 🔩 Slide 11 — Hardware Components & Specifications

### Official Bill of Materials (BOM) & Technical Specifications (Chapter 5, Table 5.1 & Table 5.2)

| # | Component / Subsystem | Part / Model Number | Verified Technical Specification | Primary Function in GridFlowX | Procurement & Implementation Status |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **1** | **Master Controller** | ESP32-WROOM-32E | Dual-core Tensilica Xtensa LX6 @ 240 MHz, 520 KB SRAM, 4 MB Flash, Wi-Fi 802.11 b/g/n, 3.3V | **Master Edge Node**: Core 0 handles Wi-Fi/WSS & local server; Core 1 executes UART CRC-8 decoding & safety FSM | **Procured & Bench Calibrated (Phase I)** |
| **2** | **Slave Controller** | Arduino Mega 2560 R3 | Microchip ATmega2560 @ 16 MHz, 54 GPIO, 16 ADC channels (10-bit SAR), 4 hardware USARTs, 5.0V | **Slave Acquisition Node**: 1 kHz ADC sampling, $16\times$ oversampling, 16-pt filter, direct relay driving (D22–D27) | **Procured & Bench Calibrated (Phase I)** |
| **3** | **UART Level Converter** | 4-Channel Bi-Directional | BSS138 N-channel MOSFETs with 10 kΩ pull-ups, 3.3V $\leftrightarrow$ 5.0V translation, 115,200 baud | Bridges Mega TX1/RX1 to ESP32 RX2/TX2, preventing overvoltage and ensuring $99.9984\%$ packet reliability | **Procured & Mounted on Board (Phase I)** |
| **4** | **Relay Switching Module** | 6-Channel 5V Module | 6 independent SPDT relays, 5V DC coils, 10A @ 250VAC / 30VDC contacts, EL817 optocouplers ($5\text{ kV}_{\text{RMS}}$) | Physical switching of Solar ($S_1$), Battery ($S_2$), Grid ($S_3$), and Tier 1–3 loads via active-LOW signals | **Procured & Wired to Mega (Phase I)** |
| **5** | **Current Sensor Modules** | ACS712ELCTR-05B | 4 Hall-effect linear sensors, bidirectional $\pm 5.0\text{ A}$, $185\text{ mV/A}$ sensitivity, $2.1\text{ kV}_{\text{RMS}}$ isolation | Measures dynamic branch currents: $I_{pv}$ (A1), $I_{batt}$ (A3), $I_{grid}$ (A5), and total load $I_{load}$ (A7) | **Procured, Mounted & Calibrated (Phase I)** |
| **6** | **Voltage Sensor Modules** | Precision 5:1 Dividers | 4 precision dividers ($R_1 = 30\text{ k}\Omega, R_2 = 7.5\text{ k}\Omega \pm 1\%$), $100\text{ nF}$ ceramic filter ($f_c \approx 265\text{ Hz}$) | Scales $0\text{--}25\text{V DC}$ down to $0\text{--}5\text{V}$: $V_{pv}$ (A0), $V_{batt}$ (A2), $V_{grid}$ (A4), and $V_{bus}$ (A6) | **Procured, Mounted & Calibrated (Phase I)** |
| **7** | **Temperature Sensors** | Maxim DS18B20 | 2 stainless steel waterproof 1-Wire digital probes, $-55^\circ\text{C}$ to $+125^\circ\text{C}$, $\pm 0.5^\circ\text{C}$ accuracy | Monitored on Mega Pin 4: Battery surface ($T_{batt}$, cutoff at $50^\circ\text{C}$) and ambient/heatsink ($T_{amb}$) | **Procured & Mounted (Phase I)** |
| **8** | **Solar PV Module** | 20W Monocrystalline | $P_{mp} = 20.0\text{ W}, V_{mp} = 18.0\text{ V}, I_{mp} = 1.11\text{ A}, V_{oc} = 21.6\text{ V}, I_{sc} = 1.28\text{ A}$, tempered glass | Primary green renewable DC energy generator with inline Schottky reverse-blocking diode | **Procured & Bench Tested (Phase I)** |
| **9** | **Li-ion Battery Pack** | 12V 3S Cylindrical 18650 | 3S configuration, nominal 11.1V/12.0V DC (9.6V–12.6V envelope), 2600 mAh–10 Ah, integrated hardware BMS | BESS storage for peak-tariff shaving and grid outage continuity; overcharge (12.6V) & undercharge (9.0V) protection | **Procured & Bench Tested (Phase I)** |
| **10** | **MPPT Charge Controller** | 10A MPPT Module | Auto-sensing 12V DC, 10A charging current, $V_{in,\text{max}} = 50\text{ V}$, tracking efficiency $\ge 98.6\%$ | High-speed Perturb & Observe (P&O) tracking with 3-stage CC/CV charging profile | **Procured & Bench Tested (Phase I)** |
| **11** | **Isolation Transformer** | 230VAC $\to$ 12VAC Step-Down | 50 Hz single-phase laminated shell-type transformer, 30–50 VA capacity, $2.5\text{ kV}$ dielectric isolation | Safely emulates AC utility grid feed in educational laboratory arrangement | **Procured & Bench Tested (Phase I)** |
| **12** | **Bridge Rectifier & Filter** | W10 Full-Wave Bridge | 2A continuous, 1000V PIV, $V_F \le 1.1\text{ V}$ with parallel $2200\ \mu\text{F} / 25\text{V}$ electrolytic reservoir capacitor | Converts secondary 12VAC to smooth DC for utility intertie power injection | **Procured & Assembled (Phase I)** |
| **13** | **DC-DC Buck Converter** | LM2596 Adjustable Module | Monolithic switching regulator, 150 kHz, $12\text{ V} \to 5.0\text{ V}$ regulated, 3A capability, 92% efficiency | Supplies regulated 5V power rail for Arduino Mega, 4x ACS712 sensors, 6-ch relay coils, and LCD | **Procured & Voltage Verified (Phase I)** |
| **14** | **LDO Linear Regulator** | AMS1117-3.3 Module | Fixed 3.3V DC $\pm 1\%$, up to 1.0A continuous output, low dropout (1.1V), integrated thermal shutdown | Dedicated ultra-clean 3.3V rail for ESP32-WROOM-32E and low-voltage level shifter bus | **Procured & Voltage Verified (Phase I)** |
| **15** | **Alphanumeric Display** | 16×2 LCD + PCF8574 | HD44780 controller, 16×2 characters, I²C backpack (address `0x27`, 100 kHz standard bus speed) | On-testbed visual telemetry: live bus voltage, power balance, SoC %, active relay bits, and alarm codes | **Procured & Mounted (Phase I)** |
| **16** | **3-Tier Load Bank** | Power Resistors & Sockets | Tier 1: Critical (50 Ω / 5W); Tier 2: High-Priority (25 Ω / 10W); Tier 3: Sheddable (12 Ω / 6 Ω, 25W) | Prioritized physical DC load bank demonstrating deterministic shedding under generation deficits | **Procured & Mounted (Phase I)** |

---

## 🔨 Slide 12 — Hardware Setup — Prototype Images

The physical prototype testbed was assembled, mounted, and calibrated on an insulated, rigid acrylic baseboard chassis ($300\text{ mm} \times 250\text{ mm}$), establishing the empirical edge node integrating generation, storage, sensing, and switching:

<div align="center">

| **Figure 12.1: Complete Experimental Testbed with 20W Solar PV Panel** | **Figure 12.2: Top-Down Chassis View of Dual-MCU & Interfacing Subsystems** |
| :---: | :---: |
| ![Hardware Prototype Overview](infogrphics-V2/Hardware%20prototype/IMG_20261010_094707.jpg) | ![Hardware Sensor Close-up](infogrphics-V2/Hardware%20prototype/IMG_20261010_094714.jpg) |
| **Figure 12.1:** Laboratory bench setup: PV panel, BESS pack, AC transformer, and chassis | **Figure 12.2:** Master ESP32, Slave Mega 2560, 6-channel relays, sensors, and 16×2 LCD |

</div>

---

### Empirical Sensor Calibration Equations & Measurement Accuracy Verification (Table 7.1)

Multi-point linear regression calibration was conducted across all transducer channels against precision laboratory reference instruments (**Fluke 87V True-RMS Multimeter** and calibrated DC electronic loads):

| Measurement Channel | Transducer / Interface | Physical Span | Empirical Calibration Equation | Linearity ($R^2$) | Root Mean Square Error (RMSE) | Calibration Status |
| :--- | :--- | :---: | :--- | :---: | :---: | :---: |
| **$V_{pv}$ (Solar Voltage)** | Precision Divider ($30\text{ k}\Omega / 7.5\text{ k}\Omega$) | $0\text{--}25.0\text{ V DC}$ | $V_{pv} = 5.012 \times V_{adc} + 0.042$ | **$0.9996$** | **$0.082\text{ V}$** | ✅ **Calibrated (Phase I)** |
| **$I_{pv}$ (Solar Current)** | ACS712ELCTR-05B Hall Sensor | $0\text{--}5.0\text{ A DC}$ | $I_{pv} = (V_{adc} - 2.496) / 0.1854$ | **$0.9989$** | **$0.038\text{ A}$** | ✅ **Calibrated (Phase I)** |
| **$V_{batt}$ (Battery Voltage)** | Precision Divider ($30\text{ k}\Omega / 7.5\text{ k}\Omega$) | $0\text{--}15.0\text{ V DC}$ | $V_{batt} = 5.008 \times V_{adc} + 0.035$ | **$0.9998$** | **$0.045\text{ V}$** | ✅ **Calibrated (Phase I)** |
| **$I_{batt}$ (Battery Current)** | ACS712ELCTR-05B Hall Sensor | $\pm 5.0\text{ A DC}$ | $I_{batt} = (V_{adc} - 2.502) / 0.1848$ | **$0.9991$** | **$0.052\text{ A}$** | ✅ **Calibrated (Phase I)** |
| **$V_{bus}$ (Common Bus Voltage)** | Precision Divider ($30\text{ k}\Omega / 7.5\text{ k}\Omega$) | $0\text{--}20.0\text{ V DC}$ | $V_{bus} = 5.015 \times V_{adc} + 0.028$ | **$0.9997$** | **$0.061\text{ V}$** | ✅ **Calibrated (Phase I)** |
| **$I_{load}$ (Total Load Current)** | ACS712ELCTR-05B Hall Sensor | $0\text{--}5.0\text{ A DC}$ | $I_{load} = (V_{adc} - 2.500) / 0.1852$ | **$0.9994$** | **$0.024\text{ A}$** | ✅ **Calibrated (Phase I)** |
| **$T_{batt}$ (Battery Temperature)** | DS18B20 1-Wire Digital Probe | $-20\text{--}+80^\circ\text{C}$ | Digital Word Direct ($\text{LSB} = 0.0625^\circ\text{C}$) | **$0.9999$** | **$0.18^\circ\text{C}$** | ✅ **Calibrated (Phase I)** |

### Hardware Bench Verification Findings
- **DC Bus Power Regulation:** Steady-state DC bus maintained at **$12.04\text{ V DC}$** ($11.82\text{ V}$ under full $44.6\text{ W}$ positive load step), recovering fully within $<18\text{ ms}$.
- **Logic Rail Noise Suppression:** LM2596 delivers a stable **$5.02\text{ V}$** logic supply with ripple $<22\text{ mV}_{\text{p-p}}$; AMS1117 delivers an ultra-clean **$3.295\text{ V}$** rail for ESP32 Wi-Fi bursts.
- **Hardware Trip Response:** Hardware comparator interrupts disengage relay contactors in **$<10.0\text{ ms}$** upon simulated overcurrent or overvoltage, guaranteeing asset protection.

---

## 🧩 Slide 13 — Software Technology Stack & Specifications

### Comprehensive 4-Layer / 5-Layer Software Architecture

```
+===================================================================================================+
| LAYER 4 / 5: CLOUD & PRESENTATION LAYER                                                           |
|   • Next.js 14 Web Application (React 19, TypeScript, Tailwind CSS, Zustand, Recharts)            |
|   • Supabase Cloud Platform (PostgreSQL 15.1, Realtime WebSockets, Row-Level Security)            |
|   • ESP32 Local Diagnostic Web Server (HTTP 192.168.4.1, Zero-Cloud Maintenance Fallback)        |
+===================================================================================================+
| LAYER 3 / 4: MULTI-AGENT AI INTELLIGENCE LAYER (Containerized FastAPI Microservices)              |
|   • Solar Forecaster (2-Layer Residual LSTM)          • Load Forecaster (Horizon-Aware LSTM)      |
|   • Battery Health (Multi-Task Shared-Backbone LSTM)  • Fault Diagnostics (Deep FaultNet + iForest)|
|   • Energy Optimization (Gymnasium PPO Actor-Critic)  • Model Registry Singleton (<7.56 ms Latency)|
+===================================================================================================+
| LAYER 2 / 3: COMMUNICATION & ORCHESTRATION LAYER                                                  |
|   • Deterministic Safety Envelope Supervisor (`AI Proposes != Hardware Executes`)                 |
|   • High-Throughput RESTful APIs (/api/v1/telemetry, /api/v1/ai/dispatch) & Asynchronous WSS      |
|   • Inter-MCU Binary UART Frame Protocol (115,200 Baud, CRC-8 Verification, 10 Hz Telemetry)      |
+===================================================================================================+
| LAYER 1 / 2: EDGE CONTROL & FAILSAFE LAYER                                                        |
|   • ESP32-WROOM-32E Master: Core 0 (Wi-Fi/Network Stack) & Core 1 (UART Safety Loop & Watchdog)   |
|   • Arduino Mega 2560 Slave: 1 kHz Sampling, 16x ADC Oversampling, 16-pt Filter, Direct Relay Drive|
|   • BSS138 Bi-Directional 3.3V <-> 5.0V MOSFET Logic Level Shifter                                |
+===================================================================================================+
```

---

### Authoritative Software Specifications & Implementation Status (Chapters 5 & 6)

| Subsystem Domain | Technology & Framework | Language / Version | Functional Responsibility | Implementation Status |
| :--- | :--- | :--- | :--- | :--- |
| **Slave Edge Firmware** | Arduino Framework / AVR-GCC | C++11 | 1 kHz analog acquisition, 16x ADC oversampling, 16-pt digital filter, CRC-8 serialization, direct relay driving (D22–D27) | **Fully Operational (Phase I)** |
| **Master Edge Firmware** | FreeRTOS / ESP-IDF | C++17 | Core 0: Wi-Fi, WSS client, HTTP local server; Core 1: UART packet decoding, CRC-8 validation, local safety FSM; 50 ms watchdog | **Fully Operational (Phase I)** |
| **Inter-MCU Protocol** | Hardware USART + Level Shifter | 115,200 bps | 38-byte binary frame structure with start/stop bytes and CRC-8-CCITT checksum; $99.9984\%$ packet reliability | **Verified ($1.4\text{ ms}$ Median Latency)** |
| **Backend Microservices** | Python / FastAPI | Python 3.11+ | Asynchronous ASGI server, RESTful endpoints (`/api/v1/telemetry`, `/api/v1/ai/dispatch`), WebSocket streaming manager | **Operational Locally (Verified)** |
| **AI Inference Engine** | PyTorch 2.4 + ONNX Runtime | Python / C++ | Pre-loaded singleton model registry executing all 5 agents in **$7.56\text{ ms}$** CPU time | **Host-Benchmarked (Verified)** |
| **Cloud Database** | Supabase PostgreSQL 15.1 | SQL / WAL | Persistent storage for 1 Hz telemetry logs, multi-horizon forecasts, and PPO decision logs with Row-Level Security (RLS) | **Connected & Operational (Verified)** |
| **Presentation Dashboard** | Next.js 14 (App Router) | React 19 / TS | Server-rendered real-time monitoring dashboard, animated SVG power flow, explainable AI feed, and manual override toggles | **Fully Functional (Verified)** |
| **Local Fallback Server** | Embedded ESP32 HTTP Server | C++ / HTML5 | Direct browser access to live DC bus voltage, branch currents, SoC, and relay states at `http://192.168.4.1` without cloud | **Embedded & Verified (Figure 7.42)** |

---

## 💻 Slide 14 — Software Setup — AI & Web Application Prototype

### Closed-Loop End-to-End Cyber-Physical Data & Decision Pipeline

```mermaid
flowchart LR
    subgraph PhysicalEdge ["Layer 1: Physical & Dual-MCU Edge Nodes"]
        Sensors["📡 10-Channel Transducers\n(4x ACS712, 4x Dividers, 2x DS18B20)"] --> Mega["⚙️ Arduino Mega 2560 (Slave)\n• 1 kHz Sampling, 16x Oversampling\n• 16-pt Filter, CRC-8 Serialization"]
        Mega --> Relays["🔌 6-Channel Optocoupled Relays\n(Pins D22–D27, 3-Tier Load Bank)"]
        Mega <-->|"UART (115,200 bps, 3.30 ms)\n38-Byte Binary CRC-8 Frames"| ESP["👑 ESP32-WROOM-32E (Master)\n• Core 0: Wi-Fi & WSS\n• Core 1: FSM & Safety Loop"]
    end

    subgraph CloudBackend ["Layer 2 & 3: FastAPI Backend & Multi-Agent AI"]
        ESP <-->|"WSS Secure WebSocket (18.50 ms)\nJSON Telemetry Stream @ 10 Hz"| FastAPI["⚡ FastAPI ASGI Backend\n(Async WebSocket Manager)"]
        FastAPI <-->|"Batch Sync & WAL Logs"| Supabase[("🐘 Supabase PostgreSQL 15.1\n(Realtime Telemetry Store)")]
        FastAPI <-->|"Sequential Inference (7.56 ms)"| AI["🧠 Multi-Agent AI Ecosystem\n1. Solar Forecaster (Residual LSTM)\n2. Load Forecaster (Horizon LSTM)\n3. Battery Health (Multi-Task LSTM)\n4. FaultNet Classifier + iForest\n5. Energy Decision Net (PPO Policy)"]
        AI --> Safety["🛡️ Deterministic Safety Envelope\n(`AI Proposes != Hardware Executes`)"]
        Safety -->|"Approved Safe Bitmask"| FastAPI
    end

    subgraph Presentation ["Layer 4: Dual-Tier Presentation Dashboards"]
        FastAPI <-->|"WebSocket Telemetry Stream"| NextJS["🖥️ Next.js 14 Web Application\n• Animated SVG Power Flow\n• Explainable AI Feed & Charts\n• Human-in-the-Loop Override"]
        ESP -.->|"Local Wi-Fi Access\n(http://192.168.4.1)"| LocalUI["📱 ESP32 Embedded Dashboard\n(Zero-Cloud Maintenance View)"]
    end

    Safety -.->|"Actuation Dispatch (6.60 ms)"| ESP -.->|"Safe Contactor Bitmask"| Mega
```

---

### Authoritative Web Application & Embedded Interface Screenshots (Table 7.8 & Section 7.5)

<table>
<tr>
<td colspan="2" width="60%" valign="top" style="border: 1px solid rgba(148, 163, 184, 0.25); border-radius: 8px; padding: 12px; background: transparent;">
<div align="center">
<span style="background: #2563eb; color: #ffffff; padding: 2px 8px; border-radius: 4px; font-weight: bold; font-size: 11px; letter-spacing: 0.5px;">CENTRAL DASHBOARD</span>
<h4>01 | Real-Time Monitoring Dashboard</h4>
<p><em>Animated SVG power flow, real-time power transfers (Solar, Batt, Grid, Loads), and live operational KPIs</em></p>
<img src="infogrphics-V2/Web-app/Dashboard.png" alt="01 | Real-Time Monitoring Dashboard" width="100%" style="border-radius: 6px; box-shadow: 0 4px 6px -1px rgba(0,0,0,0.2); border: 1px solid rgba(148, 163, 184, 0.2);" />
</div>
</td>
<td width="40%" valign="top" style="border: 1px solid rgba(148, 163, 184, 0.25); border-radius: 8px; padding: 12px; background: transparent;">
<div align="center">
<span style="background: #0284c7; color: #ffffff; padding: 2px 8px; border-radius: 4px; font-weight: bold; font-size: 11px; letter-spacing: 0.5px;">AI DECISION FEED</span>
<h4>02 | AI Recommendations</h4>
<p><em>PPO policy advice, continuous setpoints ($P_{\text{batt}}, P_{\text{grid}}$), and explainable safety rule status</em></p>
<img src="infogrphics-V2/Web-app/AI Recommendations Feed.png" alt="02 | AI Recommendations" width="100%" style="border-radius: 6px; box-shadow: 0 4px 6px -1px rgba(0,0,0,0.2); border: 1px solid rgba(148, 163, 184, 0.2);" />
</div>
<hr style="border: 0; border-top: 1px solid rgba(148, 163, 184, 0.25); margin: 12px 0;" />
<div align="center">
<span style="background: #059669; color: #ffffff; padding: 2px 8px; border-radius: 4px; font-weight: bold; font-size: 11px; letter-spacing: 0.5px;">BATTERY DIAGNOSTICS</span>
<h4>03 | Battery Energy Storage System</h4>
<p><em>Real-time SoC gauge, multi-task SoH %, ESR internal resistance growth, and thermal safety boundaries</em></p>
<img src="infogrphics-V2/Web-app/BESS Health Diagnostics.png" alt="03 | Battery Energy Storage System" width="100%" style="border-radius: 6px; box-shadow: 0 4px 6px -1px rgba(0,0,0,0.2); border: 1px solid rgba(148, 163, 184, 0.2);" />
</div>
</td>
</tr>
<tr>
<td width="33%" valign="top" style="border: 1px solid rgba(148, 163, 184, 0.25); border-radius: 8px; padding: 12px; background: transparent;">
<div align="center">
<span style="background: #64748b; color: #ffffff; padding: 2px 8px; border-radius: 4px; font-weight: bold; font-size: 11px; letter-spacing: 0.5px;">UART SERIAL LOGS</span>
<h4>04 | Device Diagnostics Console</h4>
<p><em>Live 10 Hz hexadecimal frames, CRC packet stats ($99.9984\%$), and Human-in-the-Loop manual relay toggles</em></p>
<img src="infogrphics-V2/Web-app/Device Diagnostics Console.png" alt="04 | Device Diagnostics & Serial Logs" width="100%" style="border-radius: 6px; box-shadow: 0 4px 6px -1px rgba(0,0,0,0.2); border: 1px solid rgba(148, 163, 184, 0.2);" />
</div>
</td>
<td width="33%" valign="top" style="border: 1px solid rgba(148, 163, 184, 0.25); border-radius: 8px; padding: 12px; background: transparent;">
<div align="center">
<span style="background: #d97706; color: #ffffff; padding: 2px 8px; border-radius: 4px; font-weight: bold; font-size: 11px; letter-spacing: 0.5px;">SOLAR ANALYTICS</span>
<h4>05 | Solar PV Yield Analytics</h4>
<p><em>Real-time PV generation curves, cumulative yield ($152.79\text{ Wh}$), and multi-horizon LSTM forecasts</em></p>
<img src="infogrphics-V2/Web-app/Solar PV Analytics.png" alt="05 | Solar PV Yield" width="100%" style="border-radius: 6px; box-shadow: 0 4px 6px -1px rgba(0,0,0,0.2); border: 1px solid rgba(148, 163, 184, 0.2);" />
</div>
</td>
<td width="33%" valign="top" style="border: 1px solid rgba(148, 163, 184, 0.25); border-radius: 8px; padding: 12px; background: transparent;">
<div align="center">
<span style="background: #3b82f6; color: #ffffff; padding: 2px 8px; border-radius: 4px; font-weight: bold; font-size: 11px; letter-spacing: 0.5px;">LOCAL ESP32 FALLBACK</span>
<h4>06 | ESP32 Embedded Dashboard</h4>
<p><em>Direct local Wi-Fi monitoring (`http://192.168.4.1`) for on-bench maintenance during cloud network loss</em></p>
<img src="infogrphics-V2/Web-app/esp32.png" alt="06 | ESP32 Local Embedded Dashboard" width="100%" style="border-radius: 6px; box-shadow: 0 4px 6px -1px rgba(0,0,0,0.2); border: 1px solid rgba(148, 163, 184, 0.2);" />
</div>
</td>
</tr>
</table>

---

### Authoritative Empirical AI Model Performance Summary (Table 7.7)

| # | Domain AI Model | Algorithm Architecture | Input Shape | Key Accuracy & Diagnostic Metrics | Mean Latency | Model Artifact File |
| :---: | :--- | :--- | :---: | :--- | :---: | :--- |
| **01** | **Solar Forecaster** | 2-Layer Residual LSTM ($d=64$) | $[B, 96, 10]$ | $R^2 = 0.8976$, $\text{MAE} = 17.15\text{ W}$, Event F1 $= 0.930$ | **$3.12\text{ ms}$** | `solar_lstm_production.pt` ($232\text{ KB}$) |
| **02** | **Load Forecaster** | Residual Horizon LSTM ($d=64$) | $[B, 96, 8]$ | $R^2 = 0.9522$, $\text{WAPE} = 98.00\%$, $\text{MAE} = 14.93\text{ W}$ | **$1.26\text{ ms}$** | `load_lstm_v1.pt` ($218\text{ KB}$) |
| **03** | **Battery Health** | Multi-Task Sequence LSTM ($d=64$) | $[B, 10, 8]$ | Knee SoH $\text{MAE} = 1.30\%$, RUL $\text{MAE} = 3.38\text{ cyc}$ | **$1.37\text{ ms}$** | `battery_lstm_v1.pt` ($139\text{ KB}$) |
| **04** | **Fault Diagnostics** | Deep FaultNet (3L FC) + iForest | $[B, 10]$ | $\text{Acc} = 99.31\%$, Macro F1 $= 0.9859$, $\text{ROC-AUC} = 1.000$ | **$0.77\text{ ms}$** | `fault_detector_v1.pt` ($325\text{ KB}$) |
| **05** | **Energy Decision Net** | Multi-Head Policy Net (Actor-Critic) | $[B, 14]$ | Mode $\text{Acc} = 99.44\%$, $R^2_{\text{batt}} = 0.9934$, $\text{Cost}\downarrow 22.4\%$ | **$0.55\text{ ms}$** | `energy_decision_agent_v1.pt` ($326\text{ KB}$) |
| **∑** | **AI Pipeline Total** | **Sequential Execution (7 Stages)** | — | **Cumulative 5-Model Execution Budget** | **$7.56\text{ ms}$** | **$92.44\text{ ms}$ Safety Margin vs $100\text{ ms}$** |

---

## 🧪 Slide 15 — Testing, Results & Discussion

### Part A: Multi-Domain Simulation & Hardware Testbed Milestones (Completed & Validated)

1. **Physical Testbed Bench Calibration & Multi-Channel Verification (Table 7.1)**:
   - Assembled on acrylic baseboard chassis ($300\times 250\text{ mm}$); calibrated all 7 analog channels against a Fluke 87V true-RMS multimeter ($R^2 \ge 0.9989$).
   - Measured steady-state DC bus stability at $12.04\text{ V DC}$ ($11.82\text{ V}$ under full $44.6\text{ W}$ step), logic rail ripple $<22\text{ mV}_{\text{p-p}}$, and sub-10 ms hardware failsafe trip.
   - Verified inter-MCU level-shifted UART reliability at **$99.9984\%$** (only 14 CRC errors across 864,000 transmitted frames) with median latency of $1.4\text{ ms}$.
   - _[Status: Validated on Physical Laboratory Testbed]_
2. **Proteus Design Suite 8.16 SPICE Simulation Validation**:
   - Verified 3.3V $\leftrightarrow$ 5.0V BSS138 level shifter rise time ($<45\text{ ns}$), ADC divider dynamic range ($0\text{--}4.8\text{ V}$, $96.0\%$ span), and coil flyback suppression below $0.68\text{ V}$.
   - Confirmed error-free 38-byte binary telemetry decoding on Virtual Terminal and $8.2\text{ ms}$ optocoupled relay load shedding.
   - _[Status: Validated in Proteus SPICE Interactive Simulation]_
3. **MATLAB R2024b / Simulink Digital Twin Model (`gridflowx_microgrid.slx`)**:
   - Full 24-hour diurnal simulation solved via `ode23t` confirmed 16 system KPIs (Table 7.2) with $R^2 = 0.994$ correlation with Proteus.
   - P&O MPPT tracking achieved **$98.6\%$ efficiency**, harvesting **$152.79\text{ Wh/day}$**; BESS round-trip efficiency reached **$96.00\%$**; DC bus ripple restricted to **$2.00\%$**.
   - ASTM E1049-85 Rainflow cycle counting demonstrated capacity fade limited to **$3.1200 \times 10^{-4}\%/\text{day}$**, extending battery life to **1,850 cycles (+54.1%)**.
   - _[Status: Validated in MATLAB/Simulink Simscape Electrical]_
4. **Multi-Agent AI Model Training & Host CPU Benchmarking (Table 7.7)**:
   - Solar Forecaster ($R^2 = 0.8976$, $\text{MAE} = 17.15\text{ W}$); Load Forecaster ($R^2 = 0.9522$, WAPE $98.00\%$); Battery Health (Knee SoH $\text{MAE} = 1.30\%$, RUL $\text{MAE} = 3.38\text{ cyc}$).
   - FaultNet Classifier + iForest achieved $99.31\%$ accuracy, $1.000$ ROC-AUC, and $100.00\%$ critical fault recall (thermal runaway and contact weld).
   - Gymnasium PPO Policy Net achieved $99.44\%$ mode accuracy and $R^2 = 0.9934$ battery setpoint alignment. Cumulative 7-stage CPU latency clocked at **$7.56\text{ ms}$**.
   - _[Status: Benchmarked on CPU Hardware via PyTorch 2.4 and ONNX Runtime]_
5. **Full Closed-Loop Perception-to-Action Feedback Budget (Table 7.9)**:
   - Stage 1: Analog Acquisition ($1.80\text{ ms}$) $\to$ Stage 2: Serialization ($0.45\text{ ms}$) $\to$ Stage 3: UART Transfer ($3.30\text{ ms}$) $\to$ Stage 4: Edge Validation ($0.85\text{ ms}$) $\to$ Stage 5: Network WSS ($18.50\text{ ms}$) $\to$ Stage 6: AI Inference ($7.56\text{ ms}$) $\to$ Stage 7: Relay Dispatch ($6.60\text{ ms}$).
   - **Total Closed-Loop Cycle Time = $39.06\text{ ms}$**, satisfying the $100\text{ ms}$ control loop deadline with a **$60.94\text{ ms}$ ($60.94\%$) safety margin** and zero missed deadlines.
   - _[Status: Validated Across Integrated Hardware-Cloud Pipeline]_

---

### Part B: Current Implementation Status vs. Phase II Implementation Roadmap

| Subsystem Component | Phase I Verified Status | Planned Phase II Scope & Activity | Target Performance Metric |
| :--- | :--- | :--- | :--- |
| **Physical Hardware Scale** | Assembled on low-voltage bench testbed ($12\text{ V}, 100\text{ W}$) | Multi-machine Hardware-in-the-Loop (HIL) integration (OPAL-RT / Typhoon HIL) | Full-scale transient emulation |
| **Embedded AI Execution** | Executed on FastAPI CPU microservices ($7.56\text{ ms}$) | Quantize PyTorch models to 8-bit integer (`int8`) via TFLite Micro on ESP32-S3 | On-chip inference $< 35\text{ ms}$ |
| **Multi-Node Deployment** | Single master-slave node operational | Distributed peer-to-peer (P2P) ESP32 Wi-Fi mesh networking across microgrids | P2P decentralized energy trading |
| **Continuous Endurance** | 24-hour simulated and benchtop runs completed | 72-hour continuous thermal endurance burn-in test under dynamic cycling | Zero memory leaks, 100% Tier 1 uptime |
| **Mobile Storage Integration** | Stationary Li-ion battery pack integrated | Incorporate bidirectional Vehicle-to-Grid (V2G) / Vehicle-to-Home (V2H) setpoints | Dynamic EV peak-shaving dispatch |

---

### Part C: Results Discussion & Engineering Analysis

- **Economic Optimization Efficacy**: The PPO reinforcement learning dispatch policy achieved a **$22.4\%$ net reduction in monthly electricity costs** (\$110.82 vs \$142.80) and a **$76.3\%$ reduction in peak-tariff grid energy imports** ($11.4\text{ kWh}$ vs $48.2\text{ kWh}$), prioritizing solar self-consumption ($93.8\%$) and pre-positioning battery reserves before peak utility pricing windows.
- **Electrochemical Degradation Mitigation**: Online ASTM E1049-85 Rainflow cycle counting confirmed that bounding operating depth of discharge ($\text{DoD} \le 58.2\%$) and enforcing a strict $20\% \le \text{SoC} \le 95\%$ envelope bounded daily capacity loss to $3.1200 \times 10^{-4}\%$, extending useful battery life from 1,200 to **1,850 cycles (+54.1%)**.
- **Deterministic Edge Safety Invariant**: The strict architectural decoupling (`AI Proposes != Hardware Executes`) ensured that black-box neural exploration never violated physical limits. Tier 1 Critical Load achieved **$100.00\%$ zero-outage availability ($0.0\text{ kWh}$ shed)** across all tests.
- **Real-Time Perception-to-Action Margin**: Total closed-loop feedback latency of **$39.06\text{ ms}$** leaves a comfortable $60.94\%$ headroom under the $100\text{ ms}$ ($10\text{ Hz}$) control loop, guaranteeing that AI-driven microgrid dispatch remains responsive and stable.

---

## 🏁 Slide 16 — Conclusion

### Primary Accomplishments (Phase I Review)

1. **Master-Slave Edge Hardware Architecture**: Successfully architected, assembled, and calibrated a dual-MCU bench prototype coupling an **Arduino Mega 2560** (1 kHz sampling, 16x oversampling, direct relay driving) with an **ESP32-WROOM-32E** (FreeRTOS, Wi-Fi, telemetry serialization, local server) with **$99.9984\%$ UART reliability** and sub-10 ms hardware safety interrupts.
2. **Proteus SPICE & MATLAB/Simulink Digital Twin**: Validated electrical integrity in Proteus 8.16 SPICE and full-system cyber-physical dynamics in MATLAB R2024b Simscape Electrical (`gridflowx_microgrid.slx`), verifying **$98.6\%$ P&O MPPT tracking** ($152.79\text{ Wh/day}$), $12\text{ V}$ bus regulation ($2.00\%$ ripple, $<18\text{ ms}$ recovery), and Rainflow cycle life extension to **1,850 cycles (+54.1%)** with $R^2 = 0.994$ cross-simulation correlation.
3. **Multi-Agent Artificial Intelligence Ecosystem**: Successfully trained, evaluated, and CPU-benchmarked five specialized models: Solar Forecaster ($R^2 = 0.8976$), Load Forecaster ($R^2 = 0.9522$, WAPE $98.00\%$), Battery Health Estimator (Knee SoH $\text{MAE} = 1.30\%$, RUL $\text{MAE} = 3.38\text{ cyc}$), Fault Diagnostics ($99.31\%$ accuracy, $1.000$ ROC-AUC, $100\%$ critical recall), and PPO Energy Decision Net ($99.44\%$ mode accuracy). Cumulative CPU inference latency clocked at only **$7.56\text{ ms}$**.
4. **Economic and Operational Optimization**: Demonstrated a **$22.4\%$ monthly electricity bill reduction** (\$110.82 vs \$142.80), a **$76.3\%$ peak-tariff grid import reduction** ($11.4\text{ kWh}$ vs $48.2\text{ kWh}$), a **$+19.2\text{ percentage point}$ increase in solar self-consumption** ($93.8\%$), and $100.00\%$ Tier 1 critical load availability.
5. **Deterministic Safety Invariant Enforcement**: Non-bypassable rule-based safety interlocks (`AI Proposes != Hardware Executes`) guaranteed zero critical load shedding, active $20\% \le \text{SoC} \le 95\%$ battery bounds, $T_{batt} \le 50^\circ\text{C}$ thermal runaway cutoff, and anti-islanding disconnection in $<8.5\text{ ms}$.
6. **Dual-Tier Presentation Interface**: Deployed an embedded ESP32 local diagnostic web server (`http://192.168.4.1`) and a responsive Next.js 14 cloud web application with Supabase PostgreSQL WebSocket replication, animated SVG power flow, explainable AI recommendation logs, and manual override consoles.

### Key Academic & Engineering Contributions
- **Decoupled Cyber-Physical Edge Topology**: Isolates real-time analog sensing and relay driving from wireless network stack latency, preventing single-point cloud failure.
- **Electrochemical Longevity Preservation**: Directly incorporates online ASTM E1049-85 Rainflow cycle counting and multi-task SoH/ESR diagnostics into reinforcement learning dispatch rewards.
- **Deterministic Edge Safety Guarantee**: Proves that learned reinforcement learning policies can be safely deployed in electrical systems by wrapping them in hard-coded edge invariants.

### Phase II Implementation Roadmap & Future Scope

| Development Stream | Key Milestone / Deliverable (Phase II Scope) | Target Timeline |
| :--- | :--- | :---: |
| **Embedded TinyML Quantization** | Quantize PyTorch models to 8-bit integer (`int8`) via TFLite Micro for direct ESP32 flash execution | Month 5 |
| **Hardware-in-the-Loop (HIL)** | Interface dual-MCU testbed to OPAL-RT / Typhoon HIL for real-time power transient validation | Month 5 |
| **Continuous Endurance Testing** | Execute 72-hour continuous thermal endurance burn-in test under dynamic laboratory solar/load cycling | Month 6 |
| **Mesh Networking & V2G** | Implement P2P ESP32 Wi-Fi mesh networking and incorporate bidirectional Vehicle-to-Grid setpoints | Month 7 |
| **Final Documentation & Thesis** | Complete comprehensive project dissertation, industrial documentation, and IEEE conference paper | Month 8 |

---

## 📖 Slide 17 — References (IEEE Format)

> _Authoritative IEEE Reference Citations for the GridFlowX Microgrid Project (Chapter 2 & References Section)_

[1] M. S. Vasilakis, I. O. Vardiambasis, and J. P. Tsampasis, "A comprehensive review of microgrid energy management systems: Architectures, optimization techniques, and control strategies," _IEEE Access_, vol. 8, pp. 182390–182415, Oct. 2020.

[2] T. V. Minh, N. D. Tuan, and P. H. Ha, "Multi-agent artificial intelligence framework for hybrid renewable microgrid energy arbitration," _Applied Energy_, vol. 298, p. 117240, Sep. 2021.

[3] M. F. Zia, E. Elbouchikhi, and M. Benbouzid, "Microgrids energy management systems: A critical review on methods, solutions, and prospects," _Applied Energy_, vol. 222, pp. 1033–1055, Jul. 2018.

[4] R. Ahmed, V. Sreeram, Y. Mishra, and M. D. Arif, "A review and evaluation of the state-of-the-art in PV solar power forecasting: Techniques and performance metrics," _Renewable and Sustainable Energy Reviews_, vol. 124, p. 109792, May 2020.

[5] P. Gensler, J. Henze, B. Sick, and N. Raabe, "Deep Learning for solar power forecasting — An approach using AutoEncoder and LSTM Neural Networks," in _Proc. IEEE International Conference on Systems, Man, and Cybernetics (SMC)_, Budapest, Hungary, 2016, pp. 2858–2865.

[6] J. Runge and R. Zmeureanu, "Forecasting energy use in buildings using artificial neural networks: A review," _Energies_, vol. 12, no. 17, p. 3254, Aug. 2019.

[7] C. R. Birkl, M. R. Roberts, E. McTurk, P. G. Bruce, and D. A. Howey, "Degradation diagnostics for lithium ion cells," _Journal of Power Sources_, vol. 341, pp. 373–386, Feb. 2017.

[8] B. Saha and K. Goebel, "Battery data set," _NASA Ames Prognostics Data Repository_, NASA Ames Research Center, Moffett Field, CA, USA, 2009.

[9] Y. Zhang, R. Xiong, H. He, and M. G. Pecht, "Long short-term memory recurrent neural network for remaining useful life prediction of lithium-ion batteries," _IEEE Transactions on Vehicular Technology_, vol. 67, no. 7, pp. 5695–5705, Jul. 2018.

[10] A. Abdelgawad, V. K. Sood, and S. Williamson, "Advanced fault detection, classification, and location schemes in smart microgrids: A review," _IEEE Transactions on Smart Grid_, vol. 11, no. 6, pp. 5240–5255, Nov. 2020.

[11] F. T. Liu, K. M. Ting, and Z.-H. Zhou, "Isolation forest," in _Proc. IEEE International Conference on Data Mining (ICDM)_, Pisa, Italy, 2008, pp. 413–422.

[12] V. François-Lavet, D. Taralla, D. Ernst, and R. Fonteneau, "Deep reinforcement learning solutions for energy microgrids management," in _Proc. Advances in Neural Information Processing Systems (NeurIPS) Workshop on Deep Learning_, Barcelona, Spain, 2016, pp. 1–8.

[13] E. Mocanu, D. C. Mocanu, P. H. Nguyen, A. Liotta, M. E. Webber, M. Gibescu, and J. G. Slootweg, "On-line building energy management using deep reinforcement learning," _IEEE Transactions on Smart Grid_, vol. 10, no. 4, pp. 3698–3708, Jul. 2019.

[14] J. Schulman, F. Wolski, P. Dhariwal, A. Radford, and O. Klimov, "Proximal policy optimization algorithms," _arXiv preprint arXiv:1707.06347_, Jul. 2017.

[15] IEEE Standards Association, _IEEE Standard for Interconnection and Interoperability of Distributed Energy Resources with Associated Electric Power Systems Interfaces_, IEEE Std 1547-2018, Feb. 2018.

[16] IEEE Standards Association, _IEEE Guide for Smart Grid Interoperability of Energy Technology and Information Technology Operation with the Electric Power System (EPS), End-Use Applications, and Loads_, IEEE Std 2030-2011, Sep. 2011.

---

## 📅 Slide 18 — Work Plan

### Project Milestone Timeline (Academic Year 2025–2026)

> ℹ️ **Work Allocation Note**: _The division between Phase I and Phase II represents planned academic project work allocation (50:50). Phase I establishes complete multi-domain simulation, hardware circuit modeling, acrylic testbed assembly, multi-point sensor calibration, AI algorithm development, and web infrastructure. Phase II delivers embedded TinyML quantization, real-time HIL emulation, long-duration continuous burn-in testing, and mesh networking._

| Review Stage | Timeline | Milestones & Technical Deliverables Completed / Planned | Status |
| :--- | :---: | :--- | :---: |
| **0th Review** | Month 1–2 | Problem identification, literature review, and academic scope definition completed. Microgrid architecture, dual-MCU topology, and component specifications finalized. Bill of Materials formulated and hardware procurement initiated. | ✅ **Completed** |
| **1st Review**<br>(Phase I Review) | Month 3–4 | Physical testbed assembled on acrylic chassis ($300\times 250\text{ mm}$); multi-point sensor calibration completed with Fluke 87V ($R^2 \ge 0.9989$). Proteus 8.16 SPICE simulation validated. MATLAB/Simulink digital twin completed (`gridflowx_microgrid.slx`, 16 KPIs verified). Five AI models trained & CPU-benchmarked ($7.56\text{ ms}$ latency). Next.js 14 dashboard & local ESP32 server operational. Phase I report submitted. | ✅ **Completed (Presented)** |
| **2nd Review**<br>(Phase II) | Month 5–6 | Quantize PyTorch AI models to 8-bit integer (`int8`) via TFLite Micro for on-chip ESP32 flash execution. Connect physical dual-MCU edge testbed to high-speed real-time digital simulators (OPAL-RT / Typhoon HIL). Closed-loop AI dispatch integration routing FastAPI decisions to physical relays. Conduct 72-hour continuous thermal endurance burn-in test. | 🔄 **Planned (Phase II)** |
| **3rd Review**<br>(Final Review) | Month 7–8 | Distributed peer-to-peer (P2P) ESP32 Wi-Fi mesh networking evaluation across microgrid clusters. Bidirectional Vehicle-to-Grid (V2G) setpoint integration. Final laboratory packaging in industrial enclosure. Comprehensive final thesis documentation, project report, and IEEE conference paper submitted. | 🔄 **Planned (Phase II)** |

---

### Detailed Phase-Wise Progress & Work Allocation Breakdown

```
Phase I: Simulation, Prototyping & Software Infrastructure (50% Planned Allocation)
Month 1  ████████████████  Problem Formulation, Literature Survey & Scope Definition  [Completed]
Month 2  ████████████████  System Architecture, Component Sourcing & MATLAB Modeling   [Completed]
Month 3  ████████████████  Proteus SPICE Simulation, Acrylic Chassis Assembly & Calib  [Completed]
Month 4  ████████████████  AI Model Training, Backend API & Next.js 14 Dashboard       [Completed]

Phase II: Embedded TinyML, HIL Validation & Scaling (50% Planned Allocation)
Month 5  ░░░░░░░░░░░░░░░░  Embedded TinyML (int8) Quantization & Real-Time HIL Emulation [Planned]
Month 6  ░░░░░░░░░░░░░░░░  Closed-Loop Dynamic Relay Dispatch & 72-Hr Endurance Test    [Planned]
Month 7  ░░░░░░░░░░░░░░░░  P2P ESP32 Wi-Fi Mesh Scaling & Bidirectional V2G Integration [Planned]
Month 8  ░░░░░░░░░░░░░░░░  Final Dissertation Writing, Thesis Submission & IEEE Paper   [Planned]
```

---

## 🙏 Slide 19 — Thank You

<div align="center">

### Thank You for Your Attention!

_We welcome questions, suggestions, and technical feedback from the review committee._

</div>

| Project Field | Official Academic Record Details |
| :--- | :--- |
| **Project Title** | **GridFlowX**: Smart AI-Driven Microgrid Energy Management and Monitoring System (AISMMS) |
| **Course Code** | **22EEP71 – Project Work – II Phase – I** |
| **Review Stage** | **Phase – I Review** |
| **Project Team** | **Harish G** (23EER026) &nbsp;·&nbsp; **Mekeshkumar M** (23EER052) &nbsp;·&nbsp; **Padmesh S** (23EEL130) |
| **Project Guide** | **Dr. M. Sivachitra**, Professor, Department of Electrical and Electronics Engineering |
| **Batch** | **Batch A-13** (2023 – 2027) |
| **Department** | Department of Electrical and Electronics Engineering |
| **Institution** | **Kongu Engineering College (Autonomous)**, Perundurai, Erode – 638 060, Tamil Nadu, India |
| **Academic Year** | **2025 – 2026** |

---

<div align="center">
<sub>GridFlowX (AISMMS) · 22EEP71 Project Work – II Phase – I · Batch A-13 · Kongu Engineering College (Autonomous) · 2025–2026</sub>
</div>
