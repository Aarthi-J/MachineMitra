# MachineMitra – Machine Learning

## Overview

Machine learning is used in MachineMitra to support machine condition monitoring and failure analysis.

## 1. CWRU Bearing Dataset

### Dataset and Model
- Dataset: Case Western Reserve University (CWRU) Bearing Dataset
- Samples: 1,682
- Algorithm: Random Forest Classifier
- Feature extraction: Fast Fourier Transform (FFT) vibration features

### Validation Method
- Leave-One-Load-Out validation
- Four validation rounds
- Three loads used for training and one load used for testing in each round
- Approximately 1,260 training samples and 420 testing samples per round

### Recorded Result
- Accuracy: 99.6%

This accuracy refers to the CWRU vibration classification model.

## 2. AI4I 2020 Dataset

### Dataset and Split
- Dataset: AI4I 2020 Predictive Maintenance Dataset
- Total records: 10,000
- Training records: 7,000
- Testing records: 3,000
- Split: 70:30

### Testing Data Distribution
- No failure: 2,901
- Heat dissipation failure: 34
- Power failure: 28
- Overstrain failure: 24
- Tool wear failure: 13

No model accuracy is reported here for the AI4I dataset.

## 3. Purpose

The machine learning work supports:
- Vibration-based condition classification
- Machine failure analysis
- Predictive maintenance research
- Data-driven machine health monitoring

## 4. Source Files

Model training scripts, preprocessing code, and related files will be added to this folder when available.

**Note:** The recorded 99.6% accuracy belongs only to the CWRU model and should not be interpreted as the overall accuracy of MachineMitra.
