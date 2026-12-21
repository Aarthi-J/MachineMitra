# MachineMitra – Firmware

## Overview

The firmware section contains the embedded software for the MachineMitra v4 prototype.

The ESP32 WROOM-32 acts as the main controller, collecting sensor readings and managing machine monitoring, display updates, and protection functions.

## Sensor Monitoring

- MPU6050 – Vibration monitoring
- DS18B20 – Machine casing temperature
- INA219 – Current and voltage monitoring
- DHT11 – Ambient temperature and humidity

## Display

- ILI9341 TFT display
- XPT2046 touchscreen controller

## Protection and Alerts

- Relay-based prototype load control
- Buzzer alerts
- RGB LED status indication
- Temperature hysteresis of 3°C
- Vibration recovery at 70% of the selected profile limit
- Maximum 3 restart attempts within 3 minutes
- Lockout after the restart limit is reached

## Machine Profiles

- Lathe
- Drill
- Grinder
- Conveyor

## Source Code

The actual ESP32 firmware source files will be uploaded here when available.

**Note:** This document describes the intended firmware functions. Refer to the actual source code for implementation details.
