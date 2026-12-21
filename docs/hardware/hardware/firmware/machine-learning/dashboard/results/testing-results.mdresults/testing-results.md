# MachineMitra – Testing and Results

## 1. Prototype Testing

MachineMitra uses a 12V DC motor and fan prototype to demonstrate machine monitoring and protection functions.

The system is designed to monitor:
- Vibration
- Casing temperature
- Current
- Voltage
- Ambient temperature
- Humidity

## 2. Machine Profile Limits

| Machine Profile | Temperature | Current | Vibration |
|---|---:|---:|---:|
| Lathe | 40°C | 1.50A | 0.80 |
| Drill | 38°C | 1.20A | 0.80 |
| Grinder | 45°C | 2.00A | 1.00 |
| Conveyor | 35°C | 1.00A | 0.60 |

## 3. Protection Configuration

- Temperature hysteresis: 3°C.
- Vibration recovery threshold: 70% of the selected profile limit.
- Restart limit: 3 attempts within 3 minutes.
- Lockout protection after the restart limit is reached.

## 4. Machine Learning Results

### CWRU Bearing Dataset
- Samples: 1,682
- Model: Random Forest
- Features: FFT vibration features
- Validation: Leave-One-Load-Out
- Recorded accuracy: 99.6%

### AI4I 2020 Dataset
- Total records: 10,000
- Training records: 7,000
- Testing records: 3,000
- Testing records without failure: 2,901
- Testing records with failure: 99

The AI4I testing distribution is documented in `machine-learning/README.md`.

## 5. Additional Evidence

The following evidence can be added when available:
- Prototype photographs
- Sensor reading screenshots
- TFT display photographs
- Dashboard screenshots
- Protection test observations
- Demonstration videos

**Note:** Add measured test observations and screenshots before presenting this file as a complete test report. The configured limits and machine learning results above do not independently establish that every hardware protection function passed testing.
