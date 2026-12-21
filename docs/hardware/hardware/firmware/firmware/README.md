# MachineMitra – Firmware

## Overview

The firmware section contains the embedded software developed for the MachineMitra v4 prototype.

The ESP32 WROOM-32 acts as the main controller and supports sensor monitoring, machine profile management, display updates, protection functions, and communication with the monitoring dashboard.

## Main Functions

- Read vibration data from the MPU6050.
- Monitor casing temperature using the DS18B20.
- Monitor current and voltage using the INA219.
- Monitor ambient temperature and humidity using the DHT11.
- Display machine readings and status on the ILI9341 TFT.
- Support touchscreen interaction through the XPT2046 controller.
- Manage relay-based prototype protection.
- Provide buzzer and RGB LED alerts.
- Support configured machine profiles.
- Apply restart limits and lockout protection.

## Machine Profiles

- Lathe
- Drill
- Grinder
- Conveyor

## Protection Logic

- Temperature hysteresis: 3°C.
- Vibration recovery: 70% of the selected profile limit.
- Maximum restart attempts: 3 within 3 minutes.
- Lockout after the restart limit is reached.

## Source Code

The actual firmware source files will be uploaded to this folder.

**Note:** This README documents the intended firmware functions. Refer to the uploaded source code for the exact implementation.
