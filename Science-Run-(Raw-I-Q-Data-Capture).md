# Science Run (Raw I/Q Data Capture)

## 1. Objective: TDOA Localization
The ultimate goal of the "Science Run" is **Time Difference of Arrival (TDOA)** localization. While standard ADS-B logging tracks *what* an aircraft says, TDOA allows us to pinpoint the physical location of the signal source, which is critical for identifying potential spoofers.

## 2. The Problem: Decoded vs. Raw Data
Most of our operations rely on `aircraft.json` logs. However, for scientific analysis, this format has limitations:
* **Decoded Data:** The JSON data is "decoded," meaning the hardware has already interpreted the radio wave and converted it into text (e.g., "Flight AY123").
* **Loss of Precision:** During decoding, the hardware discards precise timing information. It provides a transcript of *what* happened, but lacks the nanosecond-level precision of *when* it happened.

## 3. The Solution: Raw I/Q Recording
To perform TDOA, we capture `.bin` files, which contain **Raw I/Q data**.
* **Digital Recording:** This is a digital recording of the actual radio waves hitting the antenna.
* **Analogy:** Think of this as capturing the actual "audio recording" of the radio spectrum, rather than just the "transcript" of the conversation.

### Methodology: Cross-Correlation
We analyze this raw data using **Cross-Correlation**.
1.  We take the waveform from one sensor (e.g., Sensor-North) and "slide" it over the waveform from another (e.g., Sensor-West).
2.  We adjust them until the waveforms "snap" together perfectly.
3.  The time difference between those "snaps" indicates how much closer the aircraft was to one sensor than the other.

## 4. Technical Constraints: The "Data Tsunami"
Raw data capture is resource-intensive and cannot be run 24/7 like standard JSON logging.

### The Math
* **Sample Rate:** 2,000,000 samples per second (2 MHz).
* **Data Density:** 2 bytes per sample (I and Q values).
* **Throughput:** 2,000,000 samples/s × 2 bytes = **4 MB/s**.

### Data Comparison
The difference in scale between standard logging and scientific recording is massive:

| Metric | Standard Logging (`aircraft.json`) | Scientific Recording (`science_run.bin`) |
| :--- | :--- | :--- |
| **Content** | Text (Decoded Messages) | Raw Voltage/Radio Waves |
| **Data Rate** | ~1-5 KB per second | **4,000 KB per second** |
| **5 Minutes** | ~1 MB | **1.2 GB** |
| **1 Hour** | ~12 MB | **14.4 GB** |
| **24 Hours** | ~300 MB | **345.6 GB** |

## 5. Operational Strategy
We limit "Science Runs" to 5-minute snapshots. This duration is chosen due to three primary constraints:
1.  **Storage:** SD cards (especially 16GB/32GB sizes) would fill up in less than 2 hours, potentially crashing the operating system.
2.  **Network:** Transferring hundreds of gigabytes from remote sensors over WiFi or Ethernet is impractical.
3.  **Processing:** Calculating cross-correlation on terabytes of data would require supercomputing power; 1.2 GB is manageable for local scripts.

## 6. Summary
The purpose of these snapshots is to verify that the grid can be synchronized to the nanosecond. Proving this capability allows us to perform targeted runs—triggering recording only when a suspected spoofer is detected—rather than recording continuously.

## 8. Network Performance (Benchmark: 2026-02-01)
During the "Science Run" (1.2 GB per sensor), we observed the following transfer speeds via `rsync` over SSH:

| Sensor | Connection | Speed | Transfer Time | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **West (Jorvas)** | Ethernet | 1.09 MB/s | ~18 min | Stable. Limited by long PoE cable ? / SSH CPU. |
| **East (Sibbo)** | WiFi + 5G | ~0.5 - 1.2 MB/s | ~40 min* | Unstable. Connection drops required resume (`-P`). |
| **North (Home)** | Local WiFi | **2.71 MB/s** | ~7 min | **Fastest.** ~2.5x faster than remote nodes. |

* *Note:* East transfer time includes retries due to connection timeouts.

**Conclusion:** While North is significantly faster due to LAN proximity, it does not reach full 5Ghz WiFi potential (>15 MB/s). The bottleneck across the grid appears to be the **Raspberry Pi CPU encryption overhead (SSH/VPN)** rather than raw link bandwidth. Also note that all traffic between the nodes were over ZeroTier VPN - SDN encryption.



## 9. TDOA Synchronization Results (2026-02-01)
We successfully performed a "Blind Synchronization" of the full grid using post-processing Cross-Correlation.

**Test Conditions:**
* **Tag:** `20260201_1303`
* **Duration:** 300s
* **Sample Rate:** 2 Msps

**Correlation Results:**
The algorithm identified a unique "Fingerprint" signal in the Master Node (North) and successfully located it in the remote nodes despite variable start-up latencies.

| Link | Correlation Strength | Time Offset (ms) | Status |
| :--- | :--- | :--- | :--- |
| **North ↔ West** | 31.23 (Strong) | -3691.89 ms | 🔒 LOCKED |
| **North ↔ East** | **113.89 (Very Strong)** | -3926.92 ms | 🔒 LOCKED |

**Conclusion:**
The grid has a variable start-up latency of ~3-4 seconds due to SSH/Network propagation. However, the signal integrity is high enough to perform post-hoc synchronization with sub-sample precision.