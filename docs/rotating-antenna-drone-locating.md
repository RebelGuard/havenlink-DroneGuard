# Rotating Antenna System for Drone Locating

## Table of Contents

1. [Introduction](#introduction)
2. [System Design](#system-design)
3. [Signal Strength Measurement](#signal-strength-measurement)
4. [Implementation Steps](#implementation-steps)
5. [Locating the Drone](#locating-the-drone)
6. [Real-Time Adjustments](#real-time-adjustments)
7. [Field Tips](#field-tips)

---

## 1. Introduction

### Purpose

This guide describes how to design and operate a **rotating antenna system** to locate drones in a mobile field environment using signal strength measurement. Rather than relying on triangulation with multiple receivers, this approach uses a single directional antenna that sweeps through 360 degrees and identifies the direction of strongest signal — pointing toward the drone.

### Constraints and Scope

- **Single antenna setup** — no triangulation between multiple fixed stations.
- **Mobile field deployment** — the system must be portable, quick to set up, and operable on uneven terrain.
- **Direction finding** — the primary output is the bearing (angle) to the drone; optional rough distance estimation is covered in [Section 6](#real-time-adjustments).

### How It Works — Overview

```
         [Drone transmitting RF signal]
                      |
          ............|............
        .             |             .
      .      weak     |    strong     .
     .    signal  <---+---> signal     .
      .             (peak)           .
        .                           .
          ...........................
                 [Antenna]
                 rotates 360°
                    |
             [Signal Logger]
            records (angle, RSSI)
                    |
             [Peak Detection]
            angle of max RSSI
                    = drone direction
```

---

## 2. System Design

### 2.1 Motorized Rotating Base

| Component | Recommendation |
|-----------|---------------|
| Rotation platform | Pan-and-tilt servo or stepper-motor turntable capable of full 360° rotation |
| Angular resolution | 1°–5° steps (finer steps improve accuracy but increase scan time) |
| Power supply | Portable battery pack (5 V–12 V depending on motor) |
| Frame material | Lightweight aluminium or 3D-printed plastic for portability |

**Key design principles:**

- The base must be **level** for accurate bearing measurements. Use a spirit level during setup.
- Attach a **rotary encoder** or rely on the stepper motor's step count to track the current angle precisely.
- A foldable or collapsible tripod mount makes transport easier in the field.

```
         [Yagi Antenna]
               |
      [Rotary Encoder / Stepper]
               |
          [Motor Base]
               |
     [Tripod / Ground Mount]
```

### 2.2 Antenna Selection

A **directional antenna** provides a narrow beam width, which is essential for resolving the drone's bearing accurately.

| Antenna Type | Beam Width | Gain | Notes |
|---|---|---|---|
| Yagi-Uda | 20°–40° | 6–20 dBi | Excellent choice; lightweight, inexpensive |
| Log-periodic (LPDA) | 30°–60° | 6–12 dBi | Wider frequency coverage |
| Patch/panel | 40°–80° | 5–12 dBi | Very compact; suitable for 2.4/5.8 GHz drones |

> **Recommended:** A **Yagi antenna** tuned to the drone's control or video link frequency (commonly 2.4 GHz or 5.8 GHz for consumer drones, 433 MHz or 868 MHz for long-range platforms).

Mount the antenna so its boom is **horizontal** and the driven element faces outward from the rotation axis. This ensures maximum gain points perpendicular to the rotation shaft.

---

## 3. Signal Strength Measurement

### 3.1 Equipment

You need a receiver that exposes an **RSSI (Received Signal Strength Indicator)** value in real time:

| Option | Example Devices | Interface |
|---|---|---|
| Software-Defined Radio (SDR) | RTL-SDR v3, HackRF One | USB → PC/laptop |
| Wi-Fi adapter with monitor mode | Any 802.11 adapter supporting `iwconfig`/`iw` | USB → PC/laptop |
| Dedicated RF power meter | Mini-Circuits PWR-4RMS | USB or RS-232 |
| RC receiver with RSSI output | FrSky, TBS Crossfire | UART → microcontroller |

### 3.2 Calibration

Before a scan:

1. Point the antenna at a known reference transmitter (or use a signal generator) at a fixed distance.
2. Record the baseline RSSI value and verify it is stable (±1–2 dBm variation is acceptable).
3. Rotate the antenna 90°, 180°, 270° from the reference and note RSSI drop — this validates that the antenna's directional pattern is working correctly.

### 3.3 Logging RSSI vs. Angle

For each angular step during a scan, capture and store:

```
timestamp | angle (degrees) | RSSI (dBm)
```

Example log excerpt:

```
2026-03-11T08:00:00Z | 000° | -85 dBm
2026-03-11T08:00:01Z | 005° | -83 dBm
2026-03-11T08:00:02Z | 010° | -79 dBm
...
2026-03-11T08:01:10Z | 145° | -61 dBm   ← local peak
2026-03-11T08:01:11Z | 150° | -63 dBm
...
```

A simple Python snippet for logging:

```python
import csv
import time

def log_scan(get_angle_fn, get_rssi_fn, output_file="scan_log.csv"):
    """
    get_angle_fn: callable returning current antenna angle (0–359 degrees)
    get_rssi_fn:  callable returning current RSSI in dBm
    """
    with open(output_file, "w", newline="") as f:
        writer = csv.writer(f)
        writer.writerow(["timestamp", "angle_deg", "rssi_dbm"])
        while True:
            angle = get_angle_fn()
            rssi  = get_rssi_fn()
            writer.writerow([time.strftime("%Y-%m-%dT%H:%M:%SZ"), angle, rssi])
            f.flush()
            time.sleep(0.1)  # 10 Hz sampling rate
```

---

## 4. Implementation Steps

### Step 1 — Assemble the Rotating Base and Antenna

1. Extend the tripod and level it using the built-in spirit level or a separate bubble level.
2. Mount the motor base on top of the tripod head and secure it.
3. Attach the Yagi antenna to the motor's output shaft using the supplied bracket.
4. Connect the motor's control cable to your controller board (e.g., Arduino, Raspberry Pi).
5. Verify free rotation over the full 360° range by hand before powering up.

### Step 2 — Connect Signal Measurement Equipment

1. Connect the antenna's coaxial output to your SDR or RF power meter via an **SMA or N-type connector**.
2. Plug the SDR into the field laptop/computer via USB.
3. Install the necessary driver and software:
   - **RTL-SDR:** `rtl-sdr` package + `rtl_power` utility, or **SDR#** on Windows.
   - **Wi-Fi RSSI:** `iw dev wlan0 station dump` or Scapy for packet capture.
4. Open the software and confirm you can see live signal data before proceeding.

### Step 3 — Calibrate and Configure

1. Set the receiver to the **target frequency band** (e.g., 2.4 GHz for DJI/consumer drones).
2. Confirm the RSSI readout is updating at ≥5 Hz during rotation.
3. Set the motor step size to **5° per step** (adjustable to 1° for higher accuracy at the cost of scan time).
4. Set a **dwell time per step** of at least 200 ms to allow the RSSI reading to stabilise before moving to the next position.

### Step 4 — Set Up the Logging Script

1. Clone or download the data-logging script (see Section 3.3).
2. Configure the script's `get_angle_fn` to read the current step from the motor controller.
3. Configure `get_rssi_fn` to poll your SDR library (e.g., `rtlsdr` Python bindings) or read from serial.
4. Run a test scan and inspect `scan_log.csv` to verify data is being recorded correctly.

### Step 5 — Perform an Initial Test Scan

1. Power on the motor and start the logging script.
2. Command a full 360° sweep at 5° steps.
3. After the sweep completes, open the log file and confirm valid RSSI readings for all 72 angular positions.
4. Plot RSSI vs. angle to visually inspect the data (see example below).

```
RSSI (dBm)
  -55 |              *
  -60 |            *   *
  -65 |          *       *
  -70 |        *           *
  -75 |      *               *
  -80 |    *                   *
  -85 |**                       *****
      +---+---+---+---+---+---+---+---
      0  45  90 135 180 225 270 315 360
                 Angle (degrees)
                     ↑
               Peak ≈ 145° → drone direction
```

---

## 5. Locating the Drone

### 5.1 Performing a 360° Scan

1. Ensure the system is stationary and level.
2. Start a fresh scan from 0°, stepping through to 360° in configured increments.
3. Allow one complete revolution to finish before reading results.

### 5.2 Identifying the Peak Bearing

After the scan, find the angle with the maximum RSSI value:

```python
import csv

def find_peak_bearing(log_file="scan_log.csv"):
    best_angle = None
    best_rssi  = float("-inf")
    with open(log_file) as f:
        reader = csv.DictReader(f)
        for row in reader:
            rssi = float(row["rssi_dbm"])
            if rssi > best_rssi:
                best_rssi  = rssi
                best_angle = float(row["angle_deg"])
    return best_angle, best_rssi

angle, rssi = find_peak_bearing()
print(f"Drone bearing: {angle}°  (RSSI: {rssi} dBm)")
```

> **Important:** Bear in mind that the antenna's back lobe may produce a secondary, weaker peak ~180° from the main lobe. Always take the **strongest** peak as the true bearing.

### 5.3 Aligning with a Compass

1. Note the angle returned by the peak detector.
2. Use a compass or GPS bearing aligned with the antenna's 0° reference to convert the relative angle to an absolute bearing (e.g., 0° = North).
3. The resulting compass bearing points toward the drone from your current position.

---

## 6. Real-Time Adjustments

### 6.1 Continuous Scanning Loop

To track a moving drone, repeat the scan in a continuous loop:

```python
import time

SCAN_INTERVAL_SEC = 10  # seconds between full sweeps

while True:
    run_full_360_sweep()          # rotate antenna, log data
    bearing, rssi = find_peak_bearing()
    print(f"[{time.strftime('%H:%M:%S')}] Drone bearing: {bearing}°  RSSI: {rssi} dBm")
    time.sleep(SCAN_INTERVAL_SEC)
```

Reduce `SCAN_INTERVAL_SEC` for faster updates, keeping in mind that a complete sweep at 5° steps with 200 ms dwell takes approximately **15 seconds**.

### 6.2 Narrowed Re-scan for Faster Updates

Once the initial bearing is known, perform **narrow sweeps** (e.g., ±30° around the last known peak) to update the position faster:

```
Full sweep (first fix): 0° → 360°   ~15 s
Narrow re-scan:         115° → 175°  ~4 s
```

Switch back to a full 360° sweep periodically (e.g., every 5 narrow scans) to catch a drone that has moved significantly.

### 6.3 Rough Distance Estimation (Optional)

Signal strength decreases with distance following the **inverse-square law**. If the drone's transmit power (`P_tx`) and antenna gains are approximately known, the free-space path loss formula provides a rough range estimate:

```
FSPL (dB) = 20·log10(d) + 20·log10(f) + 20·log10(4π/c)

Where:
  d = distance (metres)
  f = frequency (Hz)
  c = speed of light (3 × 10⁸ m/s)

Rearranged for distance:
  d = 10^((P_tx_dBm + G_tx_dBi + G_rx_dBi - RSSI_dBm - FSPL_const) / 20)
```

> **Note:** This estimate assumes line-of-sight and is sensitive to environmental factors (buildings, vegetation, multipath). Use it only as a rough indicator, not a precise range measurement.

---

## 7. Field Tips

### 7.1 Antenna Stability

- **Level the tripod** on uneven terrain before each scan. Even a few degrees of tilt can shift the peak angle by several degrees.
- Use **sandbags or tent pegs** to anchor the tripod base in windy conditions.
- Check that the coaxial cable has enough **slack** to allow full 360° rotation without pulling on the connector.

### 7.2 Signal Noise Reduction

Apply a **moving average** filter to the raw RSSI values before peak detection to smooth out momentary noise spikes:

```python
from collections import deque

def moving_average_filter(new_value, buffer, window_size=5):
    buffer.append(new_value)
    if len(buffer) > window_size:
        buffer.popleft()
    return sum(buffer) / len(buffer)

rssi_buffer = deque()

# During scan loop:
raw_rssi    = get_rssi_fn()
smooth_rssi = moving_average_filter(raw_rssi, rssi_buffer, window_size=5)
```

A **window size of 5** (i.e., averaging the last 5 readings) provides a good balance between responsiveness and noise rejection in typical field environments.

### 7.3 Interference Mitigation

- Scan at a **quiet time of day** if the frequency band is shared with other devices (e.g., Wi-Fi on 2.4 GHz).
- Move the antenna system **away from metal structures** (vehicles, fences) that can cause multipath reflections.
- If RSSI values are erratic across all angles, the drone may be **out of range or powered off** — confirm the drone is active before interpreting results.

### 7.4 Frequency Coverage

Ensure your receiver is tuned to the correct frequency. Common drone link frequencies:

| Platform | Typical Frequencies |
|---|---|
| DJI consumer drones | 2.4 GHz, 5.8 GHz |
| FPV racing drones | 5.8 GHz (video), 2.4 GHz / 868 MHz (control) |
| Long-range platforms | 433 MHz, 868 MHz, 915 MHz |
| Military / commercial UAS | Varies; check regulatory documentation |

### 7.5 Quick-Start Checklist

Use this checklist before each field deployment:

- [ ] Tripod level confirmed
- [ ] Antenna firmly mounted and rotation is unobstructed
- [ ] Receiver connected and showing live RSSI data
- [ ] Logging script running and writing to file
- [ ] Reference bearing (compass North) recorded and aligned with antenna 0°
- [ ] Full 360° test sweep completed without errors
- [ ] Moving average filter enabled in software

---

## Appendix: Component Summary

| Item | Purpose | Example Part |
|---|---|---|
| Yagi antenna (2.4 GHz) | Directional signal capture | TP-Link TL-ANT2414 or equivalent |
| RTL-SDR dongle | RSSI measurement via SDR | RTL-SDR Blog V3 |
| Stepper motor + driver | Controlled rotation | NEMA 17 + A4988 driver |
| Rotary encoder (optional) | Angle feedback verification | KY-040 incremental encoder |
| Raspberry Pi / laptop | Data logging and processing | Raspberry Pi 4 or any Linux laptop |
| Tripod | Stable elevated mount | Standard camera tripod (≥2 kg load rating) |
| SMA coaxial cable (low-loss) | Antenna-to-receiver connection | LMR-240 or equivalent, ≤1 m length |
| Portable battery pack | Field power supply | 20 000 mAh USB-C power bank |

---

*Document version: 1.0 | Last updated: 2026-03-11*
