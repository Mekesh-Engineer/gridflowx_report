# CHAPTER 1: INTRODUCTION

## 1.1 ORIGIN OF PROJECT

Worldwide transition to decentralized low-carbon energy systems has accelerated penetration of Distributed Energy Resources (DERs), primarily solar Photovoltaic (PV) arrays and Battery Energy Storage Systems (BESS), integrated into hybrid microgrids. Local generation and consumption of electrical power enables higher security of supply to end-users, eliminated long transmission line losses, and promotes active participation in demand-side energy markets. However, the autonomous operations of such low-voltage hybrid microgrids presents complex cyber-physical challenges:

- Stochastic Renewable Intermittency Stochastic solar irradiance variations caused by transient cloud coverage and atmospheric phenomena produce abrupt power ramps on a common DC bus, necessitating short-term predictive look-ahead to optimally balance energy availability with load demand

- Volatile Multi-tier Load Transients Uncoordinated switching of domestic/industrial loads produces unpredictable demand surges that may produce severe voltage sag events, inverter overloads, and time-of-use tariff penalties

- Electrochemical Battery Degradation Ad hoc charge-discharge cycling at extreme States of Charge ($\text{SoC} < 20\%$, $> 95\%$), excessive discharge C-rates, and elevated cell temperatures expedite capacity fade and Equivalent Series Resistance ($\text{ESR}$) increase without proper State-of-Health ($\text{SoH}$) estimation mechanisms

- Dynamic Time-of-Use (ToU) Electricity Rates Static control algorithms cannot arbitrate energy between DERs according to a fluctuating ToU tariff schedule, unnecessarily burdening the microgrid economic dispatch with high import prices during peak pricing windows

- Communication Latency and Single Point of Failure Purely Cloud-based optimization architectures suffer 100+ ms controller update delays ($500\text{ ms}$) and cannot guarantee safe operations during network outages while simplistic embedded controllers lack multi-interval predictive lookahead capabilities

![Figure 1.1: SMART AI-DRIVEN MICROGRID ENERGY MANAGEMENT AND MONITORING SYSTEM](../infographics/images/figure1.1.png)

_Figure 1.1: Conceptual Architecture of Autonomous Microgrid Energy Management_

This project proposes the GridFlowX (Smart AI-Driven Microgrid Energy Management and Monitoring System), whose design architecture is depicted in Figure 1.1. On the physical layer, the system employs a 20 W monocrystalline PV array, 11.1 V (2600 mAh) 3S Li-ion BESS, phase 230 VAC grid interface, and 3-tiers of prioritized electrical load bank (50 $\Omega$ critical to 6 $\Omega$ sheddable resistive heating elements). A 100 Hz synchronous master timing bus collects power and thermal telemetry ($V, I, T$) for a distributed AI perception system comprising solar forecast (2-layer Residual LSTM), multi-tier load prediction (Horizon-Aware Residual LSTM), battery health estimation (Multi-Task LSTM), and fault detection (Isolation Forest).

The 16-Dimensional state vector ($\mathbf{s}_t$) drives a Proximal Policy Optimization (PPO) deep reinforcement learning algorithm that optimizes economic dispatch while minimizing battery degradation costs. Importantly, raw AI outputs must pass a non-bypassable deterministic edge safety envelope that formally guarantees 5 physical invariants (100% critical load uptime, 20% - 95% State of Charge (SoC) bounds, < 50 C thermal cutoff, and < 15 ms anti-islanding trip response) through a distributed dual-microcontroller (ESP32 Master, Arduino Mega 2560 Slave) actuation system on a shared 12 V DC bus. This end-to-end control architecture enables cloud-free power arbitration that is both economically optimal and minimizes battery aging through real-time power electronics telemetry.

---

## 1.2 Existing Energy Management Practices

The conventional approaches predominantly employ rule-based heuristics implemented in programmable logic controllers or embedded microcontrollers to implement microgrid power flow algorithms:

1. PV Generation Prioritization: Solar PV power is always directed to local loads to minimize AC grid import

2. Battery Charging: When PV generation exceeds local load demand, surplus energy is directed to charge the battery bank until reaching a fixed voltage threshold

3. Battery Discharging: When PV generation is insufficient to satisfy load demand, power is drawn from the battery until reaching a specified SoC floor

4. AC Grid Import: When PV generation and battery power are both inadequate, microgrid load is directly supplied by the AC utility grid irrespective of prevailing energy tariffs

Though inherently simple to implement, these conventional control strategies suffer several operational limitations:

- Non-anticipative optimization due to absence of predictive lookahead capabilities beyond instantaneous sensor threshold crossings

- Expedited battery degradation due to ignore of electrochemical aging phenomena (SEI growth, micro-cycling)

- Energy import during peak tariff hours due to inability to forecast shifting Time-of-Use (ToU) energy pricing patterns

- Non-priority based load shedding that can result in equipment damage during system faults

---

## 1.3 Existing Monitoring Technologies

Across industry and academia, automated microgrid power management solutions largely fall under 4 major technology categories:

1. Centralized SCADA/Industrial PLC Systems: Employ rugged industrial PLCs (Siemens S7, Allen-Bradley) and fieldbuses (Modbus TCP, IEC 61850) for reliable utility scale deployments but require considerable capital investment and do not natively support model estimation or machine learning methods at the edge

2. Cloud-Focused IoT Platforms: Aggregate sensor data from edge gateways (Raspberry Pi, ESP32) for optimization on commercial cloud servers (AWS IoT, Microsoft Azure) but introduce unacceptable latencies ($500\text{ ms}$) and single point of failure risks for internet-dependent safety-critical control applications

3. Commercial Hybrid Inverters: Integrated "black-box" systems (SolarEdge, Victron, Enphase) provide turn-key microinverter and battery inverter solutions but do not allow custom multi-agent machine learning, multi-tier load priority arbitration, or battery degradation minimization algorithms

4. Classical Optimization Approaches: Methods like Model Predictive Control (MPC) and Mixed-Integer Linear Programming (MILP) theoretically guarantee optimality under prescribed constraints but require knowledge of system dynamics and are computationally intensive compared to embedded implementations

These limitations motivate the need for a novel hybrid cyber-physical architecture that combines edge safety supervisors with multi-agent machine learning and reinforcement learning optimization

---

## 1.4 Problem Statement

Upon technical evaluation of existing low-voltage hybrid microgrid control and power management architectures, several challenging areas emerge that require substantial investigation:

- Renewable Generation Variability: Cloud-induced solar irradiance fluctuations necessitate rolling generation forecasts (15 - 60 min ahead) to avoid abrupt DC bus voltage sag events and unnecessary battery charge/discharge cycles

- Multi-tier Load Demand Transients: Indiscriminate switching of domestic and industrial loads produces unpredictable power demand surges that exceed local generation capabilities and incur time-of-use tariff penalties in some cases

- Unmonitored Battery Aging: Operations without continuous battery State-of-Health ($\text{SoH}$), Equivalent Series Resistance ($\text{ESR}$), and Remaining Useful Life ($> 95\%$0__) estimation algorithms accelerates electrochemical degradation and prematurely terminates battery lifespan by >$> 95\%$1\_\_

- Non-optimal Economic Dispatch of DERs: Inability to jointly optimize solar yield, battery power, and dynamic time-of-use electricity rates leads to unnecessarily high utility grid import costs

- Diagnostics Latency, Protection Gaps: Conventional overcurrent protection does not identify incipient faults (PV soiling, capacitor aging, sensor drift, relay contact weld) that can lead to equipment damage

- Cloud Single Point of Failure: Complete reliance on Cloud-based power management algorithms fails during network outages and underscores need for alternative non-bypassable safety supervisor where `AI Proposes != Hardware Executes`

---
