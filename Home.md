# Welcome to the ADS-B Research Grid

The **ADS-B Research Grid** is a distributed sensor network designed to capture, log, and analyze 1090MHz RF spectrum data for academic scientific research into GNSS interference and signal spoofing.

The project treats infrastructure as code (IaC), utilizing **Ansible** to manage a fleet of Raspberry Pi sensors across the Helsinki metropolitan area (Uusimaa).

## 📍 Live Network Topology
View the interactive coverage map and real-time geometry metrics. You can use this tool to simulate adding new nodes (e.g., *Sensor-South*) to test coverage triangulation.

### [>> Launch Interactive Grid Map <<](https://rwiren.github.io/adsb-research-grid/mlat_network_map.html)
*(Visualizes active sensor geometry, inter-node distances, and MLAT coverage status)*

---

## 📚 Documentation Map

### 1. [Architecture & Stack](Architecture-&-Stack)
* **The Runtime View:** Data flow analysis from edge sensors to the core aggregator.
* **The DevOps View:** Fleet management via Ansible, ZeroTier, and Docker.
* **The MLOps Pipeline:** Methodologies for training models on workstation GPUs and deploying to the edge.

### 2. [Hardware Reference](Hardware-Reference)
* **Standard Specifications:** Hardware baselines for reliable scientific logging.
* **GNSS Diversity:** Details on the mixed-hardware environment (different GNSS receivers) used for validation.
* **Benchmarks:** Evidence-based justification for the migration from RPi 3B+ to RPi 4.

### 3. [Deployment Guide](Deployment-Guide)
* *Coming Soon:* Automated provisioning steps for new sensor nodes via Ansible.

---

## 🌍 Current Grid Status

| Node | Role | Hardware | Location | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Tower Core** | Aggregator | RPi 5 (16GB) + 1TB NVMe | Keimola (Lab) | 🟢 **Active** |
| **Sensor-North** | RTK Base | RPi 4 (4GB) + SDR | Keimola | 🟢 **Active** |
| **Sensor-West** | Monitor | RPi 4 (4GB) + SDR | Jorvas | 🟢 **Active** (will be moved) |
| **Sensor-East** | Monitor | RPi 4 (4GB) + SDR | Sibbo | 🟢 **Active** |

## 🚀 Quick Links
* [📂 Repository Root](https://github.com/rwiren/adsb-research-grid)
* [📊 Latest Reports](https://github.com/rwiren/adsb-research-grid/tree/main/docs/showcase/latest)
* [🛠 Ansible Inventory](../tree/main/infra/ansible/inventory)