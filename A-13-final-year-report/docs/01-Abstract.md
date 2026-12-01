# ABSTRACT

### SMART AI-DRIVEN MICROGRID ENERGY MANAGEMENT AND MONITORING SYSTEM

**A PROJECT REPORT**

Submitted by:  
**HARISH G (23EER026)** · **MEKESHKUMAR M (23EER052)** · **PADMESH S (23EEL130)**

---

# ABSTRACT

The rapid integration of distributed renewable energy sources, variable consumer load demands, and dynamic Time-of-Use (ToU) electricity tariffs presents significant operational challenges for modern low-voltage microgrids. This project, titled “Smart AI-Driven Microgrid Energy Management and Monitoring System,” focuses on developing an autonomous cyber-physical energy management platform for intelligent power-flow optimization, battery health protection, fault detection, and real-time supervisory monitoring. The proposed system employs a dual-microcontroller edge architecture comprising an Arduino Mega 2560 for multi-channel acquisition of voltage, current, and temperature measurements, and an ESP32 master controller for telemetry processing, wireless communication, local supervision, and failsafe execution.
The software layer incorporates a multi-agent artificial intelligence framework consisting of Long Short-Term Memory (LSTM) models for multi-step solar generation and load-demand forecasting, a multi-task learning model for battery State of Health (SoH) and degradation estimation, an anomaly-detection and fault-diagnosis ensemble, and a Proximal Policy Optimization (PPO) reinforcement-learning agent for energy dispatch optimization. A deterministic safety envelope operates independently of AI decisions and enforces predefined operating constraints to prevent battery overcharge, deep discharge, thermal overstress, unsafe grid conditions, and unnecessary critical-load shedding.
The platform further integrates a FastAPI backend, PostgreSQL-based telemetry storage, WebSocket communication, and a responsive Next.js web dashboard for real-time visualization, system diagnostics, AI analytics, and supervisory control. MATLAB/Simulink-based digital-twin simulation and hardware-level validation are used to evaluate system performance under varying generation, load, and operating conditions. The modular architecture enables independent development and deployment of forecasting, diagnostics, and energy-management functions while maintaining deterministic protection at the edge. By combining edge computing, multi-agent AI, deterministic safety control, digital-twin validation, and cloud-enabled monitoring, the proposed system provides a scalable and cost-effective approach to decentralized microgrid energy management. The architecture establishes a foundation for future integration of hardware-in-the-loop operation, embedded TinyML inference, electric-vehicle integration, and advanced battery diagnostics."

---
