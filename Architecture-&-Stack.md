# 🏗️ Architecture & Infrastructure Stack (v0.4.0)

This document outlines the technical design of the `adsb-research-grid`. It covers the operational data flow (The Runtime) and our automation stack (The DevOps).

---

## 1. The Operational Grid (Runtime View)
*How the distributed sensor network functions as a scientific instrument.*

The grid operates on a **Hub-and-Spoke** model. Distributed sensors collect raw RF data and stream it to a central aggregator (Tower Core) for real-time inference and storage.

[![Runtime Architecture Diagram](https://raw.githubusercontent.com/rwiren/adsb-research-grid/main/docs/assets/diagrams/architecture_runtime_v0.4.png)](https://raw.githubusercontent.com/rwiren/adsb-research-grid/main/docs/assets/diagrams/architecture_runtime_v0.4.png)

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
```

</details>

---

## 2. The DevOps Stack (Ansible View)
*How we maintain the fleet using Infrastructure as Code.*

We use **Ansible** to manage the entire lifecycle of the grid. This ensures that our configuration is reproducible, version-controlled, and consistent across all nodes.

[![DevOps Automation Diagram](https://raw.githubusercontent.com/rwiren/adsb-research-grid/main/docs/assets/diagrams/architecture_devops_pipeline.png)](https://raw.githubusercontent.com/rwiren/adsb-research-grid/main/docs/assets/diagrams/architecture_devops_pipeline.png)

<details>
<summary><b>🛠️ Click to view/edit Mermaid Source Code</b></summary>

```mermaid
graph TD
    subgraph Control_Node ["💻 Control Node (Developer Laptop)"]
        User[User / Developer] --> |"1. Run 'make deploy'"| Makefile
        Makefile --> |"2. Activates"| Venv[Python Virtual Env]
        Venv --> |"3. Executes"| Ansible[Ansible Playbook]
        
        Ansible --> |"Reads Settings"| Config[ansible.cfg]
        Ansible --> |"Reads Targets"| Inventory[hosts.prod]
        Ansible --> |"Decrypts Secrets"| Vault[Ansible Vault]
    end

    subgraph The_Playbook ["📜 The Plan (site.yml)"]
        Ansible --> Role1[Common / ZeroTier]
        Ansible --> Role2[Sensor Node Role]
        Ansible --> Role3[Tower Core Role]
    end

    subgraph "🍓 Managed Nodes"
        Role1 --> |"Base Config"| AllNodes[All Pis]
        Role2 --> |"Deploy Decoder"| Sensors[Sensor North/West]
        Role3 --> |"Deploy TIG Stack & Inference"| Tower[Tower Core]
    end

    classDef tech fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
    classDef file fill:#fff9c4,stroke:#fbc02d,stroke-width:2px;
    class Venv,Ansible,AllNodes tech;
    class Config,Inventory,Vault,Makefile file;
```

</details>

### 📚 The Stack Dictionary

| Component | File Path | Purpose |
| :--- | :--- | :--- |
| **Control Node** | laptop etc. | The computer that runs the ansible stack code (and model trainings). It connects to the different nodes (raspberry Pi 4/5) via SSH over the ZeroTier VPN / SDN. |
| **Inventory** | `hosts.prod` | The "Address Book." Defines which IP belongs to `sensor-north` and groups them together. |
| **Playbook** | `site.yml` | The "Sheet Music." It tells Ansible the exact order of operations (e.g., "Install GPS drivers *before* starting Docker"). |
| **Roles** | `roles/` | The "Skills." Reusable bundles of tasks (e.g., `common`, `sensor_node`). |
| **Virtual Env** | `venv/` | The "Sandbox." Ensures we use a specific version of Ansible and Python to prevent compatibility issues. |