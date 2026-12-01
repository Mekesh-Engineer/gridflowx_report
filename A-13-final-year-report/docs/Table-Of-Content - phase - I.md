|   CHAPTER NO.   | TITLE                                                       | PAGE NO. |
| :-------------: | ----------------------------------------------------------- | :------: |
|                 | **ABSTRACT**                                                |    V     |
|                 | **LIST OF FIGURES**                                         |    VI    |
|                 | **LIST OF TABLES**                                          |   VIII   |
|                 | **LIST OF ABBREVIATIONS**                                   |    IX    |
|      **1**      | **INTRODUCTION**                                            |  **1**   |
|                 | 1.1 Origin of Project                                       |    1     |
|                 | 1.2 Existing Practices and Technologies                     |    2     |
|                 | 1.3 Problem Statement                                       |    2     |
|                 | 1.4 Summary of Introduction                                 |    3     |
|      **2**      | **LITERATURE REVIEW**                                       |  **5**   |
|                 | 2.1 SURVEY OF MICROGRID ENERGY MANAGEMENT SYSTEM            |    5     |
|                 | 2.4 Summary of Literature Review                            |    7     |
|                 | **3 PROPOSED METHODOLOGY**                                  |  **9**   |
| --------------- | ----------------------------------------------------------- | -------- |
|                 | 3.1 Objectives of the Proposed System                       |    9     |
|                 | 3.2 System Block Diagram                                    |    10    |
|                 | 3.3 Circuit Diagram                                         |    11    |
|                 | 3.4 Agentic AI-Driven Energy Management System              |    13    |
|                 | 3.4.1 Agentic AI Architecture and Orchestration             |    13    |
|                 | 3.4.2 Solar Power Forecasting Agent                         |    14    |
|                 | 3.4.3 Load Forecasting Agent                                |    14    |
|                 | 3.4.4 Battery Health Monitoring Agent                       |    15    |
|                 | 3.4.5 Fault Detection and Diagnosis Agent                   |    15    |
|                 | 3.4.6 Energy Management and Decision Agent                  |    16    |
|                 | 3.4.7 AI Inference and Decision Services                    |    17    |
|                 | 3.5 IoT-Integrated Web Application                          |    18    |
|                 | 3.5.1 Web and Cloud Architecture                            |    18    |
|                 | 3.5.2 IoT Data and Cloud Integration                        |    19    |
|                 | 3.5.3 Backend and Real-Time Services                        |    20    |
|                 | 3.5.4 AI Analytics and Visualization                        |    21    |
|                 | 3.5.5 Supervisory Control and User Interaction              |    22    |
|                 | 3.5.6 Local Interface and Communication                     |    23    |
|                 | 3.6 System Integration and Communication                    |    24    |
|                 | 3.7 Summary of Proposed Methodology                         |    25    |
|      **4**      | **MODELLING AND SIMULATION**                                |  **24**  |
|                 | 4.1 Simulation Environment and Parameters                   |    24    |
|                 | 4.2 Solar PV and MPPT Model                                 |    26    |
|                 | 4.2.1 PV Array Mathematical Model                           |    26    |
|                 | 4.2.2 Irradiance Modelling and MPPT Control                 |    27    |
|                 | 4.3 Battery Energy Storage System Model                     |    28    |
|                 | 4.3.1 Battery Equivalent Circuit and SOC Estimation         |    28    |
|                 | 4.3.2 Battery Thermal and Degradation Analysis              |    29    |
|                 | 4.4 Grid Interface and DC Bus Model                         |    30    |
|                 | 4.4.1 Grid Interface, Rectifier and DC Bus                  |    30    |
|                 | 4.4.2 Sensor Conditioning and ADC Model                     |    31    |
|                 | 4.5 Load Prioritization and Supervisory Control             |    32    |
|                 | 4.5.1 Multi-Tier Dynamic Load Model                         |    32    |
|                 | 4.5.2 Stateflow Control and Load Shedding                   |    33    |
|                 | 4.6 Summary of Modelling and Simulation                     |    35    |
|      **5**      | **HARDWARE IMPLEMENTATION**                                 |  **37**  |
|                 | 5.1 Hardware Components and Specifications                  |    37    |
|                 | 5.2 Hardware Component Description                          |    38    |
|                 | 5.2.1 ESP32-WROOM-32E Module                                |    38    |
|                 | 5.2.2 Arduino Uno Board                                     |    39    |
|                 | 5.2.4 Two-Channel Relay Module                              |    40    |
|                 | 5.2.5 Current Sensor Module                                 |    41    |
|                 | 5.2.6 DS18B20 Temperature Sensor                            |    42    |
|                 | 5.2.7 Voltage Sensor Module                                 |    42    |
|                 | 5.2.8 10 W Polycrystalline PV Panel                         |    43    |
|                 | 5.2.9 12 V Lithium-Ion Battery                              |    43    |
|                 | 5.2.10 Lithium Battery Charger and BMS                      |    44    |
|                 | 5.2.11 230 V AC–12 V AC Transformer                         |    44    |
|                 | 5.2.12 W10 Bridge Rectifier                                 |    45    |
|                 | 5.2.13 Bassoon BBDC124 55 W DC–AC Converter                 |    45    |
|                 | 5.2.15 16 × 2 LCD with I²C Interface                        |    46    |
|                 | 5.4 Summary of Modelling and Simulation                     |    47    |
|      **6**      | **SOFTWARE IMPLEMENTATION**                                 |  **49**  |
|                 | 6.1 Software Architecture and Technology Stack              |    49    |
|                 | 6.2 Embedded Firmware Development                           |    50    |
|                 | 6.2.1 Sensor Data Acquisition and Processing                |    50    |
|                 | 6.2.2 Electrical and Temperature Monitoring                 |    51    |
|                 | 6.2.3 Relay Control and Local Operation                     |    51    |
|                 | 6.2.4 UART Telemetry and Data Validation                    |    52    |
|                 | 6.3 Agentic AI Implementation                               |    53    |
|                 | 6.3.1 AI Agent Architecture and Orchestration               |    53    |
|                 | 6.3.2 Solar Forecasting Agent                               |    54    |
|                 | 6.3.3 Load Forecasting Agent                                |    54    |
|                 | 6.3.4 Battery Health Monitoring Agent                       |    55    |
|                 | 6.3.5 Fault Detection and Diagnosis Agent                   |    56    |
|                 | 6.3.6 Energy Management and Decision Agent                  |    57    |
|                 | 6.4 Backend and Cloud Implementation                        |    59    |
|                 | 6.4.1 FastAPI Backend and Data Ingestion                    |    59    |
|                 | 6.4.2 AI Inference and Decision Services                    |    60    |
|                 | 6.4.3 Database, Security and Real-Time Synchronization      |    60    |
|                 | 6.4.4 API Communication and Error Handling                  |    61    |
|                 | 6.5 Web Dashboard and Frontend                              |    62    |
|                 | 6.5.1 Real-Time Monitoring and Visualization                |    62    |
|                 | 6.5.2 AI Decisions and Diagnostics                          |    63    |
|                 | 6.5.3 Remote Control and User Interaction                   |    63    |
|                 | 6.5.4 ESP32 Local Web Interface and Fallback                |    64    |
|                 | 6.6 System Integration and Communication                    |    65    |
|                 | 6.7 Summary of SOFTWARE IMPLEMENTATION                      |    66    |
|      **7**      | **RESULTS AND DISCUSSION**                                  |  **67**  |
|                 | 7.1 Hardware Prototype                                      |    67    |
|                 | 7.2 Proteus Simulation Results                              |    69    |
|                 | 7.2.1 Circuit Results and Waveforms                         |    69    |
|                 | 7.2.2 Sensor and Relay Verification                         |    70    |
|                 | 7.3 MATLAB/Simulink Results                                 |    71    |
|                 | 7.3.1 PV, MPPT and Battery Performance                      |    71    |
|                 | 7.3.2 DC Bus, Load Response and Control Validation          |    73    |
|                 | 7.3.3 Battery SOC and Energy Balance                        |    74    |
|                 | 7.4 AI Model Evaluation                                     |    75    |
|                 | 7.4.1 Solar Forecasting Performance                         |    75    |
|                 | 7.4.2 Load Forecasting Performance                          |    76    |
|                 | 7.4.3 Battery Health Estimation Performance                 |    77    |
|                 | 7.4.4 Fault Detection Performance                           |    78    |
|                 | 7.4.5 Energy Optimization Performance                       |    79    |
|                 | 7.4.6 Agentic AI Integration Results                        |    80    |
|                 | 7.5 Web Application and Monitoring Results                  |    81    |
|                 | 7.5.1 Web Dashboard Interfaces                              |    81    |
|                 | 7.5.2 ESP32 Local Fallback Interface                        |    82    |
|                 | 7.5.3 Telemetry and Remote Control Verification             |    83    |
|                 | 7.6 System Performance and Limitations                      |    84    |
|                 | 7.7 Summary of RESULTS AND DISCUSSION                       |    85    |
|      **8**      | **CONCLUSION AND FUTURE SCOPE**                             |  **87**  |
|                 | 8.1 Conclusion                                              |    87    |
|                 | 8.2 System Limitations                                      |    88    |
|                 | 8.3 Future Scope                                            |    89    |
|                 | **REFERENCES**                                              |  **90**  |
|                 | **APPENDIX**                                                |  **93**  |
|                 | A.1 Embedded Firmware                                       |    93    |
|                 | A.2 AI Model Configuration                                  |    95    |
|                 | A.3 Backend API Implementation                              |    96    |
|                 | A.4 Database Schema                                         |    98    |
|                 | A.5 Web Application Configuration                           |    99    |
|                 | **PROJECT GOALS AND SDG MAPPING**                           | **100**  |
