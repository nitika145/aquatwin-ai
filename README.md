## 🔄 Node-RED Flow Management & Cloud Deployment

AquaTwin AI uses Node-RED for IoT workflow orchestration, MQTT messaging, telemetry processing, anomaly detection, and REST API integration.

### 🔗 Project Links

| Resource | Link |
|---|---|
| Live Dashboard | https://nitika145.github.io/aquatwin-ai/ |
| GitHub Repository | https://github.com/nitika145/aquatwin-ai |
| Node-RED / Render Service | https://iot-copilot-2agh.onrender.com/ |
| Live Water Telemetry API | https://iot-copilot-2agh.onrender.com/api/water/devices |
| Render Dashboard | https://dashboard.render.com/ |
| MQTT Broker | broker.hivemq.com:1883 |

### Node-RED Project Structure

```text
nodered/
├── flows.json
├── README.md
├── settings.js
└── Dockerfile
```

### Technology & Deployment Architecture

- **Node-RED:** IoT workflow orchestration and telemetry processing.
- **MQTT / HiveMQ:** Device telemetry messaging.
- **GitHub:** Source-code management and version control.
- **Render:** Cloud hosting for the Node-RED application.
- **GitHub Pages:** Frontend dashboard hosting.
- **REST API:** Live telemetry integration between Node-RED and the dashboard.

### Deployment Workflow

1. Develop and modify workflows in the Node-RED editor.
2. Deploy and validate the changes.
3. Export the updated Node-RED flows as JSON.
4. Commit the updated `flows.json` to GitHub.
5. Deploy through Render using the configured repository and build settings.
6. Verify the REST API and live dashboard.

### Important Deployment Notes

- Node-RED changes must be exported and committed to GitHub for version control.
- Automatic deployment requires a correctly configured GitHub connection in Render.
- Runtime flow context is held in memory and may reset after application restarts.
- MQTT currently uses the HiveMQ public test broker and is intended for demonstration purposes.

This project demonstrates cloud-hosted IoT workflow management, API integration, telemetry monitoring, and deployment practices.
