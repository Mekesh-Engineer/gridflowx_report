# CHAPTER 5: HARDWARE IMPLEMENTATION

## 5.1 Hardware Components and Specifications

The GridFlowX physical testbed is constructed using high-reliability, accessible electronic components designed to demonstrate real-time sensing, edge computing, electrical protection, and multi-source energy arbitration. The hardware components, specifications, and primary functions are summarized in Table 5.1.

**Table 5.1: Hardware Bill of Materials (BOM) and Component Specifications**

| S.No. | Component                         | Specification                                             | Function / Application                                                                                                               | Qty. |
| :---: | :-------------------------------- | :-------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------- | :--: |
|   1   | **ESP32-WROOM-32E**               | Dual-core, 240 MHz, 3.3 V, Wi-Fi                          | Master Edge Controller; executes FreeRTOS networking, local web server, safety supervisor, and telemetry bridge                      |  1   |
|   2   | **Arduino Mega 2560 R3**          | ATmega2560, 16 MHz, 5 V, 54 Digital I/O, 16 Analog Inputs | Slave Acquisition Controller; performs multi-channel analog sensor sampling, digital filtering, and direct optocoupled relay driving |  1   |
|   3   | **UART Interface**                | 115200 bps, 3.3 V ↔ 5 V level shifted                     | Bi-directional inter-MCU serial communication link with CRC packet validation                                                        |  1   |
|   4   | **6-Channel Relay Module**        | 5 V coil, 10 A contact rating                             | Switching and electrical isolation of Solar, Battery, Grid, and three-tier prioritized loads                                         |  1   |
|   5   | **Current Sensor Module**         | ACS712ELCTR-05B, Hall-effect, ±5 A, 185 mV/A              | Branch current measurement for Solar PV ($I_{pv}$), Battery ($I_{batt}$), Grid ($I_{grid}$), and Load ($I_{load}$)                   |  4   |
|   6   | **DS18B20**                       | 1-Wire, −55 °C to +125 °C                                 | High-precision thermal monitoring for battery pack surface and power electronics heatsink                                            |  2   |
|   7   | **Voltage Sensor Module**         | Precision 5:1 resistive divider (30 kΩ / 7.5 kΩ, 1%)      | 5:1 step-down voltage measurement for PV panel, Battery, Grid, and Common DC Bus                                                     |  4   |
|   8   | **20 W Monocrystalline PV Panel** | 18 V, 1.11 A                                              | Primary renewable DC generation source                                                                                               |  1   |
|   9   | **12 V Li-ion Battery**           | 12 V nominal, 6–10 Ah                                     | Decentralized Battery Energy Storage System (BESS)                                                                                   |  1   |
|  10   | **10 A MPPT Charge Controller**   | 12 V system, 10 A                                         | Maximum Power Point Tracking and multi-stage battery charge management                                                               |  1   |
|  11   | **230 VAC–12 VAC Transformer**    | 30–50 VA, isolated                                        | Step-down isolation transformer emulating the AC utility grid feed                                                                   |  1   |
|  12   | **W10 Bridge Rectifier**          | 2 A, 1000 V PIV                                           | Full-wave rectification converting secondary AC to DC for utility intertie simulation                                                |  1   |
|  13   | **LM2596 Buck Converter**         | 12 V → 5 V, up to 3 A                                     | High-efficiency step-down buck regulation supplying the 5V logic and sensor rail                                                     |  1   |
|  14   | **AMS1117-3.3 Regulator**         | 5 V → 3.3 V                                               | Low-dropout linear voltage regulator dedicated to the 3.3V ESP32 rail                                                                |  1   |
|  15   | **16×2 LCD + PCF8574**            | 5 V, I²C interface                                        | Real-time on-testbed alphanumeric telemetry, system status, and alert display                                                        |  1   |

---

## 5.2 Hardware Component Description

### 5.2.1 ESP32-WROOM-32E Module

The ESP32-WROOM-32E is a high-performance, low-power master microcontroller module based on the 32-bit Tensilica Xtensa dual-core LX6 microprocessor operating at a clock frequency of up to 240 MHz (yielding computational throughput up to 600 DMIPS). The module integrates 520 KB of internal SRAM, 4 MB of external SPI flash memory, and an onboard 2.4 GHz IEEE 802.11 b/g/n Wi-Fi and Bluetooth v4.2 BR/EDR/BLE wireless transceiver, operating at a regulated 3.3 V DC supply with a current draw of 80 mA typical (up to 240 mA during active Wi-Fi transmission). Operating under the FreeRTOS real-time operating system, its execution is strictly partitioned across both cores: Core 0 is assigned to asynchronous network stack handling, JSON telemetry serialization, and hosting the inline HTTP local dashboard web server, while Core 1 executes deterministic UART telemetry reception, CRC-8-CCITT checksum validation, and local Safety Envelope state supervision at 10 Hz. In GridFlowX, this single deployed unit serves as the master edge gateway and cyber-physical communication bridge, synchronizing real-time microgrid metrics with the cloud backend and supervisory client interfaces.

![Figure 5.2 ESP32-WROOM-32E Master Controller](../image/hardware/hardware.png)  
_Figure 5.2: ESP32-WROOM-32E Master Controller_

---

### 5.2.2 Arduino Uno Board

The Arduino Mega 2560 R3 is an embedded development platform powered by the 8-bit Microchip ATmega2560 AVR RISC microcontroller running at a 16 MHz clock frequency with an operating voltage of 5.0 V DC. It features 54 digital input/output pins (including 15 hardware PWM output channels), 16 analog input channels coupled to an internal 10-bit Successive Approximation Register (SAR) ADC (0–5 V measurement span), 4 independent hardware USART serial transceivers (UART0 to UART3), 256 KB of flash memory, 8 KB of SRAM, and 4 KB of EEPROM. Within the GridFlowX testbed, this single deployed unit acts as the dedicated real-time sensory data acquisition and actuation slave co-processor. It samples all 8 analog current and voltage transducer channels at 1 kHz using a 16-point moving-average digital filter for 50 Hz noise suppression, polls 1-Wire digital temperature probes on Pin 4, serializes 38-byte binary telemetry frames with CRC-8 checksums for UART transmission, directly drives the 6-channel optocoupled relay module via active-LOW signals on pins D22–D27 for contactor control, and enforces sub-10 ms deterministic hardware trip interrupts.

![Figure 5.3 Arduino Mega 2560 R3 Slave Controller](../image/hardware/hardware.png)  
_Figure 5.3: Arduino Mega 2560 R3 Slave Controller_

---

#### UART Logic Level Shifter Interface

The UART Interface is implemented using a 4-channel bidirectional MOSFET-based logic level converter circuit based on an array of high-speed BSS138 N-channel MOSFETs with integrated 10 kΩ pull-up resistors on all low-voltage and high-voltage signal lines. It establishes safe, high-speed voltage translation between the 3.3 V DC low-voltage logic domain ($V_{CCA}$) of the ESP32-WROOM-32E and the 5.0 V DC high-voltage logic domain ($V_{CCB}$) of the Arduino Mega 2560, supporting data transfer rates at an operational baud rate of 115,200 bps (with throughput headroom up to 2 Mbps). This single deployed level-shifting interface bridges Arduino Mega `TX1 (Pin 18)` to ESP32 `RX2 (GPIO 16)` and ESP32 `TX2 (GPIO 17)` to Arduino Mega `RX1 (Pin 19)`, preventing overvoltage damage to the 3.3 V ESP32 input pins and eliminating logic threshold errors during continuous 10 Hz telemetry streaming and actuation command exchanges.

![Figure 5.4 Bidirectional UART Logic Level Shifter Interface](../image/hardware/hardware.png)  
_Figure 5.4: Bidirectional UART Logic Level Shifter Interface_

---

### 5.2.4 Two-Channel Relay Module

The 6-Channel Relay Module is an electromechanical contactor board comprising 6 independent Single Pole Double Throw (SPDT) relays equipped with 5.0 V DC coils (~70 mA current consumption per energized channel), heavy-duty contacts rated for 10 A @ 250 V AC / 10 A @ 30 V DC, integrated EL817 optocouplers offering $5.0\text{ kV}_{\text{RMS}}$ galvanic isolation, and flyback freewheeling protection diodes. Triggered via active-LOW logic signals directly from the Arduino Mega 2560 GPIO pins (D22–D27), this single deployed unit executes physical circuit switching and dynamic power arbitration across three energy sources and three prioritized load tiers.

**Table 5.2: 6-Channel Relay Module Assignment Matrix and Protection Thresholds**

| Relay Channel | Arduino Pin | Controlled Asset                        | Normal State | Trip Condition & Safety Invariant                                                       |
| :-----------: | :---------: | :-------------------------------------- | :----------: | :-------------------------------------------------------------------------------------- |
|  **Relay 1**  |    `D22`    | Solar PV Array Contactor ($S_1$)        |    CLOSED    | Open if $I_{pv} < -0.2\text{ A}$ (reverse current) or $V_{pv} > 24.0\text{ V}$          |
|  **Relay 2**  |    `D23`    | Li-ion Battery Contactor ($S_2$)        |    CLOSED    | Open if $T_{\text{batt}} > 50^\circ\text{C}$ (thermal runaway) or $\text{SoC} \le 20\%$ |
|  **Relay 3**  |    `D24`    | AC Grid Intertie Contactor ($S_3$)      |    CLOSED    | Open if $V_{\text{grid}} < 180\text{ V}$ (anti-islanding blackout isolation)            |
|  **Relay 4**  |    `D25`    | Tier 1 Critical Load ($L_1$, 50 Ω)      |  **CLOSED**  | **PERMANENTLY CLOSED (Hardcoded Invariant: Never Shed)**                                |
|  **Relay 5**  |    `D26`    | Tier 2 High-Priority Load ($L_2$, 25 Ω) |    CLOSED    | Shed if severe deficit ($\text{SoC} < 25\%$ with grid offline)                          |
|  **Relay 6**  |    `D27`    | Tier 3 Sheddable Load ($L_3$, 12/6 Ω)   |    CLOSED    | Dynamically shed during peak ToU tariffs or solar deficits                              |

![Figure 5.5 6-Channel Optocoupled 5V Relay Module](../image/hardware/hardware.png)  
_Figure 5.5: 6-Channel Optocoupled 5V Relay Module_

---

### 5.2.5 Current Sensor Module

The Current Sensor Module is based on the Allegro MicroSystems ACS712ELCTR-05B fully integrated, linear Hall-effect current sensor IC. The device features $2.1\text{ kV}_{\text{RMS}}$ galvanic isolation, an internal low-resistance copper conduction path ($1.2\text{ m}\Omega$), and an internal low-noise BiCMOS amplifier. Operating from a regulated 5.0 V DC supply rail ($V_{CC} = 5.0\text{ V}$), it measures bidirectional DC and AC currents across a $\pm 5.0\text{ A}$ full-scale range with a nominal sensitivity of $S_I = 185\text{ mV/A}$, an 80 kHz internal analog bandwidth, and a zero-current quiescent output voltage centered at $V_{\text{zero}} = 2.500\text{ V}$ ($V_{CC} / 2$).

The output voltage delivered by the sensor module to the analog acquisition stage follows the linear relationship:

$$V_{\text{out}} = V_{\text{zero}} + (S_I \times I_{\text{meas}}) = 2.500\text{ V} + (0.185\text{ V/A} \times I_{\text{meas}})$$

To recover calibrated current readings from the digitized ADC voltage $\bar{V}_{\text{adc}}$, the slave microcontroller executes:

$$I_{\text{meas}} = \frac{\left(\frac{\bar{V}_{\text{adc}} \times 5.0\text{ V}}{1024}\right) - V_{\text{zero}}}{S_I}$$

Four independent current sensor modules are deployed across the physical microgrid and interfaced directly to dedicated analog input pins of the Arduino Mega 2560:

- **$I_{pv}$ (Pin `A1`):** Monitors output current generated by the Solar PV array ($0.0\text{--}5.0\text{ A DC}$).
- **$I_{batt}$ (Pin `A3`):** Captures bidirectional battery current, measuring continuous charging current (negative polarity) and discharging current (positive polarity) across $\pm 5.0\text{ A DC}$.
- **$I_{grid}$ (Pin `A5`):** Measures rectified utility grid injection current ($0.0\text{--}5.0\text{ A DC}$).
- **$I_{load}$ (Pin `A7`):** Tracks total active DC load consumption across the 3-tier prioritized load bank ($0.0\text{--}5.0\text{ A DC}$).

![Figure 5.6 Current Sensor Module](../image/hardware/hardware.png)  
_Figure 5.6: Current Sensor Module (ACS712 Hall-Effect Sensor)_

---

### 5.2.6 DS18B20 Temperature Sensor

The Maxim Integrated DS18B20 is a waterproof, stainless-steel encapsulated digital temperature sensor offering user-programmable 9-bit to 12-bit resolution ($0.0625^\circ\text{C}$ temperature steps) with a calibrated accuracy of $\pm 0.5^\circ\text{C}$ over the critical operating range of −10 °C to +85 °C (full measurement span of −55 °C to +125 °C) and a 750 ms maximum 12-bit conversion time. Operating from a 3.0 V to 5.5 V DC supply, the sensor communicates over a single digital data line using the Dallas Semiconductor 1-Wire protocol with a single $4.7\text{ k}\Omega$ pull-up resistor. Two units are deployed in the GridFlowX testbed: a battery surface probe ($T_{batt}$) clamped to the Li-ion battery pack for thermal runaway prevention and charging cutoff at $T_{batt} > 50^\circ\text{C}$, and an ambient/heatsink probe ($T_{amb}$) measuring environmental and power electronics thermal states for PV temperature compensation.

![Figure 5.7 DS18B20 1-Wire Temperature Sensor Probe](../image/hardware/hardware.png)  
_Figure 5.7: DS18B20 1-Wire Temperature Sensor Probe_

---

### 5.2.7 Voltage Sensor Module

The Voltage Sensor Module comprises four precision 5:1 step-down resistive voltage divider networks engineered with high-stability, low-temperature-coefficient $1\%$ metal-film resistors ($R_1 = 30.0\text{ k}\Omega \pm 1\%$, $R_2 = 7.5\text{ k}\Omega \pm 1\%$). The circuit provides a nominal attenuation ratio of $K_v = 0.20$ ($1/5$), defined by:

$$K_v = \frac{R_2}{R_1 + R_2} = \frac{7.5\text{ k}\Omega}{30.0\text{ k}\Omega + 7.5\text{ k}\Omega} = \frac{7.5}{37.5} = 0.20$$

with an equivalent Thevenin output impedance of $R_{th} = (R_1 \parallel R_2) = 6.0\text{ k}\Omega$. Parallel $100\text{ nF}$ ceramic decoupling capacitors are placed across $R_2$ on each channel to provide first-order low-pass analog filtering ($f_c \approx 265\text{ Hz}$), rejecting high-frequency switching transients and 50 Hz line ripple prior to ADC sampling.

The module linearly scales microgrid voltages up to $25.0\text{ V DC}$ down into the $0.0\text{--}5.0\text{ V DC}$ input range of the Arduino Mega 2560 10-bit SAR ADC. The measured physical voltage is reconstructed in firmware as:

$$V_{\text{meas}} = \left(\frac{\bar{V}_{\text{adc}} \times 5.0\text{ V}}{1024}\right) \times \left(\frac{R_1 + R_2}{R_2}\right) + V_{\text{offset}} = \left(\frac{\bar{V}_{\text{adc}} \times 5.0\text{ V}}{1024}\right) \times 5.0 + V_{\text{offset}}$$

Four dedicated voltage sensing channels are interfaced to analog input pins (`A0`, `A2`, `A4`, and `A6`):

- **$V_{pv}$ (Pin `A0`):** Solar PV array terminal voltage ($0.0\text{--}25.0\text{ V DC}$, nominal $18.0\text{ V}$, $V_{oc} = 21.6\text{ V}$).
- **$V_{batt}$ (Pin `A2`):** Li-ion battery pack terminal voltage ($9.0\text{--}14.5\text{ V DC}$, nominal $12.0\text{ V}$, peak $12.6\text{ V}$).
- **$V_{grid}$ (Pin `A4`):** Rectified utility grid voltage ($0.0\text{--}25.0\text{ V DC}$, derived from the 230 VAC–12 VAC step-down transformer and W10 full-wave bridge rectifier).
- **$V_{bus}$ (Pin `A6`):** Common DC microgrid distribution bus voltage ($0.0\text{--}25.0\text{ V DC}$, nominal $12.0\text{ V DC}$).

![Figure 5.8 Voltage Sensor Module](../image/hardware/hardware.png)  
_Figure 5.8: Voltage Sensor Module (5:1 Precision Resistive Divider Network)_

---

### 5.2.8 10 W Polycrystalline PV Panel

The 20 W Monocrystalline Photovoltaic Panel is a high-efficiency solar power generator constructed with high-transmittance tempered glass, anti-reflective surface treatment, and a rugged anodized aluminum frame designed for durable outdoor and benchtop operation. It delivers a maximum rated power output of $P_{max} = 20\text{ W}$, an optimum operating voltage of $V_{mp} = 18.0\text{ V DC}$, an optimum operating current of $I_{mp} = 1.11\text{ A}$, an open-circuit voltage of $V_{oc} = 21.6\text{ V DC}$, and a short-circuit current of $I_{sc} = 1.25\text{ A}$. Within the GridFlowX platform, this single deployed PV panel serves as the primary renewable energy source, delivering variable DC generation to the MPPT charge controller for simultaneous battery charging and active load feeding under varying environmental irradiance profiles.

![Figure 5.9 20 W Monocrystalline PV Panel](../image/hardware/hardware.png)  
_Figure 5.9: 20 W Monocrystalline PV Panel_

---

### 5.2.9 12 V Lithium-Ion Battery

The 12 V Lithium-ion Battery Pack is a rechargeable electrochemical energy storage system arranged in a 3S cylindrical 18650 cell topology ($3\text{S}2\text{P}/3\text{S}3\text{P}$ configuration, 4.2 V/cell peak, nominal voltage 12.0 V DC within an operating voltage envelope of 9.6 V to 12.6 V) with a nominal capacity of 6.0 Ah to 10.0 Ah (providing 72 Wh to 120 Wh usable energy storage). The pack integrates a dedicated hardware Battery Management System (BMS) offering internal cell balancing, overcharge cutoff at 12.6 V, under-discharge cutoff at 9.0 V, and short-circuit protection. This single deployed battery unit functions as the decentralized Battery Energy Storage System (BESS) for GridFlowX, buffering intermittent solar photovoltaic generation, performing peak tariff shaving, and stabilizing the common DC microgrid bus during utility grid outage events.

![Figure 5.10 12 V Lithium-ion Battery Pack](../image/hardware/hardware.png)  
_Figure 5.10: 12 V Lithium-ion Battery Pack_

---

### 5.2.10 Lithium Battery Charger and BMS

The 10 A MPPT Solar Charge Controller is a high-efficiency DC-DC tracking power converter with auto-sensing 12.0 V DC operation, a continuous charging current rating of 10.0 A, a maximum allowable PV input voltage of 50.0 V DC, and a peak tracking efficiency of $\ge 98.6\%$. The unit executes a high-speed Perturb & Observe (P&O) maximum power point tracking algorithm paired with an intelligent 3-stage Constant Current / Constant Voltage (CC-CV) charging profile (bulk, absorption, and float). Deployed as the dedicated solar interface, this single controller continuously matches PV array impedance to extract peak solar yield under dynamic irradiance while regulating charging current delivered to the 12 V Li-ion battery pack to prevent overcharging, thermal stress, and accelerated capacity fade.

![Figure 5.11 10 A MPPT Solar Charge Controller](../image/hardware/hardware.png)  
_Figure 5.11: 10 A MPPT Solar Charge Controller_

---

### 5.2.11 230 V AC–12 V AC Transformer

The 230 VAC–12 VAC Step-Down Transformer is a laminated silicon steel shell-type isolation transformer designed to safely step down standard 230 V single-phase 50 Hz AC utility mains power to a low-voltage 12.0 V AC RMS secondary output. Rated for a continuous power capacity of 30 VA to 50 VA with a primary-to-secondary dielectric galvanic isolation rating of $2.5\text{ kV}$ AC, this single deployed transformer safely emulates the external AC utility grid in an educational laboratory testbed, feeding low-voltage AC power to the bridge rectifier for controlled grid intertie DC power injection.

![Figure 5.12 230 VAC to 12 VAC Step-Down Isolation Transformer](../image/hardware/hardware.png)  
_Figure 5.12: 230 VAC to 12 VAC Step-Down Isolation Transformer_

---

### 5.2.12 W10 Bridge Rectifier

The W10 Bridge Rectifier is a single-phase full-wave silicon bridge rectifier packaged in a compact, four-lead round epoxy-encapsulated WOB housing featuring high forward surge current capability. It provides a Peak Inverse Voltage ($V_{RRM}$) rating of 1000 V, a maximum average forward rectified current rating of $I_F = 2.0\text{ A}$ DC at $T_A = 50^\circ\text{C}$, a peak single half-sine surge current of $I_{FSM} = 50\text{ A}$ (8.3 ms duration), and a maximum forward voltage drop of $V_F \le 1.1\text{ V}$ per diode element. In GridFlowX, this single deployed rectifier converts the 12.0 V AC secondary transformer output into pulsating DC, which is smoothed by a parallel $1000\ \mu\text{F} / 25\text{V}$ electrolytic reservoir capacitor to create a stable DC source emulating utility grid power import to the microgrid bus.

![Figure 5.13 W10 Silicon Bridge Rectifier Module](../image/hardware/hardware.png)  
_Figure 5.13: W10 Silicon Bridge Rectifier Module_

---

### 5.2.13 Bassoon BBDC124 55 W DC–AC Converter

The LM2596 Buck Converter is a monolithic step-down DC-DC switching regulator module built around a high-efficiency switching IC operating at a fixed internal frequency of 150 kHz with a peak conversion efficiency of up to 92%, built-in thermal shutdown, and cycle-by-cycle current limiting. The module accepts an input voltage range of 4.5 V to 40.0 V DC and delivers a regulated 5.0 V DC output (adjustable from 1.23 V to 37.0 V via a multi-turn precision trimmer potentiometer) with a continuous load current capability of 2.0 A (up to 3.0 A with auxiliary heatsinking). In the physical setup, this single converter steps down the common 12 V DC microgrid bus to provide a stable, high-current 5.0 V DC power rail that powers the Arduino Mega 2560, the four ACS712 current sensors, the 6-channel relay module coils, the DS18B20 temperature probes, and the 16×2 LCD screen.

![Figure 5.14 LM2596 DC-DC Step-Down Buck Converter Module](../image/hardware/hardware.png)  
_Figure 5.14: LM2596 DC-DC Step-Down Buck Converter Module_

---

#### AMS1117-3.3 Linear Voltage Regulator

The AMS1117-3.3 is a low-dropout (LDO) positive linear voltage regulator IC packaged in a surface-mount SOT-223 breakout designed to supply up to 1.0 A of continuous output current with a tight fixed output voltage tolerance of 3.3 V DC $\pm 1\%$, a low typical dropout voltage of 1.1 V at 800 mA load, low quiescent current, and integrated internal thermal overload and short-circuit current limiting. Powered from the regulated 5.0 V DC logic rail established by the LM2596 buck converter, this single deployed regulator delivers a dedicated, ultra-clean, low-noise 3.3 V DC supply for the ESP32-WROOM-32E Wi-Fi master microcontroller and the low-voltage side of the bidirectional UART logic level shifter.

![Figure 5.15 AMS1117-3.3 Linear Voltage Regulator](../image/hardware/hardware.png)  
_Figure 5.15: AMS1117-3.3 Linear Voltage Regulator_

---

### 5.2.15 16 × 2 LCD with I²C Interface

The 16×2 Character LCD is an alphanumeric visual display module (HD44780 controller compatible, 16 characters × 2 lines) integrated with an onboard PCF8574 8-bit I/O expander backpack operating on 5.0 V DC, which enables 2-wire Inter-Integrated Circuit (I²C) communication over standard mode (100 kHz bus speed, default I²C address `0x27`). The board incorporates a contrast adjustment trimming potentiometer and a software-controllable high-contrast LED backlight. Interfaced directly with the Arduino Mega 2560 over `SDA (Pin 20)` and `SCL (Pin 21)`, this single deployed display provides instantaneous on-testbed visual telemetry without external computer dependency, continuously cycling diagnostic pages to present live DC bus voltages, net power flow balances, battery state-of-charge, active relay actuation bitmasks, and hardware alarm trip codes.

![Figure 5.16 16×2 Character LCD with PCF8574 I²C Module](../image/hardware/hardware.png)  
_Figure 5.16: 16×2 Character LCD with PCF8574 I²C Module_

---

## 5.4 Hardware Implementation Summary

Figure 5.1 displays the complete hardware circuit schematic, illustrating the physical and electrical interconnections among the power sources, current/voltage transducers, master-slave microcontrollers, 6-channel relay module, and power regulators.

![Figure 5.1 Hardware Components Interfacing and Edge Control Wiring Layout](../image/hardware/hardware.png)  
_Figure 5.1: Hardware Components Interfacing and Edge Control Wiring Layout_

### Circuit Interfacing and Power Routing Specifications:

1. **Power Rail Distribution Architecture:**
   - **$12\text{ V}$ Common DC Bus:** Directly interconnects the tri-source relays (Solar MPPT output, Battery storage line, Rectified utility grid intertie) to the 3-tier dynamic load resistor bank.
   - **$5\text{ V}$ Regulated Logic Bus:** Driven by the LM2596 step-down switching buck converter ($12\text{ V} \to 5\text{ V}, 3\text{ A}$), supplying the Arduino Mega 2560, the four ACS712 current sensors, the 6-channel relay module coils, the DS18B20 temperature probes, and the 16×2 LCD.
   - **$3.3\text{ V}$ Dedicated MCU Bus:** Driven by the AMS1117-3.3 linear regulator ($5\text{ V} \to 3.3\text{ V}$), delivering clean, low-noise power for the ESP32-WROOM-32E Wi-Fi master controller and level shifter low-voltage rail.
2. **Single-Point Star Grounding Topology:** A central copper star-ground busbar connects power return grounds (high-current switching paths) and analog signal grounds at a single node, completely eliminating ground loop circulating currents and ADC offset errors.
3. **Bi-Directional Inter-MCU Serial Connection:** Level-shifted UART lines bridge Arduino Mega `TX1 (Pin 18)` to ESP32 `RX2 (GPIO 16)` and ESP32 `TX2 (GPIO 17)` to Arduino Mega `RX1 (Pin 19)` through BSS138 MOSFET translators, guaranteeing reliable 115,200 baud communication without logic threshold errors.
4. **Autonomous Hardware Workflow:** The Arduino Mega continuously executes 1 kHz multi-channel analog sampling and 16-point digital filtering, transmitting 38-byte binary telemetry frames to the ESP32 every 100 ms. Concurrently, the Arduino Mega receives safe relay actuation bitmasks and directly switches the optocoupled contactors (Pins D22–D27), guaranteeing sub-10 ms failsafe trip response.

---
