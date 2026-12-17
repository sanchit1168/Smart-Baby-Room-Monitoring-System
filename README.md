<div align="center">

# 👶 Smart Baby Room Monitoring System

**Automatic cry response · diaper wetness alert · climate control · smartphone dashboard**

ESP32 · Blynk IoT · DFPlayer Mini · SG90 servo · DHT11

*Capstone Project, B.Tech ECE, Galgotias University, December 2026*

</div>

---

## Overview

Caring for an infant takes constant attention, and existing smart-nursery products are expensive and closed. This project is a **low-cost (about INR 4,000)** smart cradle that senses the baby's condition and reacts on its own. It can also be watched and controlled from a phone.

<p align="center">
  <img src="docs/images/prototype-photo.png" width="320" alt="Prototype: cradle box with fan, wetness sensor, sound sensor, ESP32 on breadboard, relay, DHT11, LCD and servo">
  <br><em>The assembled prototype on the bench.</em>
</p>

## Features

| Feature | How it works |
|---|---|
| 🔊 **Cry detection** | Analog sound sensor sampled over a 20 ms window; the peak-to-peak amplitude is compared with a calibrated threshold (1500 of 4095) |
| 🛏️ **Auto cradle swing** | On a cry, an SG90 servo swings between 60° and 120° in a non-blocking routine of twenty 600 ms steps, then rests 3 s |
| 🎵 **Lullaby** | A DFPlayer Mini plays a lullaby while the cradle swings |
| 💧 **Diaper wetness alert** | Raindrop-type moisture sensor (threshold 2000), buzzer pattern plus push notification, with cooldowns against nuisance alerts |
| 🌡️ **Climate control** | DHT11 read every 2.5 s; a relay switches a DC fan on above 28 °C |
| 📟 **Local display** | 16x2 I2C LCD alternating between status and sensor readings |
| 📱 **Remote control** | Blynk dashboard with manual swing, music and fan override, plus two push-notification events |
| 📶 **Works offline** | The firmware is timer-driven, so the cradle keeps working without Wi-Fi or cloud and reconnects automatically |

## System architecture

<p align="center">
  <img src="docs/images/system-block-diagram.png" width="800" alt="Block diagram: sensors feed the ESP32, which drives the servo, DFPlayer, relay, buzzer and LCD, and talks to the Blynk cloud">
</p>

The **sensing layer** (sound, raindrop, DHT11) feeds the **ESP32**, which decides and drives the **actuation and interface layer** (servo, DFPlayer and speaker, relay and fan, buzzer, LCD, Blynk).

### Wiring

<p align="center">
  <img src="docs/images/wiring-diagram.png" width="800" alt="ESP32 DevKit pin connections">
</p>

| Signal | ESP32 pin | Signal | ESP32 pin |
|---|---|---|---|
| Sound sensor AO | GPIO34 | SG90 servo signal | GPIO18 |
| Raindrop sensor AO | GPIO35 | Relay IN (active-low) | GPIO25 |
| DHT11 data | GPIO14 | Buzzer (+) | GPIO26 |
| LCD I2C SDA / SCL | GPIO21 / GPIO22 | DFPlayer TX / RX | GPIO16 (RX2) / GPIO17 (TX2, via 1 kΩ) |

The relay, servo and DFPlayer share a common ground. The fan runs from an external DC supply through the relay's NO contact.

## How it works

### Firmware logic

<p align="center">
  <img src="docs/images/firmware-flowchart.png" width="520" alt="Flowchart of the main firmware loop">
</p>

Nothing in the firmware blocks. The only deliberate wait is a 20 ms sound-sampling window; swinging, the buzzer and the LCD are all driven by `millis()` timing. Two Blynk timers run in the background: sensor publishing every 2.5 s and the LCD refresh every 0.5 s.

### Cradle states

<p align="center">
  <img src="docs/images/state-transitions.png" width="600" alt="State diagram: Sleeping, Baby Crying, Diaper Wet">
</p>

### Cry detection

A single audio sample says little about loudness, so the firmware measures the **peak-to-peak amplitude over 20 ms**. That window always covers a full cycle of any audible tone above 50 Hz.

<p align="center">
  <img src="docs/images/cry-detection-signal.png" width="700" alt="Illustrative raw signal and peak-to-peak crying-level graph">
  <br><em>Illustrative signal, not a measurement.</em>
</p>

### Swing routine

<p align="center">
  <img src="docs/images/swing-routine.png" width="700" alt="Servo angle versus time during an automatic swing routine">
</p>

### Wetness sensing and alert pattern

<p align="center">
  <img src="docs/images/wetness-sensor.png" width="360" alt="Raw ADC reading to wetness value mapping">
  <img src="docs/images/buzzer-pattern.png" width="360" alt="Buzzer pattern and notification cooldowns">
</p>

### Blynk dashboard

<p align="center">
  <img src="docs/images/blynk-dashboard.png" width="560" alt="Blynk dashboard layout">
</p>

| Virtual pin | Direction | Function |
|---|---|---|
| V0 | App to device | Swing: manual on / off |
| V1 | App to device | Music: play / stop lullaby |
| V4 | Device to app | Temperature (°C) |
| V5 | Device to app | Relative humidity (%) |
| V6 | App to device | Fan override: ON forces on, OFF means automatic |
| V7 | Device to app | Cry level (peak-to-peak) |
| V8 | Device to app | Wetness value |
| Events | Push notification | `baby_cry`, `diaper_wet` |

## Design process

The report compares three alternative designs with a weighted decision matrix. The ESP32 with Blynk scored highest, mainly because Wi-Fi is built in and it can run without the cloud.

<p align="center">
  <img src="docs/images/design-decision-matrix.png" width="380" alt="Weighted scores: Arduino 3.65, Raspberry Pi 3.40, ESP32 + Blynk 4.60">
  <img src="docs/images/feature-comparison.png" width="380" alt="Feature coverage of existing solutions versus the proposed system">
</p>

## Cost

<p align="center">
  <img src="docs/images/bom-cost.png" width="620" alt="Approximate bill of materials">
</p>

Total: about **INR 2,348** for the electronics modules and about **INR 4,000** for the complete prototype including body and supply (see the report for the itemised table).

## Project timeline

<p align="center">
  <img src="docs/images/gantt-chart.png" width="700" alt="16-week Gantt chart">
</p>

## Repository layout

```
.
├── docs/
│   ├── Smart_Baby_Room_Monitoring_System_Final_Report.pdf   project report (Chapters 1 to 5)
│   └── images/                                              figures used above
├── firmware/    ESP32 firmware (to be added)
├── hardware/    circuit diagram, pin map, BOM (to be added)
└── README.md
```

## Getting started

Firmware is not in this repository yet. The report lists the libraries it uses: Blynk (`BlynkSimpleEsp32`), `HardwareSerial` with `DFRobotDFPlayerMini`, `DHT`, and `Wire` with `LiquidCrystal_I2C`. Build with the Arduino framework for the ESP32.

> **Security:** never commit Blynk auth tokens or Wi-Fi credentials. Keep them in `secrets.h`, which is already git-ignored.

## Known limitations

- Cry detection is **loudness-based**, so it cannot tell crying from other loud sounds.
- Fan control has **no hysteresis**, so it can toggle around 28 °C.
- The cradle mechanics need a safer design before real use with an infant.

## Roadmap

- [ ] Add firmware source to `firmware/`
- [ ] Add circuit diagram, pin map and BOM to `hardware/`
- [ ] Machine-learning cry classification
- [ ] Fan hysteresis
- [ ] Improved sensing and a safer mechanical design
- [ ] Cloud analytics

## Author

**Sanchit Narayan**, B.Tech ECE, Galgotias University. Built as part of a four-member capstone team.

## Report

The report starts at Chapter 1 and covers design, implementation, validation against the eight objectives, and references: [`docs/Smart_Baby_Room_Monitoring_System_Final_Report.pdf`](docs/Smart_Baby_Room_Monitoring_System_Final_Report.pdf)
