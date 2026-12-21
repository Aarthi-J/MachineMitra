# MachineMitra – Hardware Connections

## 1. Controller

The ESP32 WROOM-32 (38-pin) acts as the central controller of the MachineMitra prototype.

## 2. Sensor Connections

| Component | Connection / Interface |
|---|---|
| MPU6050 | I2C |
| DS18B20 | Digital one-wire interface |
| INA219 | I2C |
| DHT11 | Digital data interface |

## 3. Display Connections

| Component | Interface |
|---|---|
| ILI9341 TFT Display | SPI |
| XPT2046 Touch Controller | SPI |

## 4. Protection and Alert Connections

| Component | Connection |
|---|---|
| Relay Module | ESP32 control output |
| Buzzer | ESP32 control output |
| RGB LED | ESP32 control outputs |

## 5. Prototype Loads

The relay is used to control the prototype load, which includes a 12V DC motor and fan.

## 6. Wiring Information

Exact ESP32 GPIO pin numbers, power connections, and wiring details should be documented from the final working circuit and verified against the actual hardware.

**Important:** Do not assume pin numbers from this document. Refer to the final circuit diagram and firmware before making connections.
