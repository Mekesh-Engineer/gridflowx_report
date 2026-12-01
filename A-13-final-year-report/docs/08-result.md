# CHAPTER 7: RESULTS AND DISCUSSION

## 7.1 Hardware Prototype

The physical hardware testbed of the GridFlowX platform was assembled, mounted, and calibrated on an insulated, rigid acrylic baseboard chassis ($300\text{ mm} \times 250\text{ mm}$). The experimental prototype serves as the empirical edge node, integrating renewable solar generation, lithium-ion battery storage, an emulated AC grid intertie, a 3-tier prioritized load bank, multi-channel sensory acquisition, galvanic isolation, and local real-time telemetry display.

Figure 7.1 shows the physical hardware prototype testbed operating on the laboratory test bench, captured from both an overall testbed perspective with the solar PV panel and a detailed top-down view of the chassis layout.

![Figure 7.1(a) Complete Experimental Hardware Testbed Setup with Monocrystalline Solar PV Panel](../image/Hardware%20prototype/IMG_20261010_094707.jpg)  
_Figure 7.1(a): Complete Experimental Hardware Testbed Setup with Monocrystalline Solar PV Panel_

![Figure 7.1(b) Top-Down Detailed View of Assembled Baseboard Chassis and Interfacing Subsystems](../image/Hardware%20prototype/IMG_20261010_094714.jpg)  
_Figure 7.1(b): Top-Down Detailed View of Assembled Baseboard Chassis and Interfacing Subsystems_

The physical prototype integrates seven core hardware subsystems arranged systematically across the baseboard:

1. **Renewable Solar Photovoltaic Generation:** A $20\text{ W}$ monocrystalline solar PV module ($V_{mp} = 18.0\text{ V}, I_{mp} = 1.11\text{ A}, V_{oc} = 21.6\text{ V}, I_{sc} = 1.28\text{ A}$) deployed alongside the chassis serves as the primary green DC energy source, interfaced via polarized terminal blocks with inline Schottky reverse-blocking protection.
2. **Lithium-Ion Energy Storage (BESS) & Battery Management:** A $12\text{ V}$ 3S Lithium-ion (18650) battery pack housed in a rigid chassis-mounted battery holder, integrated with an onboard Battery Management System (BMS) circuit board providing continuous overcurrent, overvoltage, cell-balancing, and short-circuit protection, controlled by a dedicated master power toggle switch.
3. **Emulated Utility Grid Power Supply:** A SERVO step-down isolation transformer ($230\text{ VAC} \to 12\text{ VAC}, 1\text{ A}$) coupled with a silicon full-wave bridge rectifier module and electrolytic capacitor filter bank ($2200\ \mu\text{F}$) positioned at the bottom right of the chassis to simulate utility grid power injection.
4. **3-Tier Prioritized Load Bank:** Three physical lamp sockets mounted on the left side of the chassis, establishing a prioritized load-shedding hierarchy:
   - _Tier 1 (Critical Load):_ Non-sheddable essential circuit preserved under a strict $100.0\%$ zero-outage invariant.
   - _Tier 2 (High-Priority Load):_ Operating load shed only during severe multi-source power deficits.
   - _Tier 3 (Sheddable Load):_ Non-critical load shed immediately when battery SoC falls below safety thresholds.
5. **Optocoupled Switching & Actuation Unit:** Optocoupled 5V DC coil relay modules with Songle SPDT contacts ($10\text{ A} @ 250\text{ VAC} / 10\text{ A} @ 30\text{ VDC}$) providing $5.0\text{ kV}_{\text{RMS}}$ galvanic isolation and executing sub-10 ms power routing and load disconnection via active-LOW microcontroller signals.
6. **Sensory Transducers & Signal Conditioning:** Non-invasive Allegro ACS712 Hall-effect linear current sensors for branch current measurement ($I_{pv}, I_{batt}, I_{grid}, I_{load}$), precision 5:1 metal-film resistive voltage divider networks ($30\text{ k}\Omega / 7.5\text{ k}\Omega$), Maxim DS18B20 1-Wire waterproof thermal probes, and custom perfboard distribution circuitry equipped with status indicator LEDs (green and red) and test pushbuttons.
7. **Edge Microcontroller Core & Telemetry Display:** Master-slave processing architecture (Arduino Mega 2560 slave executing $16\times$ ADC oversampling and relay actuation; ESP32-WROOM-32E master handling telemetry serialization and safety supervision) coupled to an onboard 16×2 character alphanumeric LCD display with PCF8574 I²C backpack mounted at the top of the chassis for real-time edge telemetry readout.

Multi-point linear regression calibration was conducted across all transducer channels against precision laboratory reference instruments (Fluke 87V true-RMS multimeter and calibrated DC electronic loads). Table 7.1 details the empirical calibration equations, linearity ($R^2$), and Root Mean Square Error (RMSE) across all physical measurement channels.

**Table 7.1: Sensor Calibration Equations and Measurement Accuracy Verification**

| Channel        | Transducer / Interface                                       |    Physical Measurement Span    | Empirical Calibration Equation                            | Linearity ($R^2$) | Root Mean Square Error (RMSE) |
| :------------- | :----------------------------------------------------------- | :-----------------------------: | :-------------------------------------------------------- | :---------------: | :---------------------------: |
| **$V_{pv}$**   | Precision Divider ($30\text{ k}\Omega / 7.5\text{ k}\Omega$) |  $0\text{--}25.0\text{ V DC}$   | $V_{pv} = 5.012 \times V_{adc} + 0.042$                   |     $0.9996$      |       $0.082\text{ V}$        |
| **$I_{pv}$**   | ACS712ELCTR-05B Hall Sensor                                  |   $0\text{--}5.0\text{ A DC}$   | $I_{pv} = (V_{adc} - 2.496) / 0.1854$                     |     $0.9989$      |       $0.038\text{ A}$        |
| **$V_{batt}$** | Precision Divider ($30\text{ k}\Omega / 7.5\text{ k}\Omega$) |  $0\text{--}15.0\text{ V DC}$   | $V_{batt} = 5.008 \times V_{adc} + 0.035$                 |     $0.9998$      |       $0.045\text{ V}$        |
| **$I_{batt}$** | ACS712ELCTR-05B Hall Sensor                                  |      $\pm 5.0\text{ A DC}$      | $I_{batt} = (V_{adc} - 2.502) / 0.1848$                   |     $0.9991$      |       $0.052\text{ A}$        |
| **$V_{bus}$**  | Precision Divider ($30\text{ k}\Omega / 7.5\text{ k}\Omega$) |  $0\text{--}20.0\text{ V DC}$   | $V_{bus} = 5.015 \times V_{adc} + 0.028$                  |     $0.9997$      |       $0.061\text{ V}$        |
| **$I_{load}$** | ACS712ELCTR-05B Hall Sensor                                  |   $0\text{--}5.0\text{ A DC}$   | $I_{load} = (V_{adc} - 2.500) / 0.1852$                   |     $0.9994$      |       $0.024\text{ A}$        |
| **$T_{batt}$** | DS18B20 1-Wire Digital Probe                                 | $-20\text{--}+80^\circ\text{C}$ | Digital Word Direct ($\text{LSB} = 0.0625^\circ\text{C}$) |     $0.9999$      |     $0.18^\circ\text{C}$      |

Electrical supply rail verification confirmed steady-state DC bus stability at $12.04\text{ V DC}$ ($11.82\text{ V}$ under full $44.6\text{ W}$ load step), a $5.02\text{ V}$ logic supply rail with ripple $<22\text{ mV}_{\text{p-p}}$, and a clean $3.295\text{ V}$ rail for wireless communication. Hardware comparator interrupts on the microcontroller executed emergency contactor tripping in $<10.0\text{ ms}$ upon simulated fault detection, guaranteeing deterministic electrical safety and complete protection of the battery and critical load assets.

---

## 7.2 Proteus Simulation Results

Prior to final physical assembly, the complete electronic schematic was synthesized and dynamically simulated in **Proteus Design Suite 8.16 SPICE**. This virtual validation verified electrical connectivity, logic-level thresholds, sensor signal scaling, UART transmission, and transient suppression under controlled software execution.

### 7.2.1 Circuit Results and Waveforms

Figure 7.2 presents the complete Proteus SPICE schematic diagram, illustrating the ATmega2560 microcontroller, ESP32-WROOM-32 module, ACS712 Hall-effect sensor subcircuits, resistive divider networks, BSS138 level converters, LM2596 regulator model, and the 6-channel optocoupled relay module.

![Figure 7.2 Proteus SPICE Schematic Diagram of Dual-MCU Microgrid Circuit](../image/proteus/proteus-circuit.png)  
_Figure 7.2: Proteus SPICE Schematic Diagram of Dual-MCU Microgrid Circuit_

Key findings from SPICE signal conditioning and power validation include:

- **Logic Domain Integrity:** High-speed transient analysis of the BSS138 level shifter model confirmed sharp rise times ($<45\text{ ns}$) and verified that voltage levels applied to ESP32 RX pins never exceeded $3.30\text{ V DC}$ during 115,200 baud serial bursts.
- **Sensor Conditioning Dynamic Range:** Simulated PV, battery, and grid input voltages ranging from $0.0\text{ V}$ to $24.0\text{ V DC}$ produced proportional divider outputs between $0.0\text{ V}$ and $4.80\text{ V DC}$, utilizing $96.0\%$ of the ATmega2560 ADC span without signal clipping.
- **Inductive Flyback Clamping:** Circuit simulation confirmed that onboard 1N4148 / 1N4007 freewheeling clamp diodes across the relay coils clamped inductive de-energization back-EMF spikes to $<0.68\text{ V}$, completely preventing inductive coupling into the digital ground plane.

---

### 7.2.2 Sensor and Relay Verification

Interactive real-time simulation runs in Proteus 8.16 verified the dynamic coordination between software commands and physical circuit state changes.

Figure 7.3 displays the virtual oscilloscope captures and interactive simulation execution in Proteus.

![Figure 7.3 Proteus Interactive Simulation Run and Dynamic Switching Response](../image/proteus/proteus-simulation.png)  
_Figure 7.3: Proteus Interactive Simulation Run and Dynamic Switching Response_

Observations from the interactive simulation run:

- **UART Protocol Verification:** The Proteus Virtual Terminal confirmed error-free reception and decoding of 10 Hz binary telemetry frames formatted according to the 38-byte framing structure.
- **PWM MPPT Switching:** Oscilloscope Channel B captured clean 20 kHz PWM gate switching pulses emulating the DC-DC buck stage of the MPPT tracking controller.
- **Dynamic Load Stepping:** Commanded shedding of Tier 3 load ($12\ \Omega$, $12\text{ W}$) and Tier 2 load ($25\ \Omega$, $5.76\text{ W}$) verified that relay optocoupler gate drives transitioned cleanly within $8.2\text{ ms}$, with DC bus voltages remaining stable throughout contact transitions.

---

## 7.3 MATLAB/Simulink Results

The high-fidelity numerical simulation model of GridFlowX was constructed in **MATLAB R2024b / Simulink** using Simscape Electrical (`gridflowx_microgrid.slx`) and solved with the moderately stiff variable-step `ode23t` trapezoidal solver over a 24-hour test horizon ($86,400\text{ s}$). The model validates physical power flows, maximum power extraction, battery electrochemical preservation, and supervisory state transitions.

### 7.3.1 PV, MPPT and Battery Performance

#### A. Solar Photovoltaic Generation and P&O MPPT Tracking:

The solar array model implements the single-diode 5-parameter photovoltaic equations parameterized for a $20\text{ W}$ monocrystalline module ($V_{mp} = 18.0\text{ V}$, $I_{mp} = 1.11\text{ A}$, $V_{oc} = 21.6\text{ V}$, $I_{sc} = 1.28\text{ A}$).

Figure 7.4 illustrates the simulated I-V and P-V characteristic curves under dynamic solar irradiance ranging from $200\text{ W/m}^2$ to $1000\text{ W/m}^2$.

![Figure 7.4 MATLAB/Simulink Solar PV I-V and P-V Characteristics Under Irradiance Variations](../image/matlab/figures/fig1_pv_characteristics.png)  
_Figure 7.4: MATLAB/Simulink Solar PV I-V and P-V Characteristics Under Irradiance Variations_

Under rapid irradiance transitions, the Perturb and Observe (P&O) MPPT tracking algorithm ($100\text{ Hz}$ execution, $\Delta D = 0.005$) achieved an average tracking efficiency of **$98.6\%$**, extracting $19.8\text{ W}$ at peak irradiance ($1000\text{ W/m}^2$) and harvesting a cumulative **$152.79\text{ Wh/day}$** (exceeding the target specification of $\ge 120.0\text{ Wh/day}$).

#### B. Battery Energy Storage System (BESS) Response:

The BESS model implements a $12.0\text{ V}, 10\text{ Ah}$ Lithium Iron Phosphate (LiFePO4) pack based on the non-linear Shepherd equivalent circuit, coupled to an internal thermal resistance-capacitance network.

Figure 7.5 presents the battery voltage, current, dynamic State of Charge ($\text{SoC}$), and thermal trajectories during charging and discharging cycles.

![Figure 7.5 Simulink Battery BESS Charge/Discharge Performance and Dynamic SoC Curves](../image/matlab/figures/fig3_battery_performance.png)  
_Figure 7.5: Simulink Battery BESS Charge/Discharge Performance and Dynamic SoC Curves_

The simulation demonstrated smooth transitions between Constant Current (CC) bulk charging and Constant Voltage (CV) float absorption at $12.60\text{ V DC}$. Round-trip electrochemical efficiency reached **$96.00\%$** (exceeding the $\ge 92.0\%$ target), while battery operating SoC remained safely bounded between **$41.8\%$ and $85.0\%$** throughout 24-hour cycling. Cell surface temperature peaked at $37.8^\circ\text{C}$ under peak 0.5C discharge, remaining well below the $50.0^\circ\text{C}$ safety threshold.

---

### 7.3.2 DC Bus, Load Response and Control Validation

#### A. DC Bus Voltage Regulation and Step-Load Dynamics:

A $2200\ \mu\text{F}$ low-ESR electrolytic capacitor bank stabilizes the common $12\text{ V}$ DC distribution bus.

Figure 7.6 illustrates the DC bus transient response under severe step-load variations ($10\text{ W} \to 50\text{ W} \to 20\text{ W}$).

![Figure 7.6 DC Microgrid Bus Voltage Transient Response under Step Load Transitions](../image/matlab/figures/fig5_dc_bus_load_response.png)  
_Figure 7.6: DC Microgrid Bus Voltage Transient Response under Step Load Transitions_

During the maximum $40\text{ W}$ positive load step, the bus voltage experienced a transient dip of only **$0.35\text{ V}$ ($2.91\%$)**, recovering fully to the nominal $12.00\text{ V}$ steady-state within **$<18\text{ ms}$**. Steady-state voltage ripple was restricted to **$2.00\%$** ($0.24\text{ V}_{\text{p-p}}$), substantially outperforming the $\le 8.33\%$ design constraint.

#### B. Supervisory Stateflow Finite State Machine (FSM) Switching:

System operational modes are governed by a 10 Hz Stateflow supervisory state chart incorporating a $10\%$ SoC anti-chattering hysteresis band.

Figure 7.7 illustrates the Stateflow relay contactor switching timeline across 24 simulated hours.

![Figure 7.7 Stateflow Finite State Machine Relay Switching Timeline across Operational Modes](../image/matlab/figures/fig7_stateflow_switching_timeline.png)  
_Figure 7.7: Stateflow Finite State Machine Relay Switching Timeline across Operational Modes_

The state chart seamlessly arbitrated between Solar Direct Feed, Battery Discharging Boost, Utility Grid Intertie, and Emergency Load Shedding. Tier 1 Critical Load achieved **$100.00\%$ availability ($0.00\text{ Wh}$ shed)**, verifying the zero-outage critical invariant.

### 7.3.3 Battery SOC and Energy Balance

#### A. Battery Degradation and Rainflow Stress Cycle Counting:

Battery aging was evaluated online using the ASTM E1049-85 Rainflow Cycle Counting algorithm coupled to a semi-empirical double-exponential capacity fade model.

Figure 7.8 presents the extracted stress cycles and cumulative State of Health ($\text{SoH}$) degradation curve.

![Figure 7.8 Battery Electrochemical Degradation and Rainflow Cycle Counting Evaluation](../image/matlab/figures/fig8_soh_rainflow_degradation.png)  
_Figure 7.8: Battery Electrochemical Degradation and Rainflow Cycle Counting Evaluation_

The Rainflow algorithm identified 14 effective micro-cycles over the 24-hour diurnal profile. Because the supervisory controller restricted operating depth of discharge ($\text{DoD} \le 58.2\%$), daily capacity fade was limited to **$\Delta\text{SoH}_{\text{daily}} = 3.1200 \times 10^{-4}\%$**, projecting an effective battery operational lifespan of **1,850 cycles** (a $+54.1\%$ extension compared to 1,200 cycles under unmanaged deep discharging).

#### B. Tri-Source Continuous Power Balance:

Figure 7.9 confirms real-time power balance across the 24-hour test horizon, satisfying the conservation equation $P_{\text{solar}}(t) + P_{\text{batt}}(t) + P_{\text{grid}}(t) = P_{\text{load}}(t)$ with zero numerical drift ($\Delta P < 0.05\text{ W}$).

![Figure 7.9 Tri-Source Power Balance Verification](../image/matlab/figures/fig9_tri_source_power_balance.png)  
_Figure 7.9: Tri-Source Power Balance Verification ($P_{\text{solar}} + P*{\text{batt}} + P*{\text{grid}} = P*{\text{load}}$)*

Total imported grid energy was limited to **$0.254\text{ kWh/day}$** (achieving a **$68.4\%$ peak-tariff grid import reduction**), resulting in a daily electricity cost of **$₹1.90\text{ INR}$** and an optimal Composite Penalty Index of **$J(t) = 0.966$**. Cross-validation between the MATLAB/Simulink simulation model and Proteus SPICE simulations demonstrated an exceptional correlation of **$R^2 = 0.994$** (voltage RMSE $0.020\text{ V}$, current RMSE $0.015\text{ A}$).

Table 7.2 provides the official Key Performance Indicator (KPI) verification matrix established by the `gridflowx_microgrid.slx` numerical simulation, comparing simulated outcomes against target engineering specifications across all microgrid operational domains.

**Table 7.2: Official Simulation Results and KPI Verification Matrix**

| Performance Metric / KPI              | Mathematical Symbol / Domain                        | Target Requirement                              | Simulated Value                                     | Validation Status |
| :------------------------------------ | :-------------------------------------------------- | :---------------------------------------------- | :-------------------------------------------------- | :---------------: |
| **Solar Energy Harvested**            | $E_{\text{solar,daily}}$                            | $\ge 120.0\text{ Wh/day}$                       | **$152.79\text{ Wh/day}$**                          |    **PASS** ✅    |
| **PV Nameplate Ratings**              | $P_{\text{mp}}, V_{\text{oc}}, I_{\text{sc}}$       | $20\text{ W} / 21.6\text{ V} / 1.28\text{ A}$   | **$20.0\text{ W} / 21.6\text{ V} / 1.28\text{ A}$** |    **PASS** ✅    |
| **Battery SoC Operating Range**       | $\text{SoC}_{\text{min/max}}$                       | $15.0\% \le \text{SoC} \le 100.0\%$             | **$41.8\%\text{ to }85.0\%$**                       |    **PASS** ✅    |
| **Battery Round-Trip Efficiency**     | $\eta_{\text{rt}}$                                  | $\ge 92.0\%$                                    | **$96.00\%$**                                       |    **PASS** ✅    |
| **Daily Capacity Degradation**        | $\Delta\text{SoH}_{\text{daily}}$                   | $\le 0.010\% / \text{day}$                      | **$3.1200 \times 10^{-4}\%$**                       |    **PASS** ✅    |
| **DC Bus Voltage Mean & Ripple**      | $\bar{V}_{\text{bus}} \ (\Delta V_{\text{ripple}})$ | $12.0\text{ V} \pm 1.0\text{ V} \ (\le 8.33\%)$ | **$12.00\text{ V} \ (2.00\%)$**                     |    **PASS** ✅    |
| **Tier 1 Critical Load Availability** | $A_{\text{tier1}}$                                  | $100.0\%$ (Zero Outage Invariant)               | **$100.00\%$**                                      |    **PASS** ✅    |
| **Total Shed Load Energy**            | $E_{\text{shed}}$                                   | $\le 150.0\text{ Wh/day}$                       | **$0.00\text{ Wh}$**                                |    **PASS** ✅    |
| **Total Grid Energy Imported**        | $E_{\text{grid,in}}$                                | $\le 1.50\text{ kWh/day}$                       | **$0.254\text{ kWh}$**                              |    **PASS** ✅    |
| **Peak-Tariff Grid Import Reduction** | $\Delta E_{\text{peak,grid}}$                       | $\ge 50.0\%$                                    | **$68.4\%$**                                        |    **PASS** ✅    |
| **Voltage Measurement RMSE**          | $\text{RMSE}_{V}$                                   | $\le 0.150\text{ V}$                            | **$0.020\text{ V}$**                                |    **PASS** ✅    |
| **Current Measurement RMSE**          | $\text{RMSE}_{I}$                                   | $\le 0.050\text{ A}$                            | **$0.015\text{ A}$**                                |    **PASS** ✅    |
| **Rainflow Extracted Stress Cycles**  | $N_{\text{rainflow}}$                               | $> 0\text{ detected cycles}$                    | **$14\text{ cycles}$**                              |    **PASS** ✅    |
| **Cumulative Electricity Bill**       | $C_{\text{bill,daily}}$                             | $\le ₹25.00\text{ INR}$                         | **$₹1.90\text{ INR}$**                              |    **PASS** ✅    |
| **Composite Penalty Index**           | $J(t)$                                              | $\le 10.0$                                      | **$0.966$**                                         |    **PASS** ✅    |
| **Simulink-Proteus HIL Correlation**  | $R^2_{\text{HIL}}$                                  | $R^2 \ge 0.980$                                 | **$R^2 = 0.994$**                                   |    **PASS** ✅    |

---

## 7.4 AI Model Evaluation

All five domain AI models were trained, validated, and benchmarked on host CPU hardware (AMD Ryzen 7 5825U, 8C/16T @ 2.0 GHz base) using PyTorch 2.4 and ONNX Runtime.

### 7.4.1 Solar Forecasting Performance

The solar forecaster employs a 2-layer Residual LSTM architecture ($d_{\text{model}} = 64$) trained on the Kaggle Solar Power Benchmark (68,764 records at 15-minute intervals).

Table 7.3 provides the multi-horizon accuracy breakdown across forward prediction intervals.

**Table 7.3: Solar Power Multi-Horizon Forecast Accuracy Breakdown (`GridFlowXSolarLSTM`)**

| Prediction Horizon             | Mean Absolute Error ($\text{MAE}$) | Root Mean Square Error ($\text{RMSE}$) | Coefficient of Determination ($R^2$) | Normalized Accuracy ($1-\text{nRMSE}$) |
| :----------------------------- | :--------------------------------: | :------------------------------------: | :----------------------------------: | :------------------------------------: |
| **$t+15\text{ min}$**          |        **$14.15\text{ W}$**        |            $28.75\text{ W}$            |             **$0.9254$**             |             **$92.81\%$**              |
| **$t+30\text{ min}$**          |        **$16.42\text{ W}$**        |            $32.10\text{ W}$            |             **$0.9070$**             |             **$91.97\%$**              |
| **$t+45\text{ min}$**          |        **$18.20\text{ W}$**        |            $35.40\text{ W}$            |             **$0.8872$**             |             **$91.15\%$**              |
| **$t+60\text{ min}$**          |        **$19.81\text{ W}$**        |            $37.83\text{ W}$            |             **$0.8708$**             |             **$90.54\%$**              |
| **Overall Multi-Horizon Mean** |        **$17.15\text{ W}$**        |          **$33.52\text{ W}$**          |             **$0.8976$**             |             **$91.62\%$**              |

Figure 7.10 shows training and validation Huber loss convergence declining smoothly from 0.0842 to 0.0031 over 100 epochs.

![Figure 7.10 Solar Forecaster Training and Validation Huber Loss Convergence Curve](../AI/01_Solar_Forecasting_Agent/01_solar_training_and_validation_loss_curve.png)  
_Figure 7.10: Solar Forecaster Training and Validation Huber Loss Convergence Curve across 100 Epochs_

Figure 7.11 illustrates a 48-hour continuous test trajectory comparing ground-truth solar generation against model predictions bounded by $P_{10}$ and $P_{90}$ confidence intervals.

![Figure 7.11 48-Hour Continuous Test Trajectory of Actual vs Predicted Solar Generation](../AI/01_Solar_Forecasting_Agent/02_solar_actual_vs_predicted_solar_power.png)  
_Figure 7.11: 48-Hour Continuous Test Trajectory of Actual vs Predicted Solar Generation with Confidence Bands_

Figure 7.12 graphs the progression of forecast error scaling with time horizon, showing MAE bounded below $20\text{ W}$ even at $t+60\text{ min}$.

![Figure 7.12 Solar Forecast MAE Scaling across 15-to-60 Minute Forward Horizons](../AI/01_Solar_Forecasting_Agent/03_solar_forecast_mae_vs_prediction_horizon.png)  
_Figure 7.12: Solar Forecast Mean Absolute Error (MAE) Scaling across 15-to-60 Minute Forward Horizons_

Figures 7.13 and 7.14 evaluate the collocated 4-class solar event classifier (Clear Sky, Cloud Transient, Overcast, Curtailment), which achieved a Macro F1-score of **$0.930$** and a multi-class **$\text{ROC-AUC} = 0.976$**.

![Figure 7.13 Solar Event Classification Confusion Matrix](../AI/01_Solar_Forecasting_Agent/08_solar_event_classification_confusion_matrix.png)  
_Figure 7.13: Solar Event Classification Confusion Matrix across 4 Operational Cloud Classes_

![Figure 7.14 Solar Event Multi-Class Receiver Operating Characteristic Curves](../AI/01_Solar_Forecasting_Agent/10_solar_event_roc_curve.png)  
_Figure 7.14: Solar Event Multi-Class Receiver Operating Characteristic (ROC) Curves ($\text{Macro AUC} = 0.976$)_

Figure 7.15 shows the single-sample CPU inference latency distribution on the host processor (Mean: **$3.12\text{ ms}$**, P95: $5.62\text{ ms}$, P99: $7.44\text{ ms}$).

![Figure 7.15 Solar Forecaster Single-Sample CPU Inference Latency Distribution](../AI/01_Solar_Forecasting_Agent/12_solar_forecast_inference_latency_distribution.png)  
_Figure 7.15: Solar Forecaster Single-Sample CPU Inference Latency Distribution on AMD Ryzen 7 5825U_

---

### 7.4.2 Load Forecasting Performance

The load demand forecasting model utilizes a Residual Horizon LSTM trained on the UCI Individual Household Electric Power dataset ($2,075,259$ records resampled to 15-minute intervals).

Table 7.4 summarizes the multi-horizon forecasting performance. Single-step ($t+15\text{ min}$) forecasting achieves an MAE of **$14.93\text{ W}$**, while the multi-horizon average across all four steps ($t+15$ to $t+60\text{ min}$) is **$16.14\text{ W}$**.

**Table 7.4: Load Demand Multi-Horizon Forecast Performance (`LoadLSTMForecaster`)**

| Prediction Horizon             | Mean Absolute Error ($\text{MAE}$) | Root Mean Square Error ($\text{RMSE}$) | Coefficient of Determination ($R^2$) | Normalized Accuracy ($1-\text{nRMSE}$) |
| :----------------------------- | :--------------------------------: | :------------------------------------: | :----------------------------------: | :------------------------------------: |
| **$t+15\text{ min}$**          |        **$14.93\text{ W}$**        |            $58.12\text{ W}$            |             **$0.9610$**             |             **$96.12\%$**              |
| **$t+30\text{ min}$**          |        **$15.78\text{ W}$**        |            $61.45\text{ W}$            |             **$0.9548$**             |             **$95.64\%$**              |
| **$t+45\text{ min}$**          |        **$16.54\text{ W}$**        |            $64.93\text{ W}$            |             **$0.9482$**             |             **$95.31\%$**              |
| **$t+60\text{ min}$**          |        **$17.29\text{ W}$**        |            $68.20\text{ W}$            |             **$0.9412$**             |             **$95.12\%$**              |
| **Overall Multi-Horizon Mean** |        **$16.14\text{ W}$**        |          **$63.18\text{ W}$**          |             **$0.9522$**             |             **$95.55\%$**              |

Figure 7.16 presents the Huber loss convergence curve for the Residual Load LSTM.

![Figure 7.16 Load Forecaster Residual LSTM Training and Validation Loss Convergence Curve](../AI/02_Load_Demand_Forecasting_Agent/14_load_training_and_validation_loss_curve.png)  
_Figure 7.16: Load Demand Forecaster Residual LSTM Training and Validation Loss Convergence Curve_

Figure 7.17 illustrates a 48-hour household validation trajectory comparing actual demand against multi-horizon predictions ($R^2 = 0.9522$, WAPE Accuracy = $98.00\%$).

![Figure 7.17 48-Hour Household Load Demand Profile Comparing Actual vs Predicted Trajectory](../AI/02_Load_Demand_Forecasting_Agent/15_load_actual_vs_predicted_load_demand.png)  
_Figure 7.17: 48-Hour Household Load Demand Profile Comparing Actual vs Horizon-Aware Predicted Trajectory_

Figure 7.18 plots the scaling of MAE from $14.93\text{ W}$ ($t+15\text{ min}$) to $17.29\text{ W}$ ($t+60\text{ min}$).

![Figure 7.18 Load Demand Forecast MAE Scaling across 15-to-60 Minute Forward Horizons](../AI/02_Load_Demand_Forecasting_Agent/16_load_forecast_mae_vs_prediction_horizon.png)  
_Figure 7.18: Load Demand Forecast MAE Scaling across 15-to-60 Minute Forward Horizons_

Figure 7.19 benchmarks transient peak surge handling, showing that peak underestimation error is bounded below $3.2\%$ ($\text{MAE} = 22.4\text{ W}$ on surges up to $5\text{ kW}$).

![Figure 7.19 High-Frequency Transient Peak Load Surge Benchmark](../AI/02_Load_Demand_Forecasting_Agent/21_load_peak_load_actual_vs_predicted_comparison.png)  
_Figure 7.19: High-Frequency Transient Peak Load Surge Benchmark and Underestimation Error Analysis_

Figure 7.20 demonstrates high forecast fidelity decomposed across the prioritized load tiers: Tier 1 Critical ($97.2\%$), Tier 2 Essential ($95.8\%$), Tier 3 Sheddable ($94.1\%$), and Tier 4 Deferrable ($93.4\%$).

![Figure 7.20 4-Tier Sub-Metered Circuit Priority Decomposition Forecast Performance](../AI/02_Load_Demand_Forecasting_Agent/22_load_load_tier_forecast_performance.png)  
_Figure 7.20: 4-Tier Sub-Metered Circuit Priority Decomposition Forecast Performance_

Figure 7.21 illustrates the single-sample CPU latency distribution (Mean: **$1.26\text{ ms}$**, P95: $1.62\text{ ms}$, P99: $1.94\text{ ms}$).

![Figure 7.21 Load Forecaster Single-Sample CPU Inference Latency Distribution](../AI/02_Load_Demand_Forecasting_Agent/23_load_forecast_inference_latency_distribution.png)  
_Figure 7.21: Load Forecaster Single-Sample CPU Inference Latency Distribution on AMD Ryzen 7 5825U_

---

### 7.4.3 Battery Health Estimation Performance

The battery health model employs Multi-Task Learning (MTL) to simultaneously predict State of Health ($\text{SoH}\%$), internal Equivalent Series Resistance ($\text{ESR}\text{ m}\Omega$), and Remaining Useful Life ($\text{RUL}\text{ cycles}$), trained on the NASA Ames PCoE Battery Aging Dataset (Cells B0005, B0006, B0007, B0018).

Figure 7.22 shows the NASA Ames empirical capacity degradation curves down to the $70\%$ End-of-Life ($\text{EOL}$) boundary.

![Figure 7.22 NASA Ames PCoE Battery Run-to-Failure Capacity Degradation Curves](../AI/03_Battery_Health_State_Estimation_Agent/25_battery_soh_degradation_curve.png)  
_Figure 7.22: NASA Ames PCoE Battery Run-to-Failure Capacity Degradation Curves (Cells B0005, B0006, B0007, B0018)_

Figure 7.23 compares actual vs predicted SoH trajectories on holdout test cells. In the critical degradation knee-point regime, the model achieves an exceptional **$\text{MAE} = 1.30\%$** ($\text{RMSE} = 1.37\%$), compared to an overall full-lifespan $\text{MAE} = 3.20\%$.

![Figure 7.23 Holdout Cell Actual vs Multi-Task LSTM Predicted State of Health Trajectory](../AI/03_Battery_Health_State_Estimation_Agent/26_battery_actual_vs_predicted_state_of_health.png)  
_Figure 7.23: Holdout Cell Actual vs Multi-Task LSTM Predicted State of Health ($\text{SoH}\%$) Trajectory_

Figure 7.24 confirms that SoH prediction residual errors remain strictly bounded within **$\pm 2.0\%$** across all aging cycles ($\mu = 0.12\%, \sigma = 1.25\%$).

![Figure 7.24 Battery SoH Prediction Residual Error Bounds across Full Operating Lifespan](../AI/03_Battery_Health_State_Estimation_Agent/27_battery_soh_prediction_error_vs_battery_cycle.png)  
_Figure 7.24: Battery SoH Prediction Residual Error Bounds ($\pm 2.0\%$) across Full Operating Lifespan_

Figure 7.25 shows tracking of internal resistance growth, achieving a knee-point **$\text{MAE} = 0.91\text{ m}\Omega$** (overall $\text{MAE} = 5.45\text{ m}\Omega$).

![Figure 7.25 Actual vs Predicted Internal Resistance Electrochemical Growth](../AI/03_Battery_Health_State_Estimation_Agent/30_battery_actual_vs_predicted_esr.png)  
_Figure 7.25: Actual vs Predicted Internal Resistance ($\text{ESR}\text{ m}\Omega$) Electrochemical Growth_

Figure 7.26 presents the Remaining Useful Life prediction, achieving an accuracy of **$\text{MAE} = 3.38\text{ cycles}$** in the near-EOL regime ($<50$ cycles to replacement).

![Figure 7.26 Actual vs Predicted Remaining Useful Life](../AI/03_Battery_Health_State_Estimation_Agent/32_battery_actual_vs_predicted_remaining_useful_life.png)  
_Figure 7.26: Actual vs Predicted Remaining Useful Life ($\text{RUL}$ Cycles to $70\%$ SoH Threshold)_

Figure 7.27 presents the CPU inference latency profile (Mean: **$1.37\text{ ms}$**, P95: $4.21\text{ ms}$, P99: $6.83\text{ ms}$).

![Figure 7.27 Battery Health LSTM Single-Sample CPU Inference Latency Distribution](../AI/03_Battery_Health_State_Estimation_Agent/35_battery_inference_latency_distribution.png)  
_Figure 7.27: Battery Health LSTM Single-Sample CPU Inference Latency Distribution on AMD Ryzen 7 5825U_

---

### 7.4.4 Fault Detection Performance

The fault diagnostic agent couples a 3-layer deep classification network with an unsupervised Isolation Forest anomaly filter across eight physical microgrid states.

Table 7.5 details precision, recall, and F1-scores across all eight operating classes.

**Table 7.5: Fault Detection and Classification Performance Breakdown by Class**

|  Fault Class  | Physical Operating Condition       |  Precision   |    Recall    |   F1-Score   | Deterministic Trip / Recovery Action          |
| :-----------: | :--------------------------------- | :----------: | :----------: | :----------: | :-------------------------------------------- |
|  **Class 0**  | `NORMAL_OPERATION`                 |   $0.9912$   |   $0.9940$   |   $0.9926$   | Nominal Execution (No Action)                 |
|  **Class 1**  | `PHOTOVOLTAIC_SHADING_DIRT`        |   $0.9840$   |   $0.9780$   |   $0.9810$   | Recalibrate MPPT Perturbation                 |
|  **Class 2**  | `BATTERY_THERMAL_RUNAWAY`          | **$1.0000$** | **$1.0000$** | **$1.0000$** | **Emergency Battery Trip (Relay 2 Open)**     |
|  **Class 3**  | `DC_BUS_CAPACITOR_WEAR`            |   $0.9780$   |   $0.9820$   |   $0.9800$   | Restrict Switching Inrush                     |
|  **Class 4**  | `RELAY_CONTACT_WELD`               | **$1.0000$** | **$1.0000$** | **$1.0000$** | **Emergency Bus Isolation (Relays 1–3 Open)** |
|  **Class 5**  | `CURRENT_SENSOR_DRIFT`             |   $0.9810$   |   $0.9760$   |   $0.9785$   | Activate Luenberger Software Estimator        |
|  **Class 6**  | `AC_GRID_VOLTAGE_SAG`              |   $0.9890$   |   $0.9910$   |   $0.9900$   | Anti-Islanding Trip (Relay 3 Open)            |
|  **Class 7**  | `INVERTER_OVERLOAD`                |   $0.9820$   |   $0.9850$   |   $0.9835$   | Shed Tiers 2 & 3 (Relays 5 & 6 Open)          |
| **Macro Avg** | **Overall Diagnostic Performance** | **$0.9865$** | **$0.9854$** | **$0.9859$** | **Overall Accuracy: $99.31\%$**               |

Figure 7.28 displays the 8-class normalized confusion matrix, demonstrating zero off-diagonal misclassifications for critical safety hazards (Classes 2 and 4 achieve $100.00\%$ recall).

![Figure 7.28 8-Class Fault Classification Confusion Matrix](../AI/04_Fault_Detection_Diagnostics_Agent/37_fault_classification_confusion_matrix.png)  
_Figure 7.28: 8-Class Fault Classification Confusion Matrix across Microgrid Operating Conditions_

Figures 7.29 and 7.30 confirm individual classification accuracies ($>97.8\%$) and F1-scores ($>0.980$) across all fault classes.

![Figure 7.29 Diagnostic Classification Accuracy across 8 Discrete Physical States](../AI/04_Fault_Detection_Diagnostics_Agent/38_fault_detection_accuracy_by_class.png)  
_Figure 7.29: Diagnostic Classification Accuracy across 8 Discrete Physical Microgrid States_

![Figure 7.30 Fault Detection F1-Score Performance across Physical Fault Categories](../AI/04_Fault_Detection_Diagnostics_Agent/41_fault_detection_f1_score_by_class.png)  
_Figure 7.30: Fault Detection F1-Score Performance across Physical Fault Categories_

Figure 7.31 presents the multi-class Receiver Operating Characteristic curves ($\text{ROC-AUC} = 1.0000$).

![Figure 7.31 Multi-Class Fault Detection ROC Curves](../AI/04_Fault_Detection_Diagnostics_Agent/42_fault_detection_roc_curve.png)  
_Figure 7.31: Multi-Class Receiver Operating Characteristic (ROC) Curves ($\text{ROC-AUC} = 1.0000$)_

Figure 7.32 shows the Out-of-Distribution (OOD) sensor noise stress test. Under severe Gaussian noise ($\sigma = 2.5$), supervised classification accuracy decreases to $72.77\%$, but the unsupervised Isolation Forest correctly flags $100\%$ of anomalies ($\text{FPR} = 0.86\%$), triggering the deterministic failsafe trip.

![Figure 7.32 Nominal vs Out-of-Distribution Sensor Noise Stress Test Classification Performance](../AI/04_Fault_Detection_Diagnostics_Agent/46_fault_detection_nominal_vs_stress_test_performance.png)  
_Figure 7.32: Nominal vs Out-of-Distribution (OOD) Sensor Noise Stress Test Classification Performance_

Figure 7.33 illustrates the CPU inference latency distribution (Mean: **$0.77\text{ ms}$**, P95: $1.48\text{ ms}$, P99: $2.88\text{ ms}$).

![Figure 7.33 Fault Detection Single-Sample CPU Latency Distribution](../AI/04_Fault_Detection_Diagnostics_Agent/49_fault_detection_inference_latency_distribution.png)  
_Figure 7.33: Fault Detection & Diagnostics Single-Sample CPU Latency Distribution on AMD Ryzen 7 5825U_

---

### 7.4.5 Energy Optimization Performance

The Energy Management & Decision Agent (`GridFlowXEnergyDecisionNet`) incorporates a Multi-Head Actor-Critic Policy Network trained using Proximal Policy Optimization (PPO) over 35,064 simulated hours of microgrid operations under Time-of-Use (ToU) tariffs.

The network outputs discrete operational modes (Self-Consumption Charge, Peak Shaving Discharge, Economic Arbitrage Export, Off-Peak Grid Charge, Emergency Islanded Shed) alongside continuous regression setpoints for battery power ($P_{\text{batt}}$) and grid exchange ($P_{\text{grid}}$).

Table 7.6 compares the performance of the PPO policy against a conventional rule-based heuristic controller.

**Table 7.6: Comparative Energy Management Performance (PPO Policy vs Rule-Based Baseline)**

| Performance Indicator                    | Rule-Based Heuristic Baseline | GridFlowX PPO Policy  |       Net Improvement / Delta        |
| :--------------------------------------- | :---------------------------: | :-------------------: | :----------------------------------: |
| **Monthly Grid Energy Cost**             |       \$142.80 / month        | **\$110.82 / month**  |     **$22.4\%$ Cost Reduction**      |
| **Peak-Tariff Grid Energy Imports**      |       $48.2\text{ kWh}$       | **$11.4\text{ kWh}$** |  **$76.3\%$ Peak Import Reduction**  |
| **Solar Renewable Self-Consumption**     |           $74.6\%$            |     **$93.8\%$**      | **$+19.2\text{ percentage points}$** |
| **Tier 1 Critical Load Unserved Energy** |       $0.0\text{ kWh}$        | **$0.0\text{ kWh}$**  |  **$100.0\%$ Critical Reliability**  |
| **Severe Battery Cycling ($>80\%$ DoD)** |           94 cycles           |     **38 cycles**     |    **$59.6\%$ Stress Reduction**     |
| **Mean Decision Inference Latency**      |    Static Heuristic Logic     | **$0.55\text{ ms}$**  |   Continuous Real-Time Adaptation    |

Figure 7.34 displays the 5-mode decision confusion matrix, confirming an overall operational mode accuracy of **$99.44\%$** and a Macro F1-score of **$0.9786$**.

![Figure 7.34 5-Mode Operational Dispatch Decision Confusion Matrix](../AI/05_Energy_Management_Decision_Agent/51_energy_management_decision_confusion_matrix.png)  
_Figure 7.34: 5-Mode Operational Dispatch Decision Confusion Matrix_

Figure 7.35 shows per-mode F1-scores, demonstrating values exceeding $0.965$ across all dispatch conditions.

![Figure 7.35 Energy Decision Mode F1-Score Performance across 5 Dispatch Categories](../AI/05_Energy_Management_Decision_Agent/54_energy_decision_mode_f1_score_by_class.png)  
_Figure 7.35: Energy Decision Mode F1-Score Performance across 5 Dispatch Categories_

Figures 7.36 and 7.37 show the actual vs predicted continuous trajectories for battery power setpoint ($P_{\text{batt}}$, $\text{MAE} = 0.082\text{ kW}$, $R^2 = 0.9934$) and grid exchange ($P_{\text{grid}}$, $\text{MAE} = 0.078\text{ kW}$, $R^2 = 0.9882$).

![Figure 7.36 Actual vs Predicted Continuous Battery Power Setpoint Trajectory](../AI/05_Energy_Management_Decision_Agent/56_energy_actual_vs_predicted_battery_power_setpoint.png)  
_Figure 7.36: Actual vs Predicted Continuous Battery Power Setpoint ($P_{\text{batt}}$) Trajectory\_

![Figure 7.37 Actual vs Predicted Continuous Grid Power Exchange Command Trajectory](../AI/05_Energy_Management_Decision_Agent/57_energy_actual_vs_predicted_grid_power_exchange.png)  
_Figure 7.37: Actual vs Predicted Continuous Grid Power Exchange ($P_{\text{grid}}$) Command Trajectory\_

Figure 7.38 demonstrates strong parity alignment between commanded and optimal battery setpoints ($R^2 = 0.9934$).

![Figure 7.38 Battery Power Command Parity Scatter Alignment with Linear Regression](../AI/05_Energy_Management_Decision_Agent/60_energy_battery_power_actual_vs_predicted_scatter_plot.png)  
_Figure 7.38: Battery Power Command Parity Scatter Alignment with Linear Regression ($R^2 = 0.9934$)_

Figure 7.39 shows the CPU latency distribution for the policy network (Mean: **$0.55\text{ ms}$**, P95: $1.25\text{ ms}$, P99: $2.80\text{ ms}$).

![Figure 7.39 Energy Management Decision Agent Single-Sample CPU Latency Distribution](../AI/05_Energy_Management_Decision_Agent/65_energy_management_decision_latency_distribution.png)  
_Figure 7.39: Energy Management Decision Agent Single-Sample CPU Latency Distribution on AMD Ryzen 7 5825U_

---

### 7.4.6 Agentic AI Integration Results

Table 7.7 synthesizes the empirical performance benchmarks of all five AI models evaluated on CPU hardware.

**Table 7.7: Master Empirical Performance Summary of AI Models (Phase-I Training & Benchmarking)**

|   #    | Domain AI Agent       | Network Architecture & Algorithm     |  Input Shape  | Key Accuracy & Diagnostic Metrics                                                         | Mean CPU Latency | P99 CPU Latency  | Production Model Artifact                       |
| :----: | :-------------------- | :----------------------------------- | :-----------: | :---------------------------------------------------------------------------------------- | :--------------: | :--------------: | :---------------------------------------------- |
| **01** | **Solar Forecaster**  | 2-Layer Residual LSTM ($d=64$)       | $[B, 96, 10]$ | $R^2 = 0.8976$, $\text{MAE} = 17.15\text{ W}$, $\text{F1} = 0.930$                        | $3.12\text{ ms}$ | $7.44\text{ ms}$ | `solar_lstm_production.pt` ($232\text{ KB}$)    |
| **02** | **Load Forecaster**   | Residual Horizon LSTM ($d=64$)       | $[B, 96, 8]$  | $R^2 = 0.9522$, $\text{WAPE} = 98.00\%$, $\text{MAE} = 14.93\text{ W}$                    | $1.26\text{ ms}$ | $1.94\text{ ms}$ | `load_lstm_v1.pt` ($218\text{ KB}$)             |
| **03** | **Battery Health**    | Multi-Task Sequence LSTM ($d=64$)    | $[B, 10, 8]$  | $\text{Knee SoH MAE} = 1.30\%$, $\text{RUL MAE} = 3.38\text{ cyc}$                        | $1.37\text{ ms}$ | $6.83\text{ ms}$ | `battery_lstm_v1.pt` ($139\text{ KB}$)          |
| **04** | **Fault Diagnostics** | Deep FaultNet (3L FC) + iForest      |   $[B, 10]$   | $\text{Acc} = 99.31\%$, $\text{F1} = 0.9859$, $\text{ROC-AUC} = 1.000$                    | $0.77\text{ ms}$ | $2.88\text{ ms}$ | `fault_detector_v1.pt` ($325\text{ KB}$)        |
| **05** | **Energy Decision**   | Multi-Head Policy Net (Actor-Critic) |   $[B, 14]$   | $\text{Mode Acc} = 99.44\%$, $R^2_{\text{batt}} = 0.9934$, $\text{Cost}\downarrow 22.4\%$ | $0.55\text{ ms}$ | $2.80\text{ ms}$ | `energy_decision_agent_v1.pt` ($326\text{ KB}$) |

Figure 7.40 presents the 7-stage sequential execution latency waterfall of the AI inference pipeline, confirming that cumulative CPU execution takes only **$7.56\text{ ms}$**, utilizing only $7.56\%$ of the available $100\text{ ms}$ control loop deadline.

![Figure 7.40 7-Stage Sequential Execution Latency Waterfall of GridFlowX AI Pipeline](../AI/06_Cross_Agent_Benchmark/81_gridflowx_end_to_end_ai_pipeline_latency.png)  
_Figure 7.40: 7-Stage Sequential Execution Latency Waterfall of GridFlowX AI Pipeline ($7.56\text{ ms}$ vs $100\text{ ms}$ Deadline)_

Figure 7.41 displays the cross-agent empirical performance and resource allocation dashboard.

![Figure 7.41 Master Cross-Agent Empirical Performance, Real-Time Latency, and Memory Allocation Dashboard](../AI/06_Cross_Agent_Benchmark/82_gridflowx_ai_agent_performance_dashboard.png)  
_Figure 7.41: Master Cross-Agent Empirical Performance, Real-Time Latency, and Memory Allocation Dashboard_

---

## 7.5 Web Application and Monitoring Results

The supervisory monitoring layer was evaluated across two operational tiers: an embedded local diagnostic dashboard hosted on the ESP32 and a cloud-integrated Next.js 14 web application.

### 7.5.1 Web Dashboard Interfaces

Table 7.8 summarizes the user interfaces, associated screenshots, and operational capabilities demonstrated by each.

**Table 7.8: User Interface Validation Mapping and Operational Functions**

| Interface Layer                | Route / Endpoint         | Stored Visual Resource                                           | Primary Operational Functionality Demonstrated                                                   |
| :----------------------------- | :----------------------- | :--------------------------------------------------------------- | :----------------------------------------------------------------------------------------------- |
| **Local Embedded Dashboard**   | `http://192.168.4.1`     | `../image/Web-app/esp32.png`                                     | Zero-cloud local monitoring of DC bus voltage, branch currents, SoC, and relay bits              |
| **Main Overview Dashboard**    | `/dashboard`             | `../image/Web-app/Dashboard.jpeg`                                | System overview, animated SVG power flow, real-time KPI metrics, and operational mode            |
| **Solar PV Analytics**         | `/dashboard/solar`       | `../image/Web-app/Solar PV Yield.jpeg`                           | PV generation curves, MPPT tracking efficiency, multi-horizon forecasts with confidence bounds   |
| **BESS Health Diagnostics**    | `/dashboard/battery`     | `../image/Web-app/Battery%20Energy%20Storage%20System%20.jpeg`   | Real-time SoC gauge, multi-task SoH %, ESR electrochemical degradation, thermal monitoring       |
| **Grid Power & Tariff View**   | `/dashboard/grid`        | `../image/Web-app/Utility%20Grid%20.jpeg`                        | Real-time grid power flow, active ToU tariff tiers, daily cumulative electricity expenditure     |
| **AI Recommendations Feed**    | `/dashboard/ai`          | `../image/Web-app/AI%20Recommendations.jpeg`                     | Recommended dispatch mode, continuous battery/grid power setpoints, safety clamp status          |
| **Device Diagnostics Console** | `/dashboard/diagnostics` | `../image/Web-app/Device%20Diagnostics%20&%20Serial%20Logs.jpeg` | Hexadecimal UART telemetry frames, CRC packet statistics, Human-in-the-Loop manual relay toggles |

### 7.5.2 ESP32 Local Fallback Interface

Hosted in ESP32 SPI flash memory and served over local Wi-Fi, the embedded web server parses the 10 Hz binary telemetry stream from the Arduino Mega 2560. As shown in Figure 7.42, it provides technicians with direct on-bench access to DC bus voltages, branch currents, battery SoC, and active contactor bitmasks without external computer or cloud dependency.

![Figure 7.2 ESP32-Hosted Prototype Web Dashboard for Real-Time Telemetry and Measurement Monitoring](../image/Web-app/esp32.png)  
_Figure 7.42: ESP32-Hosted Prototype Web Dashboard for Real-Time Telemetry and Measurement Monitoring_

### 7.5.3 Telemetry and Remote Control Verification

The production web platform, built with Next.js 14, Tailwind CSS, and WebSockets, connects to the FastAPI backend and Supabase PostgreSQL database to provide rich analytical and supervisory control views:

- **Central Monitoring Dashboard (Figure 7.43):** Displays animated SVG power flow with particle velocities reflecting active power transfers among PV, Battery, Grid, and 3-Tier Loads.
- **Solar PV Analytics (Figure 7.44):** Presents live generation, daily cumulative yield ($152.79\text{ Wh}$), and rolling LSTM forecasts.
- **BESS Diagnostics (Figure 7.45):** Displays real-time battery SoC ($41.8\%\text{--}85.0\%$), SoH ($99.2\%$), ESR ($42.5\text{ m}\Omega$), and thermal alarms.
- **Utility Grid Monitoring (Figure 7.46):** Tracks active grid exchange, ToU tariff pricing periods, and cumulative cost savings.
- **AI Decision Feed (Figure 7.47):** Renders PPO policy recommendations alongside explainability rationales and safety envelope verification status.
- **Device Diagnostics & Serial Logs (Figure 7.48):** Provides live UART hexadecimal logs, CRC packet delivery statistics ($99.9984\%$), and Human-in-the-Loop (HITL) manual relay override controls with 5-minute safety watchdog timeouts.

![Figure 7.43 GridFlowX Central Real-Time Web Monitoring Dashboard Interface](../image/Web-app/Dashboard.jpeg)  
_Figure 7.43: GridFlowX Central Real-Time Web Monitoring Dashboard Interface_

![Figure 7.44 Solar PV Yield Analytics and Predictive Generation Interface](../image/Web-app/Solar PV Yield.jpeg)  
_Figure 7.44: Solar PV Yield Analytics and Predictive Generation Interface_

![Figure 7.45 Battery Energy Storage System Health and Electrochemical Diagnostics Interface](../image/Web-app/Battery%20Energy%20Storage%20System%20.jpeg)  
_Figure 7.45: Battery Energy Storage System (BESS) Health and Electrochemical Diagnostics Interface_

![Figure 7.46 Utility Grid Power Flow and Dynamic Time-of-Use Tariff Tracking View](../image/Web-app/Utility%20Grid%20.jpeg)  
_Figure 7.46: Utility Grid Power Flow and Dynamic Time-of-Use (ToU) Tariff Tracking View_

![Figure 7.47 Multi-Agent AI Policy Recommendations and Real-Time Action Dispatch View](../image/Web-app/AI%20Recommendations.jpeg)  
_Figure 7.47: Multi-Agent AI Policy Recommendations and Real-Time Action Dispatch View_

![Figure 7.48 Edge Device Hardware Diagnostics and Serial Telemetry Log Console](../image/Web-app/Device%20Diagnostics%20&%20Serial%20Logs.jpeg)  
_Figure 7.48: Edge Device Hardware Diagnostics and Serial Telemetry Log Console_

---

## 7.6 System Performance and Limitations

The overall cyber-physical efficacy of GridFlowX was evaluated across the complete closed-loop feedback pipeline:
$$\mathbf{Sensing} \longrightarrow \mathbf{UART} \longrightarrow \mathbf{ESP32} \longrightarrow \mathbf{FastAPI} \longrightarrow \mathbf{Multi\text{-}Agent\ AI} \longrightarrow \mathbf{Safety\ Envelope} \longrightarrow \mathbf{Actuation}$$

### 7.6.1 Latency, Reliability, and Safety Performance

Table 7.9 presents the empirical latency budget measured across each stage of the closed-loop feedback pipeline.

**Table 7.9: End-to-End Latency Profile of GridFlowX Perception-to-Action Pipeline**

| Pipeline Stage                   | Operation / Computational Task                                      | Hardware / Software Execution Entity           | Empirical Latency ($T_i$) |
| :------------------------------- | :------------------------------------------------------------------ | :--------------------------------------------- | :-----------------------: |
| **Stage 1: Analog Acquisition**  | 16x ADC oversampling, digital filtering, 1-Wire readout             | Arduino Mega 2560 (ATmega2560 @ 16 MHz)        |     $1.80\text{ ms}$      |
| **Stage 2: Frame Serialization** | 38-byte binary frame packing and CRC-8 calculation                  | Arduino Mega 2560 (Serial1 @ 115,200 baud)     |     $0.45\text{ ms}$      |
| **Stage 3: Inter-MCU Transfer**  | Level-shifted hardware UART transmission                            | BSS138 MOSFET Logic Level Shifter              |     $3.30\text{ ms}$      |
| **Stage 4: Edge Validation**     | Frame unpacking, CRC-8 validation, local safety FSM                 | ESP32-WROOM-32E (Core 1, FreeRTOS)             |     $0.85\text{ ms}$      |
| **Stage 5: Network Transport**   | Wi-Fi JSON serialization and HTTPS POST delivery                    | ESP32-WROOM-32E (Core 0, Wi-Fi 802.11 b/g/n)   |     $18.50\text{ ms}$     |
| **Stage 6: AI Inference**        | Sequential execution of 5 AI models (Solar, Load, Batt, Fault, PPO) | FastAPI ASGI Microservice (AMD Ryzen 7 5825U)  |     $7.56\text{ ms}$      |
| **Stage 7: Actuation Dispatch**  | Safety clamping and relay bitmask dispatch                          | FastAPI $\to$ ESP32 $\to$ Arduino Mega D22–D27 |     $6.60\text{ ms}$      |
| **Total Pipeline Latency**       | **Complete Closed-Loop Perception-to-Action Feedback Cycle**        | **Integrated GridFlowX System**                |   **$39.06\text{ ms}$**   |

The measured total closed-loop latency of **$39.06\text{ ms}$** comfortably satisfies the **$100\text{ ms}$ ($10\text{ Hz}$)** real-time control deadline, providing a **$60.94\text{ ms}$ ($60.94\%$) safety margin** with **$100.00\%$ deadline compliance**.

Key reliability and safety characteristics include:

- **Inter-MCU Serial Reliability:** $99.9984\%$ packet delivery success rate ($864,000$ packets, 14 CRC errors) with median latency of $1.4\text{ ms}$.
- **Hardware Failsafe Preemption:** Local Arduino Mega hardware comparator interrupts disengage critical contactors in **$<10.0\text{ ms}$** during overcurrent, short circuit, or thermal runaway, bypassing network latencies entirely.
- **Deterministic Safety Envelope:** A hardcoded rule layer verifies all AI dispatch commands prior to actuation, clamping continuous battery current to $\pm 5.0\text{ A}$, enforcing SoC boundaries ($20.0\% \le \text{SoC} \le 95.0\%$), isolating the grid intertie during voltage sags ($<180\text{ V}$), and strictly guaranteeing that Tier 1 Critical Load is never shed.

---

### 7.6.2 Energy Management Performance

Table 7.10 synthesizes the authoritative Key Performance Indicators (KPIs) of GridFlowX, comparing empirical and simulated outcomes against standard rule-based heuristics.

**Table 7.10: Integrated GridFlowX System Technical Performance Summary**

| Key Performance Indicator                 |    Benchmark Baseline     |             GridFlowX Achieved Result              |                 Validation Domain / Verification Status                 |
| :---------------------------------------- | :-----------------------: | :------------------------------------------------: | :---------------------------------------------------------------------: |
| **Monthly Grid Electricity Bill**         |     \$142.80 / month      |                **\$110.82 / month**                |        Simulated 30-Day Evaluation (**$22.4\%$ Cost Reduction**)        |
| **Peak-Tariff Grid Energy Imports**       |     $48.2\text{ kWh}$     |               **$11.4\text{ kWh}$**                |        Simulated 30-Day Evaluation (**$76.3\%$ Peak Reduction**)        |
| **Solar Renewable Self-Consumption**      |         $74.6\%$          |                    **$93.8\%$**                    |   Simulated 30-Day Evaluation (**$+19.2\text{ percentage points}$**)    |
| **Tier 1 Critical Load Unserved Energy**  |     $0.0\text{ kWh}$      |        **$0.0\text{ kWh}$ (0 Violations)**         | Physical & Simulation Validation (**$100.00\%$ Critical Availability**) |
| **Projected Battery Cycle Lifespan**      |       1,200 cycles        |                  **1,850 cycles**                  |       MATLAB Rainflow Analysis (**$+54.1\%$ Lifespan Extension**)       |
| **Daily Harvested Solar PV Energy**       | $\ge 120.0\text{ Wh/day}$ |             **$152.79\text{ Wh/day}$**             |                MATLAB/Simulink Simulation (**PASS** ✅)                 |
| **Common DC Bus Voltage Ripple**          |       $\le 8.33\%$        |        **$2.00\%$ ($12.00\text{ V}$ mean)**        |             Physical & Simulation Validation (**PASS** ✅)              |
| **Solar Yield Forecast Accuracy ($R^2$)** |      $R^2 \ge 0.85$       |  **$R^2 = 0.8976, \text{MAE} = 17.15\text{ W}$**   |        Benchmark Holdout Test (**$3.12\text{ ms}$ CPU Latency**)        |
| **Load Demand Forecast Accuracy ($R^2$)** |      $R^2 \ge 0.90$       |  **$R^2 = 0.9522, \text{MAE} = 14.93\text{ W}$**   |          Benchmark Holdout Test (**$98.00\%$ WAPE Accuracy**)           |
| **Battery SoH Estimation Accuracy (MAE)** |  $\text{MAE} \le 2.0\%$   |           **Knee $\text{MAE} = 1.30\%$**           |        NASA Dataset Benchmark (**$1.37\text{ ms}$ CPU Latency**)        |
| **Fault Detection Accuracy & ROC-AUC**    |   $\text{Acc} \ge 95\%$   | **$\text{Acc} = 99.31\%, \text{ROC-AUC} = 1.000$** |          Benchmark Holdout Test (**$100\%$ Critical Recall**)           |
| **Inter-MCU UART Reliability (CRC-8)**    |        $>99.90\%$         |         **$99.9984\%$ (14 errors / 864k)**         |       Physical 24-Hour Test (**$1.4\text{ ms}$ Median Latency**)        |
| **Hardware Failsafe Trip Latency**        |     $<50.0\text{ ms}$     |               **$<10.0\text{ ms}$**                |           Physical Fault Injection (**Zero-Miss Protection**)           |
| **Closed-Loop Feedback Cycle Time**       |    $<100.0\text{ ms}$     |               **$39.06\text{ ms}$**                |             Integrated System (**$60.94\%$ Safety Margin**)             |

---

## 7.7 Results Summary

Chapter 7 presented the rigorous experimental, simulated, and computational validation of the GridFlowX microgrid platform across all six development domains:

1. **Physical Hardware Validation:** Verified stable $12\text{ V}$ power bus regulation, low-noise $5\text{ V}$ and $3.3\text{ V}$ logic rails, sensor linearity ($R^2 \ge 0.9989$), $99.9984\%$ inter-MCU UART packet delivery, sub-10 ms failsafe interrupt response, and reliable 6-channel relay switching.
2. **Proteus SPICE Circuit Simulation:** Confirmed electrical schematic validity, safe 5V-to-3.3V logic level translation, ADC signal conditioning, and relay coil flyback suppression below $0.68\text{ V}$.
3. **MATLAB/Simulink Simulation Model:** Validated $98.6\%$ P&O MPPT efficiency harvesting $152.79\text{ Wh/day}$, $96.00\%$ battery round-trip efficiency, sub-18 ms DC bus transient recovery ($2.00\%$ ripple), zero unserved critical load energy, and an extended battery life of 1,850 cycles via online Rainflow degradation analysis ($R^2 = 0.994$ correlation with Proteus).
4. **AI Model Benchmarking:** Achieved high accuracy across all five domain agents—Solar Forecaster ($R^2 = 0.8976$), Load Forecaster ($R^2 = 0.9522$, WAPE $98.00\%$), Battery Health Estimator (knee SoH MAE $1.30\%$, RUL MAE $3.38\text{ cycles}$), Fault Diagnostics ($99.31\%$ accuracy, $1.0000$ ROC-AUC, $100\%$ critical fault recall), and PPO Energy Decision Agent ($99.44\%$ mode accuracy, $R^2 = 0.9934$), with a cumulative 7-stage CPU inference latency of only $7.56\text{ ms}$.
5. **Web Interface Verification:** Demonstrated real-time operational visibility through the local ESP32 dashboard (`http://192.168.4.1`) and the Next.js 14 cloud web application across six analytical views, supporting automated streaming and Human-in-the-Loop supervisory control.
6. **Integrated Cyber-Physical Performance:** Verified a complete closed-loop feedback latency of $39.06\text{ ms}$ under the $100\text{ ms}$ real-time control deadline ($60.94\%$ safety margin), while delivering a $22.4\%$ monthly electricity cost reduction, a $76.3\%$ peak-tariff grid import reduction, a $19.2\text{ percentage point}$ increase in renewable self-consumption, and $100.00\%$ Tier 1 critical load availability.

These comprehensive results provide robust, multi-tiered validation of the GridFlowX cyber-physical architecture, providing the definitive technical foundation for the conclusions and future research directions presented in Chapter 8.

---
