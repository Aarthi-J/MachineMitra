# MachineMitra v4 – Smart Machine Health & Production Tracker

## Project Overview

MachineMitra v4 is an IoT-based machine health monitoring and production tracking system designed to monitor machine operating conditions, detect abnormal behaviour, and support preventive maintenance.

The system uses an ESP32 microcontroller, multiple sensors, a TFT display, and a web dashboard to provide real-time machine monitoring and protection.

## Key Features

- Real-time machine health monitoring
- Vibration, temperature, current, voltage, humidity, and ambient temperature sensing
- Machine-specific operating profiles
- Configurable protection limits
- Automatic machine protection using a relay
- Buzzer and RGB LED alerts
- Web-based monitoring dashboard
- Online trip monitoring
- QR-based maintenance records
- Maintenance alerts
- View-only user access
- Machine learning-based vibration analysis

## Hardware Components

- ESP32 WROOM-32
- MPU6050 vibration sensor
- DS18B20 temperature sensor
- INA219 current and voltage sensor
- DHT11 temperature and humidity sensor
- 2.8-inch ILI9341 TFT display
- XPT2046 touch controller
- Relay module
- Buzzer
- RGB LED
- 12V DC motor and fan prototype

## Machine Profiles

| Machine Profile | Temperature Limit | Current Limit | Vibration Limit |
|---|---:|---:|---:|
| Lathe | 40°C | 1.50A | 0.80 |
| Drill | 38°C | 1.20A | 0.80 |
| Grinder | 45°C | 2.00A | 1.00 |
| Conveyor | 35°C | 1.00A | 0.60 |

## Protection System

- Temperature hysteresis of 3°C
- Vibration recovery threshold at 70% of the selected profile limit
- Maximum of 3 restart attempts within 3 minutes
- Lockout protection after the restart limit is reached

## Machine Learning

MachineMitra uses vibration analysis and machine learning to support machine condition monitoring.

### CWRU Bearing Dataset
- 1,682 vibration samples
- Random Forest classifier using FFT vibration features
- Leave-One-Load-Out validation
- Four validation rounds
- Approximately 1,260 training samples and 420 testing samples per round
- Recorded accuracy: 99.6%

### AI4I 2020 Dataset
- 10,000 records
- 7,000 training records
- 3,000 testing records
- Used for machine failure analysis

*The 99.6% accuracy refers to the CWRU vibration classification model, not the AI4I dataset.*

## Technologies Used

- Embedded Systems
- ESP32
- IoT
- Sensor Integration
- Machine Learning
- Random Forest
- FFT Signal Processing
- Web Dashboard
- Preventive Maintenance

## Project Team

- Aarthi J – 26EV001
- Abisree J S – 26EV004
- Suriya Sittarth K V – 26EV050
- Edwin D – 26EV016

## Project Event

HackZen '26

## Project Status

Completed prototype. Repository documentation and project source files are being organized.

## Future Scope

- Advanced predictive maintenance
- More machine profiles
- Improved analytics and reporting
- Expanded industrial deployment

---

Developed as an engineering project by the MachineMitra team.
