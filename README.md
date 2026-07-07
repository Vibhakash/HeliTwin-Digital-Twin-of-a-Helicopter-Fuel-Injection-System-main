# HeliTwin: Digital Twin of Helicopter Fuel Injection System

## 📌 Problem Statement
Helicopters operate under extreme conditions, making their internal systems—specifically fuel injection—highly susceptible to degradation, blockages, or thermal anomalies. Traditional maintenance relies on scheduled checks, which might miss sudden faults leading to catastrophic failure. The challenge is to build a **real-time digital twin** that virtually mirrors the physical fuel injection system, continuously monitoring telemetry data to detect anomalies and predict failures before they occur.

## 💡 Solution
**HeliTwin** is a robust real-time digital twin application designed for the HAL AEROTHON. It simulates helicopter fuel injection parameters (RPM, throttle, fuel pressure, temperature, flow rate) and streams this telemetry data over MQTT. 

An underlying Machine Learning model (Isolation Forest) evaluates the data streams in real-time to detect anomalous behavior. When an anomaly is detected, the system categorizes the probable cause, generates safety recommendations, calculates the Remaining Useful Life (RUL), and triggers instant alerts via SMS (Twilio) and Email (SendGrid). The health and telemetry of the aircraft can be observed interactively on a React-based web dashboard.

![Apache Helicopter](./assets/apache_helicopter.png)

## 🏗️ Architecture Diagram

```mermaid
graph TD
    subgraph Simulation & Data Engine
        A[Fuel System Simulator] -->|Telemetry Data| B[MQTT Publisher]
    end

    subgraph Backend Infrastructure FastAPI
        B -->|MQTT Topic: helicopter/fuel| C[MQTT Broker HiveMQ]
        C --> D[Background Worker]
        D -->|Feature Vector| E[Isolation Forest ML Model]
        E -->|Anomaly/Score| D
        D --> F[(MongoDB)]
    end

    subgraph Alerting & Notifications
        E -->|If Anomaly| G[Twilio SMS API]
        E -->|If Anomaly| H[SendGrid Email API]
    end

    subgraph Frontend Client
        I[React Dashboard] <-->|REST APIs| J[FastAPI Endpoints]
        J <--> F
        J <--> E
    end
```

## ✨ Features
- 🚁 **Fuel System Simulation:** Continuously generates realistic RPM, Throttle, Fuel Pressure, Temperature, and Flow Rate metrics.
- 📡 **MQTT Streaming:** Employs HiveMQ to publish and subscribe to high-frequency telemetry in real time.
- 🧠 **ML-based Anomaly Detection:** Utilizes a scikit-learn **Isolation Forest** model to detect deviations in operational behavior dynamically.
- 🛠️ **Fault Injection Engine:** Allows operators to manually simulate specific issues like injector clogs, fuel leaks, or sensor failures to test system responsiveness.
- 🚨 **Automated Alerting:** Instantly notifies operators via Email and SMS if a critical anomaly is identified.
- 📊 **Predictive Maintenance:** Evaluates recent anomalies to provide custom maintenance suggestions and estimates the Remaining Useful Life (RUL) of components.
- 💻 **Interactive Dashboard:** React.js and Vite powered UI that visualizes live charts, telemetry logs, and alerts.

## 📂 Folder Structure
```text
HeliTwin- Digital_Twin_Of_Helicopter_fuel_injection_System/
├── backend/
│   ├── main.py                  # FastAPI server, MQTT publisher, ML inference
│   ├── evaluate_model.py        # Model evaluation scripts
│   ├── mongodb_start.txt        # MongoDB starting commands
│   └── anomaly_model.joblib     # Pre-trained Isolation Forest model
├── frontend/
│   ├── .env                     # Frontend environment configs
│   └── frontend/                # React Vite application
│       ├── src/                 # React components and pages
│       ├── package.json
│       └── vite.config.ts
├── HAL AEROTHON.pdf             # Hackathon presentation
├── HAL AEROTHON.pptx            # Hackathon slides
├── deploy.txt                   # Deployment scripts/instructions
├── requirements.txt             # Python dependencies (Backend)
├── setup_guide.md               # Step-by-step setup instructions
└── README.md                    # Project documentation
```

## 🚀 Important Details
- **Machine Learning Workflow:** The model needs to be trained on baseline (normal) telemetry data. The `train_anomaly_model()` function in `main.py` is available for retraining if the environmental conditions shift.
- **Probable Cause Engine:** HeliTwin goes beyond just flagging an anomaly; it parses the telemetry signature (e.g., low flow + high pressure) to give actionable diagnostic reasons like "Fuel injector clog".
- **Scalability:** Designed with decoupled microservices (MQTT, FastAPI, React), meaning the simulation engine could easily be replaced with a real physical IoT hardware module on an actual helicopter without rewriting the stack.
