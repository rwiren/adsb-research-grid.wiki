# 🏗️ Architecture & Infrastructure Stack (v0.4.0)

This document outlines the technical design of the `adsb-research-grid`. It covers the operational data flow (The Runtime) and our automation stack (The DevOps).

---

## 1. The Operational Grid (Runtime View)
*How the distributed sensor network functions as a scientific instrument.*

The grid operates on a **Hub-and-Spoke** model. Distributed sensors collect raw RF data and stream it to a central aggregator (Tower Core) for real-time inference and storage.

[![Runtime Architecture Diagram](https://raw.githubusercontent.com/rwiren/adsb-research-grid/main/docs/assets/diagrams/architecture_runtime_v0.4.jpg)](https://raw.githubusercontent.com/rwiren/adsb-research-grid/main/docs/assets/diagrams/architecture_runtime_v0.4.jpg)

<details>
<summary><b>🛠️ Click to view/edit Mermaid Source Code</b></summary>

```mermaid
graph TD
    %% --- The Edge Sensors (Spokes) ---
    subgraph "📡 The Sensor Grid (Data Collection)"
        direction TB
        North["📍 Sensor-North (Keimola)<br/>(RPi 4 + RTK Base)<br/>High-Precision Reference"]
        West["📍 Sensor-West (Jorvas)<br/>(RPi 4)<br/>Standard Monitor"]
        East["📍 Sensor-East (Sibbo)<br/>(RPi 4)<br/>Standard Monitor"]
    end

    %% --- The Central Brain (Hub) ---
    subgraph "🗼 Tower Core (The Aggregator)"
        direction TB
        MQTT[("📡 MQTT Broker<br/>(Mosquitto)")]
        Inference["🧠 Inference Engine<br/>(Live Spoofing Detection)"]
        Storage["💾 Raw Log Storage<br/>(1TB NVMe)"]
        
        subgraph "📊 Vis & Metrics Stack"
            Telegraf
            InfluxDB
            Grafana
        end
    end

    %% --- The Dev Environment (External) ---
    subgraph "💻 Research Lab (MacBook / WSL)"
        Jupyter["🔬 Data Analysis<br/>(Pandas/Matplotlib)"]
        Training["🏋️‍♂️ Model Training<br/>(GRU/LSTM Architecture)"]
    end

    %% --- Real-time Data Flow ---
    North --> |"MQTT / Raw Stream"| MQTT
    West --> |"MQTT / Raw Stream"| MQTT
    East -.-> |"Planned"| MQTT

    %% --- Processing Flow ---
    MQTT --> |"Live Data"| Inference
    MQTT --> |"Metrics"| Telegraf
    Telegraf --> InfluxDB
    InfluxDB --> Grafana
    
    %% --- Storage Flow ---
    North --> |"Rsync Archives"| Storage
    West --> |"Rsync Archives"| Storage

    %% --- The MLOps Loop ---
    Storage ==> |"Bulk Data for Training"| Jupyter
    Jupyter --> Training
    Training ==> |"Deploy Trained Model"| Inference

    %% --- Visual Styling ---
    classDef sensor fill:#e3f2fd,stroke:#1565c0,stroke-width:2px;
    classDef core fill:#eceff1,stroke:#37474f,stroke-width:3px;
    classDef dev fill:#fff3e0,stroke:#e65100,stroke-width:2px;
    
    class North,West,East sensor;
    class MQTT,Inference,Storage,Telegraf,InfluxDB,Grafana core;
    class Jupyter,Training dev;