# CHAPTER 3: PROPOSED METHODOLOGY

## 3.1 Project Objectives

The objective of the proposed **Smart AI-Driven Microgrid Energy Management and Monitoring System** (GridFlowX) is to coordinate photovoltaic (PV) generation, battery energy storage, a utility-derived low-voltage supply, and prioritized electrical loads through embedded control, AI-assisted decision-making, and a connected monitoring platform. The design combines physical measurements with predictive models so that energy-management decisions can account for current operating conditions, anticipated solar generation, load demand, battery condition, and electricity tariffs simultaneously.

The proposed system addresses the following objectives:

- Monitor PV, battery, utility-interface, DC-bus, and load electrical parameters alongside relevant temperatures.
- Coordinate a PV source, a nominal 12 V DC microgrid bus, battery storage, a rectified low-voltage utility interface, and three priority levels of loads.
- Forecast PV generation and electrical demand at multiple future time horizons (15, 30, 45, and 60 minutes).
- Estimate battery State of Health (SoH), Equivalent Series Resistance (ESR), and Remaining Useful Life (RUL) to support degradation-aware scheduling.
- Detect abnormal operating conditions and classify faults to support timely protective action.
- Optimize energy-management decisions using reinforcement learning while retaining deterministic safety checks outside the AI policy.
- Provide local monitoring and supervisory control through embedded devices and a cloud-connected web dashboard.
- Record telemetry, forecasts, decisions, diagnostics, and operator actions for visualization and historical analysis.
- Maintain safe local behaviour when cloud connectivity or telemetry communication is interrupted.

The methodology is organized around the physical power and sensing system, embedded dual-microcontroller control, five specialized AI agents, backend and database services, and operator-facing interfaces. The AI layer provides predictions and candidate actions; the deterministic safety layer remains solely responsible for rejecting or constraining commands that violate configured operating limits.

---

## 3.2 System Block Diagram

The proposed microgrid combines three energy-input paths: a 20 W monocrystalline photovoltaic panel, a lithium-ion battery pack, and a utility-derived low-voltage DC supply. The PV branch is connected through an MPPT DC-DC conversion stage. The battery branch incorporates charging and protection circuitry managed by a Battery Management System (BMS). The utility interface consists of a 230 V AC-to-12 V AC step-down transformer, a W10 bridge rectifier, and a filter capacitor producing a regulated low-voltage DC input for the experimental arrangement. This interface should not be interpreted as a grid-synchronized inverter or as a direct connection of the DC bus to the utility mains.

A nominal 12 V DC bus supplies all load branches and low-power electronics. Voltage and current measurements monitor source and load behaviour, while temperature sensing provides additional information for battery protection and diagnostics. The Arduino Mega 2560 acquires sensor measurements, performs local signal processing, and controls relay outputs. The ESP32-WROOM-32E provides networking, telemetry validation, local supervision, and communication with backend services. A UART connection with BSS138-based logic-level shifting links the two microcontrollers, accommodating the 5 V and 3.3 V logic domains respectively.

A six-channel relay module provides switching for the source branches and prioritized load branches. The three load tiers are designated as critical (Tier 1), important (Tier 2), and deferrable (Tier 3). Load-shedding decisions preserve critical-load priority and remain subject to the embedded deterministic safety logic at all times.

The ESP32 forwards validated telemetry through Wi-Fi to the FastAPI backend. AI services use the incoming measurements and contextual features to generate forecasts, battery-health estimates, fault diagnostics, and candidate energy-management decisions. Supabase PostgreSQL stores timestamped telemetry and all system records. The Next.js dashboard displays live measurements, power-flow information, forecasts, fault events, and approved control options. Commands issued from the dashboard pass through authentication and deterministic safety validation before being forwarded to the edge controller.

![Figure 3.1: Overall Block Diagram of the Proposed GridFlowX System](../infogrphics-V2/figures/figure%203.1%20-%20Block%20Diagram.png)

_**Figure 3.1:** Overall Block Diagram of the Proposed GridFlowX System_

**Table 3.1: Principal System Subsystems and Functions**

| Subsystem          | Main Elements                                                        | Function                                                                              |
| :----------------- | :------------------------------------------------------------------- | :------------------------------------------------------------------------------------ |
| PV generation      | 20 W monocrystalline PV panel and MPPT stage                         | Harvests solar energy and tracks the PV maximum power point                           |
| Battery storage    | 3S lithium-ion battery pack, MPPT charger and BMS                   | Stores energy and supports the DC bus when generation is insufficient                 |
| Utility interface  | 230 V AC-12 V AC transformer, W10 bridge rectifier and filter        | Provides a rectified low-voltage DC supply for the prototype                          |
| Sensing            | Voltage dividers, ACS712 current sensors, DS18B20 temperature probes | Measures electrical and thermal operating conditions                                  |
| Embedded control   | Arduino Mega 2560 and ESP32-WROOM-32E                                | Acquires measurements, validates telemetry, supervises operation and controls relays  |
| Communication      | UART and BSS138 logic-level interface; Wi-Fi (IEEE 802.11)           | Transfers telemetry frames and approved control messages                               |
| AI and backend     | Five AI agents, FastAPI and Supabase PostgreSQL                      | Generates predictions, diagnostics, candidate actions and historical records          |
| User interface     | Next.js 14 dashboard and ESP32 local fallback interface              | Provides real-time monitoring, fault notifications and supervisory interaction        |

---

## 3.3 System Architecture

The GridFlowX system is organized as a four-layer hierarchical architecture that separates physical sensing and actuation, AI inference, cloud persistence, and operator supervision into distinct functional tiers. This layered decomposition ensures that the failure or degradation of any upper layer does not remove protection from the physical microgrid at the lower layers.

- **Layer 1 - Embedded Edge Firmware:** Real-time data acquisition, local control logic, relay actuation, and safety interlocks implemented on the Arduino Mega 2560 and ESP32-WROOM-32E.
- **Layer 2 - Multi-Agent AI Inference Engine:** Intelligent forecasting, battery diagnostics, fault detection, and energy optimization executed by five specialized AI agents within the FastAPI backend.
- **Layer 3 - Backend and Cloud Persistence:** Asynchronous API services, Supabase PostgreSQL data management, authenticated telemetry ingestion, and WebSocket real-time broadcast services.
- **Layer 4 - Supervisory Control and Web UI:** Operator monitoring, energy visualization, AI recommendation display, and human-in-the-loop supervisory control implemented in the Next.js 14 dashboard.

Control signals and supervisory commands flow downward through the layers, while telemetry and status information flow upward. The deterministic safety supervisor, co-located with the AI inference engine in Layer 2, intercepts all candidate control actions before they are forwarded to Layer 1. This design ensures that the learned AI policy cannot be the sole authority for any safety-critical switching operation.

![Figure 3.2: Four-Layer Hierarchical Architecture of GridFlowX](../infogrphics-V2/figures/figure%206.9.png)

_**Figure 3.2:** Four-Layer Hierarchical Architecture of GridFlowX_

---

## 3.4 Circuit Diagram

The circuit schematic represents the principal power, sensing, conditioning, and control connections of the proposed prototype. The PV, battery, and rectified utility branches connect to the low-voltage DC arrangement through their associated conditioning and protection circuits. An LM2596 step-down buck converter provides a regulated 5 V rail for compatible low-voltage circuitry, while an AMS1117-3.3 linear regulator supplies the 3.3 V logic domain required by the ESP32.

Voltage-divider circuits scale measured DC voltages to a range suitable for analog-to-digital conversion. The implemented divider employs R1 = 30 kohm and R2 = 7.5 kohm, yielding an ideal attenuation ratio of 5:1. The measured signal at the ADC input is therefore approximately one-fifth of the source voltage, subject to resistor tolerance, loading effects, and calibration offset. The maximum voltage at each ADC input must remain within the permissible input range of the selected microcontroller.

ACS712 Hall-effect current sensors provide current measurement in selected source and load branches. The ACS712ELCTR-05B variant has a nominal +/-5 A range and a sensitivity of approximately 185 mV/A. The analog output requires calibration for its zero-current offset and operating supply conditions. DS18B20 digital temperature probes communicate through a 1-Wire interface to monitor battery and ambient temperatures; an appropriate pull-up resistor on the data line is required for correct operation.

The Arduino Mega 2560 interfaces with sensors through its analog and digital I/O and drives relay control signals through digital outputs. The ESP32-WROOM-32E communicates with the Arduino through UART at 115200 bps, with the BSS138 logic-level shifter bridging the 5 V and 3.3 V domains. The six-channel relay module switches configured source and load branches according to the implemented hardware mapping. Relay driver current, coil suppression, contact current ratings, and isolation from mains-connected circuitry require validation against the installed components.

The utility input is stepped down and rectified before being applied to the low-voltage system. The transformer and rectifier arrangement constitutes an experimental low-voltage supply interface and does not provide grid synchronization, inverter functionality, anti-islanding protection, or a compliant grid-tied connection.

![Figure 3.3: Proteus Circuit Schematic of the Proposed GridFlowX System](../infogrphics-V2/proteus/proteus-circuit.png)

_**Figure 3.3:** Proteus Circuit Schematic of the Proposed GridFlowX System_

---

## 3.5 AI-Driven Energy Management

The intelligence layer comprises five specialized agents that perform complementary prediction, estimation, diagnosis, and optimization tasks. Their outputs are coordinated to support energy scheduling and supervisory decision-making across the microgrid:

1. **Solar Power Forecasting Agent** - predicts PV generation at 15-, 30-, 45-, and 60-minute horizons using a two-layer residual LSTM network.
2. **Load Forecasting Agent** - predicts aggregate and priority-tier demand at the same forecasting horizons using a horizon-aware LSTM model.
3. **Battery Health Monitoring Agent** - estimates SoH, ESR, and RUL from battery operating history using a multi-task LSTM architecture.
4. **Fault Detection and Diagnosis Agent** - screens telemetry for anomalies using an Isolation Forest and classifies eight predefined fault categories using the Deep FaultNet classifier.
5. **Energy Management and Decision Agent** - uses a Proximal Policy Optimization (PPO) actor-critic policy to propose optimal source dispatch setpoints and relay states.

The AI services execute within the backend environment, while immediate hardware protection remains exclusively at the embedded edge. Policy-proposed actions are checked against deterministic safety rules before being forwarded to the physical controller. This separation prevents the learned policy from being the sole authority for any safety-critical switching operation.

### 3.5.1 AI Agent Architecture and Orchestration

The agents share a common set of timestamped telemetry and contextual features as inputs, but each model has a distinct input representation, internal architecture, and output format. Forecasting agents provide forward-looking estimates; the battery agent provides degradation indicators; the fault agent provides anomaly scores and fault class labels; and the optimization agent converts the current system state into candidate operating actions.

The sequential inference pipeline operates as follows: validate incoming telemetry; calculate derived features; run fault screening and classification; generate solar and load forecasts; estimate battery health indicators; obtain a candidate action from the PPO policy; apply the deterministic safety envelope; persist approved decisions; and broadcast results to connected dashboard clients. If data are missing, stale, malformed, or outside plausible physical bounds, the affected AI outputs are marked invalid rather than treated as trustworthy.

**Table 3.2: AI Agent Summary - Algorithm, Inputs, Outputs, and Training Data**

| AI Agent            | Algorithm                                    | Input Dim.  | Output                                              | Training Data Source                                   |
| :------------------ | :------------------------------------------- | :---------- | :-------------------------------------------------- | :----------------------------------------------------- |
| Solar forecasting   | Two-layer residual LSTM, hidden dim. 64      | 9 features  | Four-horizon PV power forecast (W)                  | Kaggle Solar Power Generation Dataset                  |
| Load forecasting    | Horizon-aware residual LSTM, hidden dim. 64  | 10 features | Four-horizon aggregate and tier-disaggregated load  | UCI Household Electric Power Consumption Dataset       |
| Battery health      | Multi-task LSTM, hidden dim. 64              | 8 features  | SoH (%), ESR (mOhm), RUL (cycles)                  | NASA Ames PCoE Battery Aging Datasets (B0005-B0018)    |
| Fault detection     | Isolation Forest (200 trees) + Deep FaultNet | 12 features | Anomaly score and 8-class fault label               | Microgrid fault benchmark and labelled simulation data |
| Energy optimization | PPO actor-critic, shared MLP trunk 128 units | 16-D state  | Discrete energy mode + continuous setpoints         | Custom Gymnasium MicrogridEnv simulation environment   |

### 3.5.2 Solar Power Forecasting Agent

The Solar Power Forecasting Agent uses a two-layer residual Long Short-Term Memory (LSTM) network to estimate PV output power at four future horizons: 15, 30, 45, and 60 minutes ahead. The model captures temporal dependencies in PV output alongside meteorological and time-contextual features. The input feature vector is:

$$
\mathbf{x}_{\text{solar}} = \left[P_{pv},\, V_{pv},\, I_{pv},\, G_{irr},\, T_{amb},\, T_{mod},\, \Delta T,\, \sin(\text{ToD}),\, \cos(\text{ToD})\right]
$$

The historical window spans 96 time steps (24 hours at 15-minute resolution). The first LSTM layer produces a hidden representation $h^{(1)} = \text{LSTM}_1(x_t, h_{t-1}^{(1)})$, and the second layer applies a residual skip connection $h^{(2)} = \text{LSTM}_2(h^{(1)}) + h^{(1)}$. The normalized representation $h_{\text{norm}} = \text{LayerNorm}(h^{(2)})$ feeds a linear output projection that simultaneously produces the four-step forecast:

$$
\hat{\mathbf{P}}_{\text{PV}}(t) = \left[\hat{P}_{\text{PV}}(t+15),\; \hat{P}_{\text{PV}}(t+30),\; \hat{P}_{\text{PV}}(t+45),\; \hat{P}_{\text{PV}}(t+60)\right]
$$

The model is trained using the Huber loss function with $\delta = 1.0$ and the AdamW optimizer. For prediction error $e = y - \hat{y}$, the Huber loss is:

$$
L_\delta(e) = \begin{cases} \dfrac{1}{2}e^2, & |e| \leq \delta,\\ \delta\!\left(|e| - \dfrac{1}{2}\delta\right), & |e| > \delta. \end{cases}
$$

The quadratic region penalizes small errors smoothly, while the linear region reduces the influence of outliers. Solar forecasts support battery charging decisions, source scheduling, and anticipation of reduced generation periods.

![Figure 3.4: Dual-Stream Residual LSTM Architecture for Multi-Horizon Solar Generation Forecasting](../infogrphics-V2/figures/figure%206.2.png)

_**Figure 3.4:** Dual-Stream Residual LSTM Architecture for Multi-Horizon Solar Generation Forecasting_

### 3.5.3 Load Forecasting Agent

The Load Forecasting Agent uses a horizon-aware residual LSTM model to estimate aggregate electrical demand at 15-, 30-, 45-, and 60-minute horizons. The model accounts for historical active and reactive power, time-of-day patterns, day-of-week effects, ambient temperature, and per-tier sub-metering signals. The input feature vector is:

$$
\mathbf{x}_{\text{load}} = \left[P_{\text{load}},\, Q_{\text{load}},\, V_{\text{grid}},\, I_{\text{load}},\, \text{Sub}_1,\, \text{Sub}_2,\, \text{Sub}_3,\, \sin(\text{ToD}),\, \cos(\text{ToD})\right]
$$

The aggregate forecast is disaggregated across the three priority tiers using learned allocation coefficients:

$$
\hat{L}_i(t) = \alpha_i\, \hat{L}_{\text{total}}(t), \qquad i \in \{1,\, 2,\, 3\},
$$

where $\hat{L}_i(t)$ is the estimated demand for Tier $i$ and $\hat{L}_{\text{total}}(t)$ is the predicted aggregate. The allocation coefficients satisfy $\sum_{i=1}^{3}\alpha_i = 1$ and $\alpha_i \geq 0$. Model performance is evaluated using Weighted Absolute Percentage Error (WAPE):

$$
\mathrm{WAPE} = \frac{\sum_{t=1}^{N}\bigl|y_t - \hat{y}_t\bigr|}{\sum_{t=1}^{N}|y_t|} \times 100\,\%.
$$

Load forecasts inform proactive scheduling and load planning. Critical-load priority is enforced by the deterministic supervisor and is not inferred solely from the forecast.

![Figure 3.5: Horizon-Aware Residual LSTM Architecture for Tier-Disaggregated Load Demand Forecasting](../infogrphics-V2/figures/figure%206.3.png)

_**Figure 3.5:** Horizon-Aware Residual LSTM Architecture for Tier-Disaggregated Load Demand Forecasting_

### 3.5.4 Battery Health Monitoring Agent

The Battery Health Monitoring Agent uses a shared LSTM representation with three specialized output heads to simultaneously estimate State of Health (SoH), Equivalent Series Resistance (ESR), and Remaining Useful Life (RUL). The eight-dimensional input feature vector is:

$$
\mathbf{x}_t = \left[V_{\text{cell}},\, I_{\text{batt}},\, T_{\text{cell}},\, \frac{dV}{dt},\, \frac{dT}{dt},\, \text{Ah}_{\text{throughput}},\, \text{CycleCount},\, \text{AvgDoD}\right]
$$

Battery SoH is defined as the ratio of currently available capacity to rated nominal capacity:

$$
\mathrm{SoH}(\%) = \frac{Q_{\text{current}}}{Q_{\text{nominal}}} \times 100.
$$

ESR quantifies internal resistive losses, while RUL is defined as the estimated number of remaining charge-discharge cycles until the battery reaches the end-of-life criterion of 70% SoH:

$$
\mathrm{RUL} = \min\left\{k \in \mathbb{N} \;\middle|\; \mathrm{SoH}(t+k) \leq 70\%\right\}.
$$

The model is trained with a weighted multi-task loss objective:

$$
\mathcal{L}_{\text{MTL}} = w_{\text{SoH}}\,\mathcal{L}_{\text{SoH}} + w_{\text{ESR}}\,\mathcal{L}_{\text{ESR}} + w_{\text{RUL}}\,\mathcal{L}_{\text{RUL}},
$$

with loss weights $w_1 = 1.0$, $w_2 = 0.5$, and $w_3 = 0.2$ applied to the SoH (MSE), ESR (Huber, $\delta = 1.0$), and RUL (MSE) heads respectively. The shared backbone enables the model to learn common temporal degradation patterns while the task-specific heads produce accurate individual estimates. The model is trained on NASA Ames Prognostics Center of Excellence lithium-ion aging datasets B0005, B0006, B0007, and B0018.

Battery-health outputs are used to avoid aggressive cycling, to inform charge and discharge setpoints, and to flag the need for maintenance inspection. Estimated SoH and RUL are reported as model predictions rather than direct sensor measurements.

![Figure 3.6: Multi-Task LSTM Architecture for Simultaneous Battery SoH, ESR, and RUL Estimation](../infogrphics-V2/figures/figure%206.4_battery_health_lstm.png)

_**Figure 3.6:** Multi-Task LSTM Architecture for Simultaneous Battery SoH, ESR, and RUL Estimation_

### 3.5.5 Fault Detection and Diagnosis Agent

The Fault Detection and Diagnosis Agent combines an unsupervised Isolation Forest with a supervised feedforward neural classifier designated Deep FaultNet. The Isolation Forest screens incoming telemetry for anomalous patterns; samples exceeding the anomaly score threshold $s(x) > \tau$ are forwarded to FaultNet for class identification. The Isolation Forest is configured with 200 trees, and FaultNet employs a three-layer fully connected network with hidden dimension $d = 128$ producing an eight-class softmax probability distribution.

The telemetry input vector contains 12 features:

$$
\mathbf{x} = \left[V_{pv},\, I_{pv},\, V_{\text{batt}},\, I_{\text{batt}},\, V_{\text{grid}},\, I_{\text{grid}},\, V_{\text{bus}},\, I_{\text{load}},\, T_{\text{batt}},\, T_{\text{amb}},\, \frac{dV}{dt},\, \frac{dI}{dt}\right]
$$

The eight fault classes and their associated supervisory responses are summarized in Table 3.3.

**Table 3.3: Fault Classification Classes and Supervisory Actions**

| Class | Condition                       | Supervisory Response                                         |
| :---: | :------------------------------ | :----------------------------------------------------------- |
| 0     | Normal operation                | Retain standard PPO optimal dispatch                         |
| 1     | PV shading or soiling           | Adjust MPPT operating point; log panel-soiling warning       |
| 2     | Battery thermal overtemperature | Open battery relay; force I_batt = 0; activate failsafe      |
| 3     | DC-bus capacitor wear           | Inhibit step-load inrush transients; raise maintenance alert |
| 4     | Relay contact welding           | Engage master protection relay; de-energize bus; raise alarm |
| 5     | Current-sensor bias or drift    | Engage software Kalman estimator; compensate offset bias     |
| 6     | AC grid voltage sag or loss     | Open AC grid contactor; isolate microgrid to islanded mode   |
| 7     | Inverter or converter overload  | Shed Tier 3 and Tier 2 loads; preserve inverter power rating |

A model classification represents an indication for supervisory response, not proof that a physical fault has occurred. Fault responses are based on class severity, classification confidence, corroborating measurements, and deterministic safety rules.

![Figure 3.7: Two-Tier Hybrid AI Fault Detection, Isolation, and Protective Relay Trip Decision Flowchart](../infogrphics-V2/figures/figure%206.5_hybrid_fault_detection.png)

_**Figure 3.7:** Two-Tier Hybrid AI Fault Detection, Isolation, and Protective Relay Trip Decision Flowchart_

### 3.5.6 Energy Management and Decision Agent

The Energy Management and Decision Agent uses Proximal Policy Optimization (PPO) with an actor-critic architecture implemented in a custom Gymnasium environment named `MicrogridEnv`. The 16-dimensional state vector $s_t$ encodes the complete operational context:

$$
s_t = \left[P_{pv},\, P_{\text{load}},\, \text{SoC},\, \text{SoH},\, T_{\text{batt}},\, C_{\text{ToU}}(t),\, C_{\text{ToU}}(t+1),\, \hat{P}_{pv}(t+15\text{m}),\ldots,\hat{P}_{pv}(t+60\text{m}),\, \hat{P}_{\text{load}}(t+15\text{m}),\ldots,\hat{P}_{\text{load}}(t+60\text{m}),\, \text{GridStatus},\, \text{CommState}\right]
$$

The shared multi-layer perceptron (MLP) policy trunk comprises three fully connected layers (16-128-128-64, Tanh activations) that produce a shared latent feature representation $z \in \mathbb{R}^{64}$. The actor network branches into three output heads: a five-class softmax for the discrete energy management mode (Solar Primary, Battery Assist, Grid Fallback, Shed Tier 3, Shed Tiers 2+3), a Gaussian parameterization for the continuous battery current setpoint (range +/-10 A), and a tanh-scaled output for the continuous grid power exchange setpoint (range 0-1000 W). The critic network produces the scalar state value estimate $V_\phi(s_t)$.

PPO optimizes a clipped surrogate objective to prevent destructively large policy updates:

$$
\mathcal{L}^{\text{CLIP}}(\theta) = \mathbb{E}_t\!\left[\min\!\left(r_t(\theta)\hat{A}_t,\;\operatorname{clip}\!\left(r_t(\theta),\,1-\varepsilon,\,1+\varepsilon\right)\hat{A}_t\right)\right],
$$

where $r_t(\theta)$ is the probability ratio of the updated to reference policy, $\hat{A}_t$ is the Generalized Advantage Estimate (GAE, $\lambda = 0.95$), and $\varepsilon$ is the clipping parameter. The reward function penalizes operating cost, battery degradation, load shedding, and safety constraint violations:

$$
R_t = -\!\left(w_1\, C_{\text{cost}} + w_2\, P_{\text{deg}} + w_3\, P_{\text{shed}} + w_4\,\mathbb{1}_{\text{viol}}\right),
$$

where the time-of-use grid cost is $C_{\text{grid}}(t) = P_{\text{grid,import}}(t)\; C_{\text{ToU}}(t)\; \Delta t$ and the battery degradation penalty is $P_{\text{deg}} = \beta_{\text{deg}}\, |I_{\text{batt}}|^2\, \mathrm{ESR}$.

A high penalty coefficient is assigned to load-shedding events, particularly those affecting Tier 1 critical loads, to strongly discourage supply interruption. Regardless of the learned reward signal, critical-load protection and all electrical operating limits are enforced by the deterministic safety envelope, which checks battery SoC bounds (20-95%), overtemperature conditions (threshold: 50 deg C), grid-interface limits, minimum relay dwell time (2 seconds), and command validity before any action reaches the physical hardware.

![Figure 3.8: PPO Actor-Critic Multi-Head Policy and Value Network Architecture for Energy Management](../infogrphics-V2/figures/figure%206.6_ppo_energy_management.png)

_**Figure 3.8:** PPO Actor-Critic Multi-Head Policy and Value Network Architecture for Energy Management_

---

## 3.6 IoT-Integrated Web Application

The IoT-integrated web application connects the embedded microgrid to cloud services and a browser-based monitoring interface. It is designed to display real-time measurements, historical trends, AI forecasts, battery-health estimates, fault notifications, and approved supervisory controls. The platform combines the ESP32 gateway, Wi-Fi connectivity, a FastAPI service layer, Supabase PostgreSQL, and a Next.js 14 dashboard.

### 3.6.1 Web and Cloud Architecture

The web application uses Next.js 14 with the App Router, React, TypeScript, and Zustand for the user interface and client-side state management. Tailwind CSS provides responsive styling, while Recharts and animated SVG components visualize telemetry, power-flow diagrams, forecasts, and diagnostic outputs. FastAPI, served by Uvicorn as an ASGI server, provides all backend endpoints. Supabase PostgreSQL 15.1 stores time-series telemetry and all associated system records under row-level security (RLS) policies.

REST APIs handle structured requests including telemetry submission, AI decision requests, and operator control overrides. WebSocket connections, utilizing Supabase's Change Data Capture (CDC) real-time engine, deliver sub-50 ms telemetry and AI-result updates to connected dashboard clients. This architecture decouples the presentation layer from device-specific acquisition and actuation while providing a unified, consistent view of system state.

![Figure 3.9: Web Application and Cloud Data Synchronization Architecture](../infogrphics-V2/figures/figure%203.6-Web%20and%20Cloud%20Application%20Architecture.png)

_**Figure 3.9:** Web Application and Cloud Data Synchronization Architecture_

### 3.6.2 IoT Data Acquisition and Cloud Integration

The Arduino Mega 2560 acquires sensor measurements at a configured sampling rate, performs basic digital filtering and signal conditioning, and serializes readings into a structured 38-byte binary telemetry frame. The ESP32 receives each frame through UART and verifies its synchronization header, sequence identifier, and CRC-8 checksum (polynomial $x^8 + x^2 + x + 1$, hexadecimal value `0x07`) before preparing the data for Wi-Fi transmission. Frames failing validation are discarded. A monotonically increasing sequence identifier allows the gateway to detect missed or repeated frames, and configurable communication timeouts identify loss of contact with the Arduino.

The UART frame includes synchronization bytes, a sequence identifier, scaled PV measurements, battery measurements including SoC and SoH fields, battery temperature, DC-bus voltage, load power, relay-state bits, fault and failsafe flags, and reserved bytes for future extension. After validation, the ESP32 serializes accepted measurements into a structured JSON payload and transmits it to the FastAPI backend via HTTPS POST to `/api/v1/telemetry`. The backend performs schema validation before persisting the record to Supabase PostgreSQL and making it available to AI services and dashboard clients.

**Table 3.4: Telemetry Payload Data Groups**

| Data Group              | Example Fields                                                           | Purpose                                                    |
| :---------------------- | :----------------------------------------------------------------------- | :--------------------------------------------------------- |
| Device metadata         | Device ID, timestamp, sequence number                                    | Identifies the source and ordering of measurements         |
| Solar generation        | PV voltage (V), PV current (A), PV power (W)                             | Monitors renewable generation from the PV panel            |
| Utility interface       | Grid voltage (V), grid current (A), grid power (W)                       | Monitors the utility-derived low-voltage supply            |
| Battery                 | Battery voltage (V), current (A), SoC (%), SoH (%), temperature (deg C) | Supports charge/discharge supervision and health analytics |
| DC bus and load         | DC-bus voltage (V), total load power (W), per-tier relay states          | Monitors bus stability and load demand                     |
| Control and diagnostics | Relay state bitmask, fault class flags, failsafe activation state        | Records control state and abnormal operating conditions    |

The telemetry schema explicitly distinguishes between directly measured quantities and AI-estimated fields. SoH, ESR, and RUL are model estimates stored and displayed with appropriate labelling, separate from raw sensor measurements.

![Figure 3.10: Edge-to-Cloud Telemetry Data Flow Pipeline](../infogrphics-V2/figures/figure%203.7%20-%20Edge-to-Cloud%20Telemetry%20Data%20Flow.png)

_**Figure 3.10:** Edge-to-Cloud Telemetry Data Flow Pipeline_

### 3.6.3 Backend and Real-Time Services

The FastAPI backend, served by Uvicorn, exposes authenticated endpoints for telemetry ingestion, AI energy decisions, operator overrides, and system health monitoring. The documented API surface is:

| Method | Endpoint                     | Purpose                                                          |
| :----- | :--------------------------- | :--------------------------------------------------------------- |
| `POST` | `/api/v1/telemetry`          | Receives, validates, and persists edge telemetry                 |
| `WS`   | `/ws/telemetry`              | Streams real-time telemetry and AI updates to dashboard clients  |
| `POST` | `/api/v1/ai/energy-decision` | Coordinates AI inference pipeline and returns approved decisions |
| `POST` | `/api/v1/control/override`   | Processes an authenticated, safety-validated operator override   |
| `GET`  | `/api/v1/system/status`      | Reports backend, database, and model service health              |

Incoming telemetry payloads are validated against a strict Pydantic schema including type checks, allowable physical ranges, timestamp continuity, and device identity verification. The AI inference service coordinates the five agents sequentially, applying the deterministic safety envelope to all candidate actions before any approved decision is persisted in Supabase or broadcast over WebSocket. Failures in model loading, inference, data validation, or database connectivity are logged and cannot cause an unvalidated command to reach the physical relay outputs.

The Supabase PostgreSQL database is organized around six logical tables: `telemetry_readings`, `ai_decisions`, `ai_forecasts`, `battery_analytics`, `fault_logs`, and `audit_logs`. These records support time-based queries and maintain traceable links between raw measurements, AI recommendations, fault events, and operator actions for post-event analysis and accountability.

![Figure 3.11: FastAPI Asynchronous Telemetry Ingestion, Schema Validation, and Real-Time WebSocket Broadcast Architecture](../infogrphics-V2/figures/figure%206.7-Backend%20and%20Real-Time%20Services.png)

_**Figure 3.11:** FastAPI Asynchronous Telemetry Ingestion, Schema Validation, and Real-Time WebSocket Broadcast Architecture_

![Figure 3.12: Supabase PostgreSQL Relational Schema Entity-Relationship Diagram](../infogrphics-V2/figures/figure%206.8_supabase_database_schema.png)

_**Figure 3.12:** Supabase PostgreSQL Relational Schema Entity-Relationship Diagram_

### 3.6.4 AI Analytics and Visualization

The dashboard presents telemetry and AI outputs in an integrated view that allows an operator to understand current operation and anticipated system changes. The principal dashboard views include:

- PV voltage, current, and power with 15-to-60-minute generation forecasts and confidence bands.
- Battery voltage, current, temperature, SoC, SoH, ESR, and RUL estimates with trend indicators.
- Utility-interface and DC-bus measurements.
- Aggregate load demand and the energization status of the three priority tiers.
- Animated SVG power-flow topology summarizing source contributions and load distribution.
- Fault class, anomaly confidence score, event timestamp, and protective action taken.
- AI-generated energy mode, dispatch setpoints, forecast horizons, and decision status.
- Historical telemetry trends, AI forecast histories, and operator audit records retrieved from Supabase.

Visualizations explicitly distinguish current measured values from model predictions and estimates. Fault severity and command approval status are presented unambiguously, and stale telemetry is flagged rather than silently treated as live data.

![Figure 3.13: Dashboard Visualization and Supervisory Control Interaction Architecture](../infogrphics-V2/figures/figure%206.5-Supervisory%20Control%20and%20Remote-Command%20Workflow.png)

_**Figure 3.13:** Dashboard Visualization and Supervisory Control Interaction Architecture_

### 3.6.5 Supervisory Control and Human-in-the-Loop Interaction

The dashboard supports human-in-the-loop (HITL) supervision. An operator reviews system status, forecasts, AI recommendations, and fault notifications, then may submit a permitted manual override command when required. The control pathway enforces the principle of **"AI proposes; the deterministic safety envelope disposes."** Candidate actions - whether AI-generated or operator-initiated - are not forwarded directly to relay outputs.

The supervisor verifies that the request is authenticated (Bearer JWT), that the command conforms to the allowed override schema, that critical-load priority is maintained, and that configured battery SoC limits (20-95%), overtemperature threshold (50 deg C), minimum relay dwell time (2 s), and command freshness constraints are satisfied. Approved commands are forwarded over HTTPS to the ESP32 and subsequently to the Arduino Mega 2560 for physical actuation. Rejected requests produce a clear status message to the operator and do not alter the last accepted safe system state. All supervisory interactions are logged to the `audit_logs` table with operator identity, timestamp, previous state, new state, and originating IP address.

![Figure 3.14: Human-in-the-Loop Supervisory Manual Override and Safety Validation Workflow](../infogrphics-V2/figures/figure%206.6AI%20Analytics%20and%20Dashboard%20Visualization_.png)

_**Figure 3.14:** Human-in-the-Loop Supervisory Manual Override and Safety Validation Workflow_

### 3.6.6 Real-Time Monitoring and Local Fallback Interface

The ESP32 hosts a local web interface accessible over the local network that presents selected system measurements and relay status independently of the cloud dashboard. Local monitoring reduces dependence on cloud services for basic operational visibility and provides a fallback display when network connectivity to the backend is unavailable.

FreeRTOS tasks on the ESP32 partition UART processing and safety-critical checks from JSON construction and Wi-Fi transmission across the dual cores. A bounded queue buffers formatted telemetry payloads during short network interruptions; queue overflow and stale-payload conditions are handled explicitly, and an old queued command is never re-applied as a current supervisory instruction. When the cloud connection is unavailable, the edge controller continues to enforce all locally configured safety rules: invalid UART frames are rejected, timeouts are detected, and remote commands are disabled until the communication path is validated. The configured safe fallback relay state is maintained until normal operation is confirmed.

![Figure 3.15: Real-Time Monitoring Workflow and ESP32 Local Fallback Architecture](../infogrphics-V2/figures/figure%206.11Real-Time%20Monitoring%20Workflow%20.png)

_**Figure 3.15:** Real-Time Monitoring Workflow and ESP32 Local Fallback Architecture_

---

## 3.7 System Integration and Communication

The complete GridFlowX system integrates power conversion, sensing, embedded edge control, communication, AI inference, cloud data storage, and operator supervision into a unified operational platform. The telemetry data pathway and control command pathway are architecturally distinct yet functionally coordinated through the backend safety envelope.

### 3.7.1 Telemetry and Data Flow

1. Sensors measure source, battery, DC-bus, load, and temperature parameters at each sampling interval.
2. The Arduino Mega 2560 acquires, conditions, and scales measurements, then assembles a structured 38-byte binary telemetry frame with CRC-8 checksum.
3. UART at 115200 bps transfers the frame through the BSS138 logic-level interface to the ESP32-WROOM-32E.
4. The ESP32 validates the frame structure, monitors sequence continuity and checksum correctness, and serializes accepted data into a JSON payload for network transmission.
5. Wi-Fi carries the JSON telemetry to the FastAPI backend over HTTPS.
6. The backend validates the payload schema and stores timestamped records in Supabase PostgreSQL.
7. AI services process validated data to produce PV and load forecasts, battery-health estimates, fault diagnostics, and candidate energy-management actions.
8. The backend broadcasts telemetry and AI results to the Next.js dashboard through WebSocket connections with latency under 50 ms.

### 3.7.2 Control and Decision Flow

1. The energy-management agent generates a candidate set of control actions from the current 16-dimensional system state vector.
2. The deterministic safety envelope checks the candidate action against all operating constraints and command validity rules.
3. The backend persists the approved decision to `ai_decisions` and broadcasts it to connected clients.
4. The ESP32 receives the command and verifies its freshness, schema, and local permissibility before forwarding it.
5. The Arduino Mega 2560 drives the configured relay outputs according to the approved command.
6. Updated relay states and new measurements are returned through the telemetry pathway in the next reporting cycle.
7. The dashboard reflects the updated system state and records the action in the operator audit log.

![Figure 3.16: End-to-End System Integration and Communication Architecture](../infogrphics-V2/figures/figure%206.10End-to-End%20System%20Integration%20and%20Communication.png)

_**Figure 3.16:** End-to-End System Integration and Communication Architecture_

The division of responsibility is fundamental to system safety. The AI agents provide predictions and candidate actions; the backend coordinates data ingestion, inference, storage, and operator communication; and the edge controllers perform measurement acquisition and physical switching exclusively under deterministic constraints. Network services alone do not constitute the mechanism protecting the hardware.

The following integration checks must be completed prior to system commissioning:

- Confirm sensor calibration, ADC scaling, grounding, and measurement ranges for all instrumented points.
- Verify the UART frame length, field offsets, byte order, scaling factors, checksum implementation, and timeout behaviour against the firmware implementation.
- Confirm that each relay channel maps to the intended source or load branch and that switching interlocks prevent unsafe source-to-source or cross-tier combinations.
- Validate battery SoC, overtemperature, and charge current thresholds against the installed battery and BMS specification.
- Confirm that the grid-voltage safety threshold corresponds to the actual sensing point, conversion ratio, and physical operating range.
- Test system behaviour under loss of Wi-Fi, backend unavailability, invalid telemetry, stale commands, and AI model inference failure.
- Ensure that all AI-generated actions are constrained by a verified deterministic safety path before relay actuation occurs.
- Clearly distinguish simulation results, dataset benchmark metrics, and measurements obtained directly from the physical prototype in all reported performance figures.

---

## 3.8 Methodology Summary

The proposed methodology integrates a low-voltage microgrid prototype with embedded sensing and dual-microcontroller control, five specialized AI agents, and an IoT-connected web platform into a unified, research-demonstrable system. The 20 W monocrystalline PV panel, 3S lithium-ion battery pack, and rectified low-voltage utility interface supply the nominal 12 V DC bus, while voltage-divider, ACS712 current sensor, and DS18B20 temperature sensor arrays provide comprehensive operating measurements. The Arduino Mega 2560 manages sensor acquisition and relay control; the ESP32-WROOM-32E validates telemetry, hosts the local fallback interface, and connects the edge system to cloud services over Wi-Fi.

The five-agent AI layer - comprising residual LSTM solar and load forecasters, a multi-task LSTM battery health estimator, a two-tier hybrid fault detector, and a PPO reinforcement learning energy optimizer - collectively provides predictive intelligence without replacing deterministic hardware protection. FastAPI coordinates telemetry ingestion and AI inference; Supabase PostgreSQL provides persistent, auditable storage of all system records; and the Next.js 14 dashboard presents live telemetry, AI analytics, diagnostics, and supervisory controls to the operator.

All candidate AI actions and operator override commands are subject to deterministic safety validation before reaching the physical relay outputs. Local safety supervision and defined communication-failure fallback behaviour are essential design requirements, ensuring that loss of cloud connectivity does not remove protection from the microgrid or its connected loads. The final implementation is validated through circuit verification, sensor calibration, MATLAB/Simulink simulation, software integration testing, and controlled hardware trials as documented in the subsequent chapters.
