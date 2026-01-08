# Welcome to the ADS-B Research Grid

The **ADS-B Research Grid** is a distributed sensor network designed to capture, log, and analyze 1090MHz RF spectrum data for scientific research into GNSS interference and signal spoofing.

The project treats infrastructure as code (IaC), using **Ansible** to manage a fleet of Raspberry Pi sensors across the Helsinki metropolitan area.

## 📚 Documentation Map

### 1. [Architecture & Stack](Architecture-and-Stack)
* **The Runtime View:** How data flows from the edge sensors to the core.
* **The DevOps View:** How we use Ansible, ZeroTier, and Docker to manage the fleet.
* **The MLOps Pipeline:** How raw data is trained on workstations and deployed to the edge.

### 2. [Hardware Reference](Hardware-Reference)
* **Standard Specifications:** The required hardware for reliable scientific logging.
* **Benchmarks:** The "Smoking Gun" evidence explaining why we moved from RPi 3B+ to RPi 4.

### 3. [Deployment Guide](Deployment-Guide)
* *Coming Soon:* Step-by-step instructions for provisioning a new sensor node.

---

## 🌍 Current Grid Status

| Node | Role | Hardware | Location | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Tower Core** | Aggregator | RPi 5 (16GB) + 1TB NVMe | Keimola (Lab) | 🟢 Active |
| **Sensor-North** | RTK Base | RPi 4 (4GB) | Keimola | 🟢 Active |
| **Sensor-West** | Monitor | RPi 4 (Planned) | Jorvas | 🟡 Upgrading |
| **Sensor-East** | Monitor | RPi 4 (Planned) | Sibbo | ⚪ Planned |

## 🚀 Quick Links
* [Repository Root](https://github.com/rwiren/adsb-research-grid)
* [Analysis Notebooks](../tree/main/analysis)
* [Ansible Inventory](../tree/main/infra/ansible/inventory)