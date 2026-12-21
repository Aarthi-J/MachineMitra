# MachineMitra v4 – Project Overview

## 1. Introduction

MachineMitra v4 is a smart machine health monitoring and production tracking system developed using IoT technology. It monitors machine operating conditions, identifies abnormal behaviour, and supports preventive maintenance.

The prototype uses an ESP32 microcontroller, multiple sensors, a TFT display, and a web dashboard.

## 2. Objectives

- Monitor machine health in real time.
- Measure vibration, temperature, current, and voltage.
- Identify abnormal machine conditions.
- Provide alerts and automatic protection.
- Maintain machine-specific operating profiles.
- Support maintenance tracking through QR-based records.
- Use machine learning for vibration-based condition analysis.

## 3. System Architecture

The system consists of the following major sections:

1. **Sensor Layer:** Collects machine and environmental data.
2. **Controller Layer:** ESP32 processes sensor readings and manages system operations.
3. **Display Layer:** TFT touchscreen displays machine information.
4. **Protection Layer:** Relay, buzzer, and RGB LED provide protection and alerts.
5. **Dashboard Layer:** Provides online monitoring and maintenance information.
6. **Machine Learning Layer:** Analyses vibration data for machine condition classification.

## 4. Machine Profiles

MachineMitra supports four configured profiles:

| Profile | Temperature | Current | Vibration |
|---|---:|---:|---:|
| Lathe | 40°C | 1.50A | 0.80 |
| Drill | 38°C | 1.20A | 0.80 |
| Grinder | 45°C | 2.00A | 1.00 |
| Conveyor | 35°C | 1.00A | 0.60 |

## 5. Protection Features

- Temperature hysteresis: 3°C.
- Vibration recovery threshold: 70% of the selected profile limit.
- Maximum restart attempts: 3 within 3 minutes.
- Lockout protection after the restart limit is reached.

## 6. Monitoring and Maintenance

The system includes:
- Real-time sensor monitoring.
- Online trip monitoring.
- QR-based maintenance records.
- Maintenance alerts.
- View-only access for users who do not have control permissions.

## 7. Machine Learning

Two datasets were used in the machine learning work:

- **CWRU Bearing Dataset:** Used for vibration classification with FFT features and a Random Forest classifier. Recorded accuracy: 99.6% using Leave-One-Load-Out validation.
- **AI4I 2020 Dataset:** Used for machine failure analysis with a 70:30 training and testing split.

The 99.6% accuracy refers only to the CWRU model.

## 8. Prototype

The prototype uses a 12V DC motor and fan to demonstrate machine monitoring and protection functions.

## 9. Project Team

- Aarthi J – 26EV001
- Abisree J S – 26EV004
- Suriya Sittarth – 26EV000
- Edwin D – 26EV015

## 10. Project Event

HackZen '26

## 11. Future Improvements

- Expand machine profile support.
- Improve predictive maintenance capabilities.
- Add more analytics and reporting features.
- Extend the prototype for industrial applications.
