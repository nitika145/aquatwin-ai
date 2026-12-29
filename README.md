# AquaTwin AI – Smart Water Infrastructure Digital Twin

A real-time IoT monitoring and operations dashboard for smart water infrastructure, built using **Node-RED, MQTT, REST APIs, JavaScript, and GitHub Pages**.

AquaTwin AI simulates a connected water network and provides live device telemetry, infrastructure visualization, operational incident detection, and rule-based troubleshooting recommendations.

## 🚀 Live Project

- **Live Dashboard:** https://nitika145.github.io/aquatwin-ai/
- **GitHub Repository:** https://github.com/nitika145/aquatwin-ai
- **Live REST API:** https://iot-copilot-2agh.onrender.com/api/water/devices

## 📌 Project Overview

AquaTwin AI demonstrates how IoT technology can support monitoring and operational visibility across water infrastructure.

The prototype simulates 10 connected infrastructure devices and continuously processes telemetry to identify abnormal operating conditions.

The dashboard provides:

- Real-time infrastructure monitoring.
- Live device health and telemetry.
- Digital twin network visualization.
- Automated incident detection.
- Rule-based AI-assisted operational diagnostics.
- REST API integration.
- MQTT-based telemetry communication.

**Note:** Device readings are simulated for demonstration purposes. The operations copilot uses rule-based diagnostic logic rather than a trained AI/LLM model.

## 🏗️ System Architecture

```text
IoT Device Simulator
        |
        v
     Node-RED
        |
        v
  Telemetry Processing
        |
        +--------------------+
        |                    |
        v                    v
   MQTT Broker          Incident Detection
        |                    |
        v                    v
  HiveMQ Public          Alert Generation
     Broker                   |
                             v
                     Operations Copilot
        |
        v
   REST API
        |
        v
  GitHub Pages Dashboard
```

## 🌐 Simulated Infrastructure

The platform monitors 10 simulated devices:

| Device Type | Quantity |
|---|---:|
| Reservoirs | 2 |
| Pumps | 3 |
| Pipelines | 3 |
| Treatment Plants | 2 |
| **Total** | **10** |

## ⚙️ Key Features

### 1. Real-Time IoT Telemetry
- Generates simulated device readings every 5 seconds.
- Processes individual device messages through Node-RED.
- Publishes telemetry using MQTT.
- Maintains the latest device readings for API access.

### 2. Digital Twin Visualization
- Displays the logical water infrastructure network.
- Visualizes reservoirs, pumps, pipelines, and treatment plants.
- Shows device health through status indicators.
- Provides device-level telemetry details.

### 3. Operational Incident Detection

The platform applies configurable rules to detect abnormal conditions.

| Condition | Severity |
|---|---|
| Pipeline pressure below 2.5 | Critical |
| Pipeline flow above 110 | Warning |
| Pump temperature above 80°C | Critical |
| Reservoir level below 25% | Warning |
| Treatment pH outside 6.5–8.5 | Critical |
| Turbidity above 4 | Critical |

### 4. AquaTwin AI Operations Copilot

The rule-based operations copilot provides:
- Incident summaries.
- Possible causes.
- Recommended troubleshooting checks.
- Suggested operational actions.
- Copyable incident reports.

### 5. REST API Integration

**Endpoint:**

`GET /api/water/devices`

Returns:
- Project and system status.
- Total connected devices.
- Latest device telemetry.
- Last-updated timestamps.

### 6. Monitoring Dashboard

The web dashboard includes:
- Infrastructure overview.
- Device status monitoring.
- Live telemetry cards.
- Incident monitoring.
- Network visualization.
- Operational diagnostics.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Node-RED | IoT workflow orchestration and data processing |
| MQTT | Device telemetry messaging |
| HiveMQ Public Broker | MQTT communication |
| JavaScript | Simulation, processing, and dashboard logic |
| REST API | Device telemetry access |
| HTML5 / CSS3 / SVG | Dashboard and digital twin visualization |
| GitHub | Source code management |
| GitHub Pages | Dashboard hosting |
| Render | Node-RED application hosting |

## 🔍 Application Support & Troubleshooting Scenarios

This project demonstrates practical scenarios relevant to IoT and production support:

- Monitoring device connectivity and health.
- Investigating missing or abnormal telemetry.
- Validating REST API responses.
- Monitoring MQTT communication.
- Identifying abnormal sensor readings.
- Troubleshooting data-processing workflows.
- Generating incident summaries and recommended checks.

## ▶️ How to Explore

1. Open the live dashboard.
2. Review the infrastructure overview.
3. Inspect individual devices and telemetry.
4. Observe incident alerts.
5. Run the Operations Copilot analysis.
6. Open the REST API to inspect the device data.

## ⚠️ Prototype Limitations

- Device telemetry is simulated, not collected from physical sensors.
- The digital twin represents a logical infrastructure model, not a geographically accurate water network.
- Incident detection and copilot recommendations use predefined rules.
- Recent device data is held in application memory and may reset when the hosted Node-RED service restarts.
- The public MQTT broker is intended for demonstration, not production security or reliability.
- The free hosting service may sleep or restart.

## 🎯 Skills Demonstrated

- Industrial IoT integration
- Node-RED workflow development
- MQTT messaging
- REST API development and troubleshooting
- Real-time telemetry processing
- Operational monitoring
- Incident detection and diagnostics
- JavaScript development
- Cloud-hosted application deployment
- Production support concepts

## 👩‍💻 Author

**Nitika Khurana**

Application Support | Industrial IoT | Production Support | Cloud & Data Integration

[GitHub Profile](https://github.com/nitika145)

---

*Built as a practical portfolio project demonstrating IoT integration, application monitoring, incident detection, and operational troubleshooting.*
