# APPENDIX

This appendix provides representative source code excerpts, AI model configurations, backend API endpoints, database schemas, and configuration variables implemented in the **GridFlowX** platform.

---

## A.1 Embedded Firmware

### A.1.1 Arduino Mega 2560 Sensor Acquisition & Filtering (`atmega2560.ino`):

The following C++ routine executes 16x oversampling and moving-average digital filtering across all analog channels and serializes the data into a CRC-checked UART frame.

```cpp
#include <OneWire.h>
#include <DallasTemperature.h>

#define ONE_WIRE_BUS 2
OneWire oneWire(ONE_WIRE_BUS);
DallasTemperature sensors(&oneWire);

const int PIN_V_PV   = A0;
const int PIN_I_PV   = A1;
const int PIN_V_BAT  = A2;
const int PIN_I_BAT  = A3;
const int PIN_V_GRID = A4;
const int PIN_I_GRID = A5;
const int PIN_V_BUS  = A6;
const int PIN_I_LOAD = A7;

float readAnalogAveraged(int pin, float scale, float offset = 0.0) {
    long accum = 0;
    for (int i = 0; i < 16; i++) {
        accum += analogRead(pin);
        delayMicroseconds(50);
    }
    float rawAvg = (float)accum / 16.0;
    float voltage = (rawAvg * 5.0) / 1024.0;
    return (voltage * scale) + offset;
}

uint8_t calculateCRC8(const uint8_t *data, size_t len) {
    uint8_t crc = 0x00;
    while (len--) {
        uint8_t extract = *data++;
        for (uint8_t tempI = 8; tempI; tempI--) {
            uint8_t sum = (crc ^ extract) & 0x01;
            crc >>= 1;
            if (sum) crc ^= 0x8C;
            extract >>= 1;
        }
    }
    return crc;
}

void loop() {
    sensors.requestTemperatures();
    float t_bat = sensors.getTempCByIndex(0);
    
    float v_pv   = readAnalogAveraged(PIN_V_PV, 5.012, 0.042);
    float i_pv   = (readAnalogAveraged(PIN_I_PV, 1.0) - 2.496) / 0.1004;
    float v_bat  = readAnalogAveraged(PIN_V_BAT, 5.008, 0.035);
    float i_bat  = (readAnalogAveraged(PIN_I_BAT, 1.0) - 2.502) / 0.0998;
    float v_grid = readAnalogAveraged(PIN_V_GRID, 5.015, 0.028);
    float i_grid = (readAnalogAveraged(PIN_I_GRID, 1.0) - 2.500) / 0.1000;
    float v_bus  = readAnalogAveraged(PIN_V_BUS, 5.015, 0.028);
    float i_load = (readAnalogAveraged(PIN_I_LOAD, 1.0) - 2.500) / 0.1852;
    
    char payload[128];
    snprintf(payload, sizeof(payload), "%.2f,%.2f,%.2f,%.2f,%.2f,%.2f,%.2f,%.2f,%.1f",
             v_pv, i_pv, v_bat, i_bat, v_grid, i_grid, v_bus, i_load, t_bat);
             
    uint8_t crc = calculateCRC8((uint8_t*)payload, strlen(payload));
    
    Serial1.print("<");
    Serial1.print(payload);
    Serial1.print(",");
    Serial1.print(crc, HEX);
    Serial1.println(">");
    
    delay(100);
}
```

### A.1.2 ESP32 Master FreeRTOS Network & Safety Tasks (`esp32.ino`):

```cpp
#include <WiFi.h>
#include <HTTPClient.h>
#include <ArduinoJson.h>

void Task_Safety(void *pvParameters) {
    for (;;) {
        if (Serial2.available()) {
            String rawFrame = Serial2.readStringUntil('\n');
            if (rawFrame.startsWith("<") && rawFrame.endsWith(">")) {
                // Parse payload and verify CRC-8
                processTelemetryPacket(rawFrame);
                // Enforce local safety envelope
                evaluateLocalSafetyInvariants();
            }
        }
        vTaskDelay(pdMS_TO_TICKS(10));
    }
}

void Task_Network(void *pvParameters) {
    for (;;) {
        if (WiFi.status() == WL_CONNECTED && telemetryReady) {
            HTTPClient http;
            http.begin("http://192.168.1.50:8000/api/v1/telemetry");
            http.addHeader("Content-Type", "application/json");
            
            String jsonPayload;
            serializeJson(telemetryDoc, jsonPayload);
            
            int httpCode = http.POST(jsonPayload);
            if (httpCode == 200) {
                String response = http.getString();
                applyRelaySetpoints(response);
            }
            http.end();
        }
        vTaskDelay(pdMS_TO_TICKS(1000));
    }
}
```

---

## A.2 AI Model Configuration

### A.2.1 PyTorch Solar Forecasting LSTM Network Architecture:

```python
import torch
import torch.nn as nn

class SolarResidualLSTM(nn.Module):
    def __init__(self, input_dim=10, hidden_dim=64, num_layers=2, output_dim=4, dropout=0.2):
        super(SolarResidualLSTM, self).__init__()
        self.input_proj = nn.Linear(input_dim, hidden_dim)
        self.layer_norm1 = nn.LayerNorm(hidden_dim)
        
        self.lstm1 = nn.LSTM(hidden_dim, hidden_dim, batch_first=True)
        self.dropout = nn.Dropout(dropout)
        self.lstm2 = nn.LSTM(hidden_dim, hidden_dim, batch_first=True)
        
        self.layer_norm2 = nn.LayerNorm(hidden_dim)
        self.fc1 = nn.Linear(hidden_dim, 32)
        self.relu = nn.ReLU()
        self.fc_out = nn.Linear(32, output_dim)

    def forward(self, x):
        proj = self.layer_norm1(self.relu(self.input_proj(x)))
        out1, _ = self.lstm1(proj)
        out1 = self.dropout(out1)
        out2, _ = self.lstm2(out1)
        
        # Residual skip connection
        res = out2 + proj
        norm_res = self.layer_norm2(res[:, -1, :])
        dense = self.relu(self.fc1(norm_res))
        return self.fc_out(dense)
```

### A.2.2 Multi-Task Battery Health LSTM Network:

```python
class BatteryMultiTaskLSTM(nn.Module):
    def __init__(self, input_dim=8, hidden_dim=64):
        super(BatteryMultiTaskLSTM, self).__init__()
        self.lstm = nn.LSTM(input_dim, hidden_dim, num_layers=2, batch_first=True)
        self.norm = nn.LayerNorm(hidden_dim)
        
        # Specialized Prediction Heads
        self.head_soh = nn.Sequential(nn.Linear(hidden_dim, 32), nn.ReLU(), nn.Linear(32, 1))
        self.head_esr = nn.Sequential(nn.Linear(hidden_dim, 32), nn.ReLU(), nn.Linear(32, 1))
        self.head_rul = nn.Sequential(nn.Linear(hidden_dim, 32), nn.ReLU(), nn.Linear(32, 1))

    def forward(self, x):
        lstm_out, _ = self.lstm(x)
        feat = self.norm(lstm_out[:, -1, :])
        soh = self.head_soh(feat)
        esr = self.head_esr(feat)
        rul = self.head_rul(feat)
        return soh, esr, rul
```

---

## A.3 Backend API Implementation

### A.3.1 FastAPI Telemetry and AI Decision Router:

```python
from fastapi import FastAPI, HTTPException, Depends
from pydantic import BaseModel, Field
from typing import Dict, List

app = FastAPI(title="GridFlowX AI Microgrid Serving Engine", version="1.0.0")

class TelemetryPayload(BaseModel):
    deviceId: str = Field(..., description="Unique Master Gateway ID")
    timestamp: str = Field(..., description="ISO-8601 UTC timestamp")
    sequenceNumber: int = Field(..., description="Rolling packet sequence counter")
    solarVoltageV: float = Field(..., description="Solar panel voltage (V)")
    solarCurrentA: float = Field(..., description="Solar panel current (A)")
    solarPowerW: float = Field(..., description="Solar active power (W)")
    gridVoltageV: float = Field(..., description="Utility grid voltage (V)")
    gridFrequencyHz: float = Field(..., description="Grid frequency (Hz)")
    gridPowerW: float = Field(..., description="Grid active power (W)")
    batteryVoltageV: float = Field(..., description="Battery terminal voltage (V)")
    batteryCurrentA: float = Field(..., description="Battery bidirectional current (A)")
    batterySoc: float = Field(..., description="Battery State of Charge (%)")
    batterySoh: float = Field(..., description="Battery State of Health (%)")
    batteryTempC: float = Field(..., description="Battery cell temperature (°C)")
    dcBusVoltageV: float = Field(..., description="Common DC bus voltage (V)")
    totalLoadPowerW: float = Field(..., description="Total active load power (W)")
    relayStates: List[bool] = Field(..., description="6-channel relay states array")
    core0FailsafeActive: bool = Field(False, description="Edge failsafe active flag")

@app.post("/api/v1/ai/energy-decision")
async def dispatch_energy_policy(telemetry: TelemetryPayload):
    # 1. Run Fault Diagnostics
    fault_result = fault_agent.evaluate(telemetry)
    if fault_result.is_critical:
        return handle_emergency_fault(fault_result, telemetry)

    # 2. Get Solar & Load Forecasts
    solar_forecast = solar_agent.predict(telemetry)
    load_forecast  = load_agent.predict(telemetry)
    batt_health    = battery_agent.evaluate(telemetry)

    # 3. Evaluate PPO RL Policy
    raw_action = ppo_agent.predict_action(telemetry, solar_forecast, load_forecast, batt_health)

    # 4. Enforce Deterministic Safety Envelope
    safe_decision = safety_envelope.validate_and_clamp(raw_action, telemetry)
    return safe_decision
```

### A.3.2 Deterministic Safety Envelope Validation Logic:

```python
class DeterministicSafetyEnvelope:
    def validate_and_clamp(self, action: dict, telemetry: TelemetryPayload) -> dict:
        overrides = []
        relays = action["relay_configuration"]
        i_setpoint = action["battery_current_setpoint"]

        # Rule 1: Critical Tier 1 load is strictly non-sheddable
        if not relays.get("relay_load_tier1_critical", True):
            relays["relay_load_tier1_critical"] = True
            overrides.append("CRITICAL_LOAD_PROTECTION_ENFORCED")

        # Rule 2: Battery Thermal Cutoff
        if telemetry.batteryTempC > 50.0:
            i_setpoint = 0.0
            relays["relay_battery_dc"] = False
            overrides.append("THERMAL_OVERHEAT_CUTOFF_TRIPPED")

        # Rule 3: Deep Discharge Protection
        if telemetry.batterySoc <= 20.0 and i_setpoint > 0.0:
            i_setpoint = 0.0
            overrides.append("LOW_SOC_DISCHARGE_BLOCKED")

        # Rule 4: Overcharge Saturation Protection
        if telemetry.batterySoc >= 95.0 and i_setpoint < 0.0:
            i_setpoint = 0.0
            overrides.append("HIGH_SOC_CHARGE_BLOCKED")

        # Rule 5: Anti-Islanding Protection
        if telemetry.gridVoltageV < 180.0:
            relays["relay_ac_grid"] = False
            overrides.append("ANTI_ISLANDING_GRID_DISCONNECTED")

        action["battery_current_setpoint"] = i_setpoint
        action["relay_configuration"] = relays
        action["safety_status"] = "OVERRIDDEN" if overrides else "SAFE"
        action["safety_overrides"] = overrides
        return action
```

---

## A.4 Database Schema

The Supabase PostgreSQL database enforces structured relational schemas with automated timestamp triggers and foreign key constraints, detailed in Table A.2.

**Table A.2: Supabase Database Relational Schema Definitions**

```sql
-- 1. Real-Time Telemetry Table
CREATE TABLE telemetry_readings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    device_id VARCHAR(64) NOT NULL DEFAULT 'GFX-ESP32-MASTER-01',
    timestamp TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    sequence_number INT NOT NULL,
    solar_voltage_v NUMERIC(5,2) NOT NULL,
    solar_current_a NUMERIC(5,2) NOT NULL,
    solar_power_w NUMERIC(6,2) NOT NULL,
    grid_voltage_v NUMERIC(5,2) NOT NULL,
    grid_frequency_hz NUMERIC(4,1) NOT NULL,
    grid_power_w NUMERIC(6,2) NOT NULL,
    battery_voltage_v NUMERIC(5,2) NOT NULL,
    battery_current_a NUMERIC(5,2) NOT NULL,
    battery_soc NUMERIC(4,1) NOT NULL,
    battery_soh NUMERIC(4,1) NOT NULL,
    battery_temp_c NUMERIC(4,1) NOT NULL,
    dc_bus_voltage_v NUMERIC(5,2) NOT NULL,
    total_load_power_w NUMERIC(6,2) NOT NULL,
    relay_states JSONB NOT NULL,
    core0_failsafe_active BOOLEAN NOT NULL DEFAULT FALSE
);

-- 2. AI Decision Audit Table
CREATE TABLE ai_decisions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    timestamp TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    policy_type VARCHAR(50) NOT NULL,
    battery_mode VARCHAR(20) NOT NULL,
    battery_current_setpoint NUMERIC(5,2) NOT NULL,
    relay_bits INT NOT NULL,
    safety_status VARCHAR(20) NOT NULL,
    expected_reward NUMERIC(6,3),
    inference_latency_ms NUMERIC(6,2) NOT NULL
);

-- 3. Fault & Anomaly Log Table
CREATE TABLE fault_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    timestamp TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    anomaly_score NUMERIC(5,4) NOT NULL,
    fault_code VARCHAR(20) NOT NULL,
    root_cause TEXT NOT NULL,
    severity VARCHAR(20) NOT NULL,
    resolved BOOLEAN DEFAULT FALSE
);
```

---

## A.5 Web Application Configuration

Table A.1 lists the runtime environment variables used to configure the Next.js 14 frontend, FastAPI microservice, and Supabase cloud connection.

**Table A.1: Runtime Environment Variables Used in the Backend and Web Application**

| S. No | Variable Identifier | Operational Purpose | Example Configuration Value |
| :--- | :--- | :--- | :--- |
| 1 | `PORT` | FastAPI / Next.js Server Port | `8000` / `3000` |
| 2 | `NEXT_PUBLIC_API_URL` | Base URL for FastAPI Serving Layer | `http://localhost:8000` |
| 3 | `NEXT_PUBLIC_SUPABASE_URL` | Supabase Cloud Project URL | `https://diblcovpyxrjknussriw.supabase.co` |
| 4 | `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Public Anon API Key for Web Client | `eyJhbGciOi...` |
| 5 | `SUPABASE_SERVICE_ROLE_KEY` | Privileged Backend Cloud Secret | `eyJhbGciOi...` |
| 6 | `MODEL_REGISTRY_PATH` | Path to Master JSON Model Registry | `./models/model_registry.json` |
| 7 | `HARDWARE_SERIAL_PORT` | Serial Port for Local Microcontroller | `/dev/ttyUSB0` or `COM3` |
| 8 | `SAFETY_OVERRIDE_ENABLED` | Master Flag for Deterministic Envelope | `true` |

---

