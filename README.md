## 🔄 Node-RED Flow Management & Deployment

AquaTwin AI uses Node-RED for IoT workflow orchestration, telemetry processing, MQTT messaging, anomaly detection, and REST API integration.

### Node-RED Project Structure

```text
nodered/
├── flows.json
├── README.md
├── settings.js
└── Dockerfile
```

### Flow Management

The Node-RED flow is maintained as a JSON export in the GitHub repository.

- `flows.json` – Exported Node-RED workflows, including the AquaTwin simulator, MQTT integration, telemetry storage, anomaly detection, and REST API.
- `settings.js` – Node-RED runtime configuration.
- `Dockerfile` – Container build configuration.
- `README.md` – Node-RED deployment documentation.

### Cloud Deployment Architecture

- **GitHub:** Source-code management and version control.
- **Render:** Cloud hosting for the Node-RED application.
- **Node-RED:** IoT workflow execution and data processing.
- **GitHub Pages:** Frontend dashboard hosting.

### Deployment Workflow

1. Develop or modify workflows in the Node-RED editor.
2. Deploy and validate changes in the running application.
3. Export the updated flows as JSON.
4. Commit the updated `flows.json` to GitHub.
5. Render can build and deploy the committed configuration when connected to the repository and configured accordingly.
6. Verify the REST API and frontend dashboard after deployment.

### Important Deployment Notes

- Node-RED editor changes do not automatically synchronize with GitHub.
- Export and commit updated flows to maintain version control.
- Render must be configured to use the correct GitHub repository and Node-RED configuration files.
- Runtime flow context may reset when the application restarts unless persistent storage is configured.
- MQTT communication currently uses the HiveMQ public test broker.

This deployment approach provides a foundation for reproducible Node-RED workflow management and cloud-hosted IoT application operations.
