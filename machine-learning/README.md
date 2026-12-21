# MachineMitra – Machine Learning

## Overview

Machine learning supports machine condition monitoring and failure analysis in MachineMitra.

## 1. CWRU Bearing Dataset

- Dataset: Case Western Reserve University Bearing Dataset
- Total samples: 1,682
- Algorithm: Random Forest Classifier
- Features: FFT vibration features
- Validation: Leave-One-Load-Out
- Validation rounds: 4
- Training: 3 loads
- Testing: 1 load per round
- Approximate training samples: 1,260
- Approximate testing samples: 420
- Recorded accuracy: 99.6%

## 2. AI4I 2020 Dataset

- Total records: 10,000
- Training records: 7,000
- Testing records: 3,000
- Split: 70:30

### Testing Distribution

| Category | Records |
|---|---:|
| No failure | 2,901 |
| Heat dissipation failure | 34 |
| Power failure | 28 |
| Overstrain failure | 24 |
| Tool wear failure | 13 |

## 3. Applications

- Vibration-based condition classification
- Machine failure analysis
- Predictive maintenance research
- Data-driven machine health monitoring

## 4. Source Files

Training scripts, preprocessing code, and model files will be added when available.

**Note:** The recorded 99.6% accuracy belongs only to the CWRU model. It is not the reported accuracy for the AI4I dataset.
