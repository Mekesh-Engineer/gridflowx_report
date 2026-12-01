| CHAPTER NO. | TITLE                                                  | PAGE NO. |
| :---------: | ------------------------------------------------------ | :------: |
|             | **ABSTRACT**                                           |    V     |
|             | **LIST OF FIGURES**                                    |    VI    |
|             | **LIST OF TABLES**                                     |   VIII   |
|             | **LIST OF ABBREVIATIONS**                              |    IX    |
|    **1**    | **INTRODUCTION**                                       |  **1**   |
|             | 1.1 Project Background                                 |    1     |
|             | 1.2 Existing Energy Management Practices               |    2     |
|             | 1.3 Existing Monitoring Technologies                   |    2     |
|             | 1.4 Problem Statement                                  |    3     |
|    **2**    | **LITERATURE REVIEW**                                  |  **5**   |
|             | 2.1 Microgrid Energy Management Systems                |    5     |
|             | 2.4 Literature Summary and Research Gaps               |    7     |
|    **3**    | **PROPOSED METHODOLOGY**                               |  **9**   |
|             | 3.1 Project Objectives                                 |    9     |
|             | 3.2 System Block Diagram                               |    10    |
|             | 3.3 System Architecture                                |    11    |
|             | 3.4 Circuit Diagram                                    |    11    |
|             | 3.5 AI-Driven Energy Management                        |    14    |
|             | 3.5.1 Solar Power Forecasting Agent                    |    14    |
|             | 3.5.2 Load Forecasting Agent                           |    14    |
|             | 3.5.3 Battery Health Estimation Agent                  |    15    |
|             | 3.5.4 Fault Detection and Isolation Agent              |    15    |
|             | 3.5.5 Energy Optimization Agent                        |    16    |
|             | 3.5.6 AI Agent Coordination and Decision Workflow      |    17    |
|             | 3.6 IoT-Integrated Web Application                     |    18    |
|             | 3.6.1 Data Acquisition and Telemetry                   |    18    |
|             | 3.6.2 Communication and Data Transmission              |    18    |
|             | 3.6.3 Real-Time Monitoring and Visualization           |    19    |
|             | 3.6.4 Remote Control and Notifications                 |    19    |
|             | 3.7 Methodology Summary                                |    20    |
|    **4**    | **MODELLING AND SIMULATION**                           |  **24**  |
|             | 4.1 Simulation Environment and Parameters              |    24    |
|             | 4.2 Solar PV and MPPT Model                            |    26    |
|             | 4.2.1 PV Array Mathematical Model                      |    26    |
|             | 4.2.2 Irradiance Modelling and MPPT Control            |    27    |
|             | 4.3 Battery Energy Storage System Model                |    28    |
|             | 4.3.1 Battery Equivalent Circuit and SOC Estimation    |    28    |
|             | 4.3.2 Battery Thermal and Degradation Analysis         |    29    |
|             | 4.4 Grid Interface and DC Bus Model                    |    30    |
|             | 4.4.1 Grid Interface, Rectifier and DC Bus             |    30    |
|             | 4.4.2 Sensor Conditioning and ADC Model                |    31    |
|             | 4.5 Load Prioritization and Supervisory Control        |    32    |
|             | 4.5.1 Multi-Tier Dynamic Load Model                    |    32    |
|             | 4.5.2 Stateflow Control and Load Shedding              |    33    |
|             | 4.6 Simulation Summary                                 |    35    |
|    **5**    | **HARDWARE IMPLEMENTATION**                            |  **37**  |
|             | 5.1 Hardware Components and Specifications             |    37    |
|             | 5.2 Hardware Component Description                     |    38    |
|             | 5.2.1 ESP32-WROOM-32E Module                           |    38    |
|             | 5.2.2 Arduino Uno Board                                |    39    |
|             | 5.2.4 Two-Channel Relay Module                         |    40    |
|             | 5.2.5 Current Sensor Module                            |    41    |
|             | 5.2.6 DS18B20 Temperature Sensor                       |    42    |
|             | 5.2.7 Voltage Sensor Module                            |    42    |
|             | 5.2.8 10 W Polycrystalline PV Panel                    |    43    |
|             | 5.2.9 12 V Lithium-Ion Battery                         |    43    |
|             | 5.2.10 Lithium Battery Charger and BMS                 |    44    |
|             | 5.2.11 230 V AC–12 V AC Transformer                    |    44    |
|             | 5.2.12 W10 Bridge Rectifier                            |    45    |
|             | 5.2.13 Bassoon BBDC124 55 W DC–AC Converter            |    45    |
|             | 5.2.15 16 × 2 LCD with I²C Interface                   |    46    |
|             | 5.4 Hardware Implementation Summary                    |    47    |
|    **6**    | **SOFTWARE IMPLEMENTATION**                            |  **49**  |
|             | 6.1 Software Architecture and Technology Stack         |    49    |
|             | 6.2 Embedded Firmware Development                      |    50    |
|             | 6.2.1 Sensor Data Acquisition and Processing           |    50    |
|             | 6.2.2 Electrical and Temperature Monitoring            |    51    |
|             | 6.2.3 Relay Control and Local Operation                |    51    |
|             | 6.2.4 UART Telemetry and Data Validation               |    52    |
|             | 6.3 Agentic AI Implementation                          |    53    |
|             | 6.3.1 AI Agent Architecture and Orchestration          |    53    |
|             | 6.3.2 Solar Forecasting Agent                          |    54    |
|             | 6.3.3 Load Forecasting Agent                           |    54    |
|             | 6.3.4 Battery Health Monitoring Agent                  |    55    |
|             | 6.3.5 Fault Detection and Diagnosis Agent              |    56    |
|             | 6.3.6 Energy Management and Decision Agent             |    57    |
|             | 6.4 Backend and Cloud Implementation                   |    59    |
|             | 6.4.1 FastAPI Backend and Data Ingestion               |    59    |
|             | 6.4.2 AI Inference and Decision Services               |    60    |
|             | 6.4.3 Database, Security and Real-Time Synchronization |    60    |
|             | 6.4.4 API Communication and Error Handling             |    61    |
|             | 6.5 Web Dashboard and Frontend                         |    62    |
|             | 6.5.1 Real-Time Monitoring and Visualization           |    62    |
|             | 6.5.2 AI Decisions and Diagnostics                     |    63    |
|             | 6.5.3 Remote Control and User Interaction              |    63    |
|             | 6.5.4 ESP32 Local Web Interface and Fallback           |    64    |
|             | 6.6 System Integration and Communication               |    65    |
|             | 6.7 Software Implementation Summary                    |    66    |
|    **7**    | **RESULTS AND DISCUSSION**                             |  **67**  |
|             | 7.1 Hardware Prototype                                 |    67    |
|             | 7.2 Proteus Simulation Results                         |    69    |
|             | 7.2.1 Circuit Results and Waveforms                    |    69    |
|             | 7.2.2 Sensor and Relay Verification                    |    70    |
|             | 7.3 MATLAB/Simulink Results                            |    71    |
|             | 7.3.1 PV, MPPT and Battery Performance                 |    71    |
|             | 7.3.2 DC Bus, Load Response and Control Validation     |    73    |
|             | 7.3.3 Battery SOC and Energy Balance                   |    74    |
|             | 7.4 AI Model Evaluation                                |    75    |
|             | 7.4.1 Solar Forecasting Performance                    |    75    |
|             | 7.4.2 Load Forecasting Performance                     |    76    |
|             | 7.4.3 Battery Health Estimation Performance            |    77    |
|             | 7.4.4 Fault Detection Performance                      |    78    |
|             | 7.4.5 Energy Optimization Performance                  |    79    |
|             | 7.4.6 Agentic AI Integration Results                   |    80    |
|             | 7.5 Web Application and Monitoring Results             |    81    |
|             | 7.5.1 Web Dashboard Interfaces                         |    81    |
|             | 7.5.2 ESP32 Local Fallback Interface                   |    82    |
|             | 7.5.3 Telemetry and Remote Control Verification        |    83    |
|             | 7.6 System Performance and Limitations                 |    84    |
|             | 7.7 Results Summary                                    |    85    |
|    **8**    | **CONCLUSION AND FUTURE SCOPE**                        |  **87**  |
|             | 8.1 Conclusion                                         |    87    |
|             | 8.2 System Limitations                                 |    88    |
|             | 8.3 Future Scope                                       |    89    |
|             | **REFERENCES**                                         |  **90**  |
|             | **APPENDIX**                                           |  **93**  |
|             | A.1 Embedded Firmware                                  |    93    |
|             | A.2 AI Model Configuration                             |    95    |
|             | A.3 Backend API Implementation                         |    96    |
|             | A.4 Database Schema                                    |    98    |
|             | A.5 Web Application Configuration                      |    99    |
|             | **PROJECT GOALS AND SDG MAPPING**                      | **100**  |

# LIST OF FIGURES

| FIGURE No. | TITLE                                                                                                                     | PAGE No. |
| :--------- | :------------------------------------------------------------------------------------------------------------------------ | :------: |
| 1.1        | Conceptual Architecture of Autonomous Microgrid Energy Management                                                         |    1     |
| 3.1        | Overall Block Diagram of Proposed GridFlowX System                                                                        |    10    |
| 3.2        | 5-Layer Hierarchical Architecture of GridFlowX                                                                            |    11    |
| 3.3        | Dual-Microcontroller (ESP32 Master + Arduino Mega Slave) Real-Time Control and Task Execution Flowchart                   |    13    |
| 3.4        | Multi-Agent AI System Architecture and Inference Pipeline                                                                 |    14    |
| 3.5        | Deterministic Safety Envelope Supervisory Verification and Actuation Clamping Flowchart                                   |    17    |
| 3.6        | Web Application and Cloud Data Synchronization Architecture                                                               |    18    |
| 3.7        | Edge-to-Cloud Telemetry Data Flow Pipeline                                                                                |    19    |
| 3.8        | Human-in-the-Loop (HITL) Supervisory Manual Relay Override and Audit Workflow                                             |    23    |
| 4.1        | Top-Level MATLAB/Simulink Microgrid System Simulation Schematic                                                           |    25    |
| 4.2        | Solar Photovoltaic Generation and P&O MPPT Subsystem Schematic                                                            |    26    |
| 4.3        | Lithium-Ion Battery Energy Storage System (BESS) Subsystem Schematic                                                      |    28    |
| 4.4        | AC Utility Grid Interface, Step-Down Transformer, and Rectifier Subsystem Schematic                                       |    30    |
| 4.5        | Multi-Tier Prioritized Dynamic Load Bank and DC Bus Subsystem Schematic                                                   |    31    |
| 4.6        | Stateflow Finite State Machine (FSM) Microgrid Operational Mode Transition Decision Flowchart                             |    32    |
| 4.7        | MATLAB/Simulink Solar PV I-V and P-V Characteristics Under Irradiance Variations                                          |    33    |
| 4.8        | Simulink Battery BESS Charge/Discharge Performance and Dynamic SoC Curves                                                 |    34    |
| 4.9        | DC Microgrid Bus Voltage Transient Response under Step Load Transitions                                                   |    34    |
| 4.10       | Stateflow Finite State Machine Relay Switching Timeline across Operational Modes                                          |    35    |
| 4.11       | Battery Electrochemical Degradation and Rainflow Cycle Counting Evaluation                                                |    35    |
| 4.12       | Tri-Source Power Balance Verification ($P_{\text{solar}} + P_{\text{batt}} + P_{\text{grid}} = P_{\text{load}}$)          |    36    |
| 4.13       | Cumulative Operating Cost Comparison between PPO Policy and Rule-Based Baseline                                           |    36    |
| 5.1        | Hardware Components Interfacing and Edge Control Wiring Layout                                                            |    47    |
| 5.2        | ESP32-WROOM-32E Master Controller                                                                                         |    38    |
| 5.3        | Arduino Mega 2560 R3 Slave Controller                                                                                     |    39    |
| 5.4        | Bidirectional UART Logic Level Shifter Interface                                                                          |    40    |
| 5.5        | 6-Channel Optocoupled 5V Relay Module                                                                                     |    41    |
| 5.6        | ACS712 Current Sensor Module                                                                                              |    41    |
| 5.7        | DS18B20 1-Wire Temperature Sensor Probe                                                                                   |    42    |
| 5.8        | Precision Resistive DC Voltage Divider Network                                                                            |    43    |
| 5.9        | 20 W Monocrystalline PV Panel                                                                                             |    43    |
| 5.10       | 12 V Lithium-ion Battery Pack                                                                                             |    44    |
| 5.11       | 10 A MPPT Solar Charge Controller                                                                                         |    44    |
| 5.12       | 230 VAC to 12 VAC Step-Down Isolation Transformer                                                                         |    45    |
| 5.13       | W10 Silicon Bridge Rectifier Module                                                                                       |    45    |
| 5.14       | LM2596 DC-DC Step-Down Buck Converter Module                                                                              |    46    |
| 5.15       | AMS1117-3.3 Linear Voltage Regulator                                                                                      |    46    |
| 5.16       | 16×2 Character LCD with PCF8574 I²C Module                                                                                |    47    |
| 6.1        | ESP32 FreeRTOS Dual-Core Real-Time Task Partitioning and Inter-Core Queue Synchronization Architecture                    |    51    |
| 6.2        | Arduino Mega 2560 Multi-Channel Analog Sensor Acquisition, Digital Filtering, and Serialization Pipeline                  |    52    |
| 6.3        | Inter-Controller 38-Byte Binary Telemetry Frame Format and Field Layout                                                   |    53    |
| 6.4        | End-to-End AI/ML Model Training, Optimization, Serialization, and Deployment Pipeline                                     |    54    |
| 6.5        | Dual-Stream Residual LSTM Architectures for Multi-Horizon Solar Generation and Tier-Disaggregated Load Demand Forecasting |    55    |
| 6.6        | Multi-Task Learning (MTL) Recurrent Neural Network Topology for Simultaneous Battery Health, ESR, and RUL Estimation      |    56    |
| 6.7        | Two-Tier Hybrid AI Fault Detection, Isolation, and Protective Relay Trip Decision Flowchart                               |    57    |
| 6.8        | Proximal Policy Optimization (PPO) Actor-Critic Multi-Head Policy and Value Network Architecture                          |    58    |
| 6.9        | FastAPI Asynchronous Telemetry Ingestion, Pydantic Schema Validation, and Real-Time WebSocket Broadcast Architecture      |    60    |
| 6.10       | Supabase PostgreSQL Relational Schema Entity-Relationship (ER) Diagram and Data Organization                              |    61    |
| 6.11       | Architectural Evolution: ESP32 Local Embedded Dashboard vs Next.js 14 Full-Stack Cloud Architecture                       |    62    |
| 6.12       | Multi-Agent AI Sequential Orchestration and Closed-Loop Perception-to-Action Pipeline                                     |    65    |
| 7.1        | Assembled Physical GridFlowX Hardware Prototype Testbed                                                                   |    67    |
| 7.2        | Proteus SPICE Schematic Diagram of Dual-MCU Microgrid Circuit                                                             |    69    |
| 7.3        | Proteus Interactive Simulation Run and Dynamic Switching Response                                                         |    69    |
| 7.4        | Solar Forecaster Training and Validation Huber Loss Convergence Curve across 100 Epochs                                   |    71    |
| 7.5        | 48-Hour Continuous Test Trajectory of Actual vs Predicted Solar Generation with Confidence Bands                          |    71    |
| 7.6        | Solar Forecast Mean Absolute Error (MAE) Scaling across 15-to-60 Minute Forward Horizons                                  |    72    |
| 7.7        | Solar Event Classification Confusion Matrix                                                                               |    72    |
| 7.8        | Solar Event Multi-Class Receiver Operating Characteristic (ROC) Curves                                                    |    73    |
| 7.9        | Solar Forecaster Single-Sample CPU Inference Latency Distribution                                                         |    73    |
| 7.10       | Load Demand Forecaster Residual LSTM Training and Validation Loss Convergence Curve                                       |    74    |
| 7.11       | 48-Hour Household Load Demand Profile Comparing Actual vs Horizon-Aware Predicted Trajectory                              |    75    |
| 7.12       | Load Demand Forecast MAE Scaling across 15-to-60 Minute Forward Horizons                                                  |    75    |
| 7.13       | High-Frequency Transient Peak Load Surge Benchmark and Underestimation Error Analysis                                     |    76    |
| 7.14       | 4-Tier Sub-Metered Circuit Priority Decomposition Forecast Performance                                                    |    76    |
| 7.15       | Load Forecaster Single-Sample CPU Inference Latency Distribution                                                          |    77    |
| 7.16       | NASA Ames PCoE Battery Run-to-Failure Capacity Degradation Curves                                                         |    77    |
| 7.17       | Holdout Cell Actual vs Multi-Task LSTM Predicted State of Health (SoH %) Trajectory                                       |    78    |
| 7.18       | Battery SoH Prediction Residual Error Bounds (±2.0%) across Full Operating Lifespan                                       |    78    |
| 7.19       | Actual vs Predicted Internal Resistance (ESR mΩ) Electrochemical Growth                                                   |    79    |
| 7.20       | Actual vs Predicted Remaining Useful Life (RUL Cycles to 70% SoH Threshold)                                               |    79    |
| 7.21       | Battery Health LSTM Single-Sample CPU Inference Latency Distribution                                                      |    80    |
| 7.22       | 8-Class Fault Classification Confusion Matrix across Microgrid Operating Conditions                                       |    80    |
| 7.23       | Diagnostic Classification Accuracy across 8 Discrete Physical Microgrid States                                            |    81    |
| 7.24       | Fault Detection F1-Score Performance across Physical Fault Categories                                                     |    81    |
| 7.25       | Multi-Class Receiver Operating Characteristic (ROC) Curves (ROC-AUC = 1.0000)                                             |    82    |
| 7.26       | Nominal vs Out-of-Distribution (OOD) Sensor Noise Stress Test Classification Performance                                  |    82    |
| 7.27       | Fault Detection & Diagnostics Single-Sample CPU Latency Distribution                                                      |    83    |
| 7.28       | 5-Mode Operational Dispatch Decision Confusion Matrix                                                                     |    83    |
| 7.29       | Energy Decision Mode F1-Score Performance across 5 Dispatch Categories                                                    |    84    |
| 7.30       | Actual vs Predicted Continuous Battery Power Setpoint (P_batt) Trajectory                                                 |    84    |
| 7.31       | Actual vs Predicted Continuous Grid Power Exchange (P_grid) Command Trajectory                                            |    85    |
| 7.32       | Battery Power Command Parity Scatter Alignment with Linear Regression (R^2 = 0.9934)                                      |    85    |
| 7.33       | Energy Management Decision Agent Single-Sample CPU Latency Distribution                                                   |    86    |
| 7.34       | 7-Stage Sequential Execution Latency Waterfall of GridFlowX AI Pipeline                                                   |    86    |
| 7.35       | Master Cross-Agent Empirical Performance, Real-Time Latency, and Memory Allocation Dashboard                              |    87    |
| 7.36       | ESP32-Hosted Prototype Web Dashboard for Real-Time Telemetry and Measurement Monitoring                                   |    88    |
| 7.37       | GridFlowX Central Real-Time Web Monitoring Dashboard Interface                                                            |    88    |
| 7.38       | Solar PV Yield Analytics and Predictive Generation Interface                                                              |    89    |
| 7.39       | Battery Energy Storage System (BESS) Health and Electrochemical Diagnostics Interface                                     |    89    |
| 7.40       | Utility Grid Power Flow and Dynamic Time-of-Use (ToU) Tariff Tracking View                                                |    90    |
| 7.41       | Multi-Agent AI Policy Recommendations and Real-Time Action Dispatch View                                                  |    90    |
| 7.42       | Edge Device Hardware Diagnostics and Serial Telemetry Log Console                                                         |    91    |

---

# LIST OF TABLES

| TABLE No. | TITLE                                                                               | PAGE No. |
| :-------- | :---------------------------------------------------------------------------------- | :------: |
| 3.1       | End-to-End Telemetry Pipeline Latency Budget                                        |    18    |
| 3.2       | UART Binary Telemetry Frame Structure (Arduino Mega $\to$ ESP32)                    |    19    |
| 3.3       | Standardized JSON Telemetry Payload Schema                                          |    20    |
| 3.4       | Supabase Relational Database Schema Definitions                                     |    21    |
| 4.1       | Microgrid Simulation Parameters and Subsystem Ratings                               |    25    |
| 5.1       | Hardware Bill of Materials (BOM) and Component Specifications                       |    37    |
| 5.2       | 6-Channel Relay Module Assignment Matrix and Protection Thresholds                  |    40    |
| 6.1       | Software Technology Stack and Framework Specifications                              |    49    |
| 6.2       | Multi-Agent AI Model Architecture and Training Benchmark Summary                    |    53    |
| 7.1       | Sensor Calibration Equations and Measurement Accuracy Verification                  |    68    |
| 7.2       | Official Simulation Results and KPI Verification Matrix                             |    69    |
| 7.3       | Solar Power Multi-Horizon Forecast Accuracy Breakdown (`GridFlowXSolarLSTM`)        |    70    |
| 7.4       | Load Demand Multi-Horizon Forecast Performance (`LoadLSTMForecaster`)               |    74    |
| 7.5       | Fault Detection and Classification Performance Breakdown by Class                   |    80    |
| 7.6       | Comparative Energy Management Performance (PPO Policy vs Rule-Based Baseline)       |    83    |
| 7.7       | Master Empirical Performance Summary of AI Models (Phase-I Training & Benchmarking) |    85    |
| 7.8       | User Interface Validation Mapping and Operational Functions                         |    86    |
| 7.9       | End-to-End Latency Profile of GridFlowX Perception-to-Action Pipeline               |    86    |
| 7.10      | Integrated GridFlowX System Technical Performance Summary                           |    87    |
| A.1       | Runtime Environment Variables Used in the Backend and Web Application               |    99    |
| A.2       | Supabase Database Relational Schema Definitions                                     |    98    |
| SDG.1     | United Nations Sustainable Development Goals (SDGs) Mapping Matrix                  |   100    |

---

# LIST OF ABBREVIATIONS

| ABBREVIATION | EXPANSION                                                         |
| :----------- | :---------------------------------------------------------------- |
| **AC**       | Alternating Current                                               |
| **ADC**      | Analog-to-Digital Converter                                       |
| **AI**       | Artificial Intelligence                                           |
| **API**      | Application Programming Interface                                 |
| **ARIMA**    | AutoRegressive Integrated Moving Average                          |
| **BESS**     | Battery Energy Storage System                                     |
| **BOM**      | Bill of Materials                                                 |
| **CC-CV**    | Constant Current - Constant Voltage                               |
| **CDC**      | Change Data Capture                                               |
| **CRC**      | Cyclic Redundancy Check                                           |
| **DC**       | Direct Current                                                    |
| **DER**      | Distributed Energy Resources                                      |
| **DoD**      | Depth of Discharge                                                |
| **DQN**      | Deep Q-Network                                                    |
| **EIS**      | Electrochemical Impedance Spectroscopy                            |
| **EMI**      | Electromagnetic Interference                                      |
| **EMS**      | Energy Management System                                          |
| **EOL**      | End of Life                                                       |
| **ESR**      | Equivalent Series Resistance                                      |
| **FSM**      | Finite State Machine                                              |
| **GAE**      | Generalized Advantage Estimation                                  |
| **GPIO**     | General Purpose Input / Output                                    |
| **HIL**      | Hardware-in-the-Loop                                              |
| **HITL**     | Human-in-the-Loop                                                 |
| **HTTP**     | Hypertext Transfer Protocol                                       |
| **I2C**      | Inter-Integrated Circuit                                          |
| **IoT**      | Internet of Things                                                |
| **ISR**      | Interrupt Service Routine                                         |
| **JSON**     | JavaScript Object Notation                                        |
| **LCD**      | Liquid Crystal Display                                            |
| **LSTM**     | Long Short-Term Memory Network                                    |
| **MAE**      | Mean Absolute Error                                               |
| **MCU**      | Microcontroller Unit                                              |
| **MILP**     | Mixed-Integer Linear Programming                                  |
| **ML**       | Machine Learning                                                  |
| **MPC**      | Model Predictive Control                                          |
| **MPPT**     | Maximum Power Point Tracking                                      |
| **MSE**      | Mean Squared Error                                                |
| **MTL**      | Multi-Task Learning                                               |
| **ONNX**     | Open Neural Network Exchange                                      |
| **P&O**      | Perturb and Observe                                               |
| **PLC**      | Programmable Logic Controller                                     |
| **PPO**      | Proximal Policy Optimization                                      |
| **PV**       | Photovoltaic                                                      |
| **PWM**      | Pulse Width Modulation                                            |
| **REST**     | Representational State Transfer                                   |
| **RL**       | Reinforcement Learning                                            |
| **RLS**      | Row-Level Security                                                |
| **RMSE**     | Root Mean Square Error                                            |
| **ROC-AUC**  | Receiver Operating Characteristic - Area Under Curve              |
| **RUL**      | Remaining Useful Life                                             |
| **SAMEMS**   | Smart AI-Driven Microgrid Energy Management and Monitoring System |
| **SAR**      | Successive Approximation Register                                 |
| **SCADA**    | Supervisory Control and Data Acquisition                          |
| **SDG**      | Sustainable Development Goal                                      |
| **SEI**      | Solid Electrolyte Interphase                                      |
| **SoC**      | State of Charge                                                   |
| **SoH**      | State of Health                                                   |
| **SPDT**     | Single Pole Double Throw                                          |
| **SPICE**    | Simulation Program with Integrated Circuit Emphasis               |
| **SSR**      | Server-Side Rendering                                             |
| **ToU**      | Time-of-Use                                                       |
| **UART**     | Universal Asynchronous Receiver-Transmitter                       |
| **V2G**      | Vehicle-to-Grid                                                   |
| **V2H**      | Vehicle-to-Home                                                   |
| **WAL**      | Write-Ahead Logging                                               |
| **WAPE**     | Weighted Absolute Percentage Error                                |
| **Wi-Fi**    | Wireless Fidelity                                                 |

---

# LIST OF SYMBOLS

| SYMBOL                                    | MEANING                                                                     |
| :---------------------------------------- | :-------------------------------------------------------------------------- |
| $P_{\text{solar}}$ / $P_{\text{pv}}$      | Solar Photovoltaic Generation Power ($\text{W}$)                            |
| $P_{\text{load}}$                         | Total Microgrid Load Demand ($\text{W}$)                                    |
| $P_{\text{batt}}$                         | Battery Storage Active Power ($\text{W}$)                                   |
| $P_{\text{grid}}$                         | Utility Grid Exchange Power ($\text{W}$)                                    |
| $\text{SoC}(t)$                           | Battery State of Charge at time step $t$ ($\%$)                             |
| $\text{SoH}(t)$                           | Battery State of Health at time step $t$ ($\%$)                             |
| $C_{\text{nom}}$ / $Q_{\text{nom}}$       | Nominal Battery Storage Capacity ($\text{Ah}$)                              |
| $R_{\text{int}}$ / $\text{ESR}$           | Battery Equivalent Series Resistance ($\text{m}\Omega$)                     |
| $V_{\text{bus}}$                          | DC Microgrid Common Bus Voltage ($\text{V}$)                                |
| $I_{\text{bus}}$                          | DC Microgrid Common Bus Current ($\text{A}$)                                |
| $T_{\text{batt}}$                         | Battery Cell Operating Temperature ($^\circ\text{C}$)                       |
| $T_{\text{amb}}$                          | Ambient Environment Temperature ($^\circ\text{C}$)                          |
| $G(t)$                                    | Solar Global Horizontal Irradiance ($\text{W/m}^2$)                         |
| $C_{\text{tariff}}(t)$ / $C_{\text{ToU}}$ | Time-of-Use Electricity Tariff Rate ($\text{INR/kWh}$ or $\$ / \text{kWh}$) |
| $\eta_{\text{chg}}, \eta_{\text{dis}}$    | Battery Charging and Discharging Efficiency Coefficients ($\%$)             |
| $\gamma$                                  | Reinforcement Learning Discount Factor                                      |
| $\theta$                                  | Neural Network Policy Parameter Vector in PPO                               |
| $L^{\text{CLIP}}(\theta)$                 | PPO Clipped Surrogate Objective Function                                    |
| $\epsilon$                                | PPO Policy Clipping Epsilon Parameter ($\epsilon = 0.20$)                   |
| $V(s)$                                    | State-Value Function Estimate                                               |
| $\hat{A}_t$                               | Generalized Advantage Estimator at time step $t$                            |
| $R^2$                                     | Coefficient of Determination (Regression Goodness of Fit)                   |
| $\text{MAE}$                              | Mean Absolute Error ($\text{W} / \% / \text{m}\Omega$)                      |
| $\text{RMSE}$                             | Root Mean Squared Error                                                     |
| $\text{WAPE}$                             | Weighted Absolute Percentage Error ($\%$)                                   |
| $d_h$                                     | Hidden Layer Dimensionality ($d_h = 64$)                                    |

---
