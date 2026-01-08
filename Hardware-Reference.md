```markdown
# ⚡ Hardware Reference & Benchmarks

This document defines the hardware standards for the `adsb-research-grid` and documents the performance benchmarks that drove these decisions.

## 🏆 Current Hardware Standard (v0.4.0)
All nodes in the grid must strictly adhere to these specifications to ensure data integrity.

| Role | Device | Specs | Storage |
| :--- | :--- | :--- | :--- |
| **Tower Core** | **Raspberry Pi 5** | 8GB RAM | 1TB NVMe (PCIe) |
| **Sensor Node** | **Raspberry Pi 4** | 2GB+ RAM | 32GB+ High Endurance SD |

> ⚠️ **Restriction:** Raspberry Pi 3B+ (and older) are **deprecated** and forbidden for sensor use due to shared USB/Ethernet bus bottlenecks.

---

## 🧪 The "Pi 3 Experiment" (Benchmark Report)
*Date: Jan 2026 | Test Subject: Sensor-West (Jorvas)*

In early 2026, we attempted to use a Raspberry Pi 3B+ as a standard monitoring node. Despite software optimizations (disabling heatmaps), the node failed to maintain stability under scientific workload.

### The "Smoking Gun" Benchmarks
We performed stress tests comparing the Pi 3B+ against a Pi 4 (Sensor-North).

| Metric | RPi 3B+ (Sensor-West) | RPi 4 (Sensor-North) | Impact |
| :--- | :--- | :--- | :--- |
| **CPU Speed** | 280 events/sec | **576 events/sec** | Pi 4 is **2.05x faster** at pure calculation. |
| **Memory Bandwidth** | 1,284 MiB/sec | **1,980 MiB/sec** | Pi 4 moves data **54% faster**. |
| **I/O Write Speed** | **1.1 MB/s** 🐢 | **37.6 MB/s** 🐇 | **CRITICAL FAILURE:** Pi 3 is **34x slower**. |
| **Time to Write 400MB** | **6 minutes** | **11 seconds** | Pi 3 system hangs completely during write. |

### Failure Analysis
The I/O test revealed catastrophic bus contention. When the Pi 3B+ attempted to write data to disk (SD Card) while receiving data from the Network and USB (SDR), the shared bus collapsed.
* **Result:** The system locked up for 6 minutes.
* **Consequence:** The SDR buffer overflowed instantly, causing massive data loss.

**Conclusion:** The Raspberry Pi 3B+ architecture is unsuitable for high-bandwidth SDR applications (2.4 MS/s) that require simultaneous logging.