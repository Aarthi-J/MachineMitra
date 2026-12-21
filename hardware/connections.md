# MachineMitra – Hardware Connections

## 1. Main Controller

The ESP32 WROOM-32 (38-pin) acts as the main controller of the MachineMitra prototype.

## 2. Sensor Connections

| Component | Interface |
|---|---|
| MPU6050 | I2C |
| DS18B20 | Digital One-Wire |
| INA219 | I2C |
| DHT11 | Digital Data Interface |

## 3. Display Connections

| Component | Interface |
|---|---|
| ILI9341 TFT Display | SPI |
| XPT2046 Touch Controller | SPI |

## 4. Protection and Alert Components

| Component | Connection |
|---|---|
| Relay Module | ESP32 control output |
| Buzzer | ESP32 control output |
| RGB LED | ESP32 control outputs |

## 5. Prototype Loads

The prototype uses a 12V DC motor and fan. The relay is used for prototype load control.

## 6. Wiring Details

Exact GPIO pin assignments and power connections should be added after checking the final working circuit and firmware.

**Note:** Refer to the actual circuit diagram before making hardware connections.
