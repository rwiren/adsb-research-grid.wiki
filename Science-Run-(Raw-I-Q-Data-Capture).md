# Science Run: Raw I/Q Data Capture & TDOA Synchronization

## 1. Objective: TDOA Localization
The ultimate goal of the "Science Run" is **Time Difference of Arrival (TDOA)** localization. While standard ADS-B logging tracks *what* an aircraft says (telemetry), TDOA allows us to pinpoint the physical location of the signal source based on the speed of light. This is the only method capable of verifying the physical position of a transmitter, making it critical for detecting GPS/ADS-B spoofing attacks.

## 2. The Problem: Decoded vs. Raw Data
Most of our operations rely on `aircraft.json` logs. However, for scientific analysis, this format has severe limitations:
* **Decoded Data:** The hardware interprets the radio wave and converts it into text (e.g., "Flight AY123"), discarding the nanosecond-level timing of *when* the signal arrived.
* **The Solution:** We capture **Raw I/Q Data** (`.bin`), which is a high-fidelity digital recording of the radio voltage at the antenna.

## 3. Methodology: Cross-Correlation
We analyze the raw data using **Cross-Correlation**:
1.  We take the waveform from the Master Node (Sensor-North) and "slide" it over the waveform from a Remote Node (Sensor-West).
2.  The time shift required to "snap" the signals together (maximum correlation) tells us the precise arrival time difference.

## 4. Technical Constraints
* **Throughput:** 4 MB/s per sensor (1.2 GB for 5 minutes).
* **Storage:** High-speed I/O required; SD cards fill rapidly.
* **Strategy:** "Store-and-Forward" (Record locally, transfer post-experiment).

## 5. TDOA Synchronization Results (2026-02-01)
We successfully performed a "Blind Synchronization" of the full grid.

**Correlation Metrics:**
| Link | Correlation Score | Time Offset (Initial) | Status |
| :--- | :--- | :--- | :--- |
| **North ↔ West** | 31.23 (Strong) | -3691.89 ms | 🔒 **LOCKED** |
| **North ↔ East** | **113.89 (Very Strong)** | -3926.92 ms | 🔒 **LOCKED** |

**Visual Verification:**
The distinct signal pulses aligned perfectly across all three sensors after applying the calculated offsets.
![TDOA Synchronization Proof](https://github.com/rwiren/adsb-research-grid/blob/main/docs/assets/sync_proof.png?raw=true)

## 6. Calibration Constants & Clock Drift
To align the sensor grid for Multilateration (MLAT), we derived the exact "Grid Clock Error" using a reference aircraft (Lufthansa A320, ICAO `3C64A6`).

**Static Calibration (Valid for t=0s):**
`True_Time = Timestamp_West - 3691.9108 ms`

**The "Drift" Discovery:**
Further analysis using Inverse Multilateration on 9 different aircraft revealed that the consumer-grade oscillators on the Raspberry Pi nodes drift significantly over time.
* **t=0s Bias:** -3691.91 ms
* **t=60s Bias:** -3690.93 ms
* **Drift Rate:** ~1.0 ms per minute.

**Conclusion:** A single static calibration constant is **not sufficient** for long-duration recordings. The grid must be re-synchronized every **5-10 seconds** during post-processing to maintain localization accuracy.

## 7. Hyperbolic Localization Proof (The Map)
Despite the drift, we proved the system works for instantaneous snapshots. We generated a TDOA Hyperbola for the reference aircraft.

**The Test:** The calculated hyperbola (Purple Line) must pass exactly through the known location of the aircraft (Black X).
![TDOA Hyperbolic Map](https://github.com/rwiren/adsb-research-grid/blob/main/docs/assets/map_proof.png?raw=true)

**Result:** The curve intersects the target perfectly, validating the geometric solver.

## 8. Future Work: Deep Learning & Inverse GPS
* **Inverse GPS:** Attempts to refine sensor positions using aircraft signals ("Backward Engineering") were inconclusive due to clock drift masking the geometric signal.
* **Next Horizon:** We will move towards **Specific Emitter Identification (SEI)** using Deep Neural Networks to classify aircraft based on "RF Fingerprints" (analog signal imperfections) rather than just their digital IDs.