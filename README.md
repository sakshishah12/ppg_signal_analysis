# PPG Signal Analysis and Heart Rate Estimation

A signal processing pipeline for analyzing Photoplethysmography (PPG) signals using frequency-domain analysis, digital filtering, and peak detection techniques to estimate heart rate and evaluate signal quality.

---

## Overview

Photoplethysmography (PPG) is a non-invasive optical technique used to monitor cardiovascular activity by measuring blood volume changes in peripheral tissues.

This project demonstrates the complete workflow for processing PPG signals:

* Synthetic PPG signal generation
* Noise and motion artifact simulation
* Frequency-domain analysis using FFT
* Digital filtering using Butterworth filters
* Peak detection
* Heart rate estimation from Inter-Beat Intervals (IBI)

The notebook provides a step-by-step introduction to core biomedical signal processing concepts commonly used in wearable devices, remote patient monitoring systems, and healthcare analytics.

---

## Features

### Synthetic PPG Signal Generation

Creates a realistic PPG waveform containing:

* Cardiac pulse component
* Baseline drift
* Motion artifacts
* Gaussian sensor noise

---

### Frequency Domain Analysis

Uses Fast Fourier Transform (FFT) to:

* Identify dominant heart-rate frequencies
* Analyze signal energy distribution
* Visualize noise components

---

### Signal Filtering

Implements Butterworth filters for noise reduction:

#### Low-Pass Filter

Removes high-frequency noise while preserving pulse information.

#### High-Pass Filter

Removes baseline wander and slow-varying trends.

#### Band-Pass Filter

Isolates physiologically relevant heart-rate frequencies.

---

### Peak Detection

Detects systolic peaks using SciPy's peak detection algorithm.

Outputs:

* Peak locations
* Peak timestamps
* Inter-Beat Intervals (IBI)

---

### Heart Rate Estimation

Computes heart rate from detected peaks:

[
HR = \frac{60}{IBI}
]

where:

* HR = Heart Rate (BPM)
* IBI = Inter-Beat Interval (seconds)

---

## Pipeline

```text
Synthetic PPG Signal
        │
        ▼
Add Noise & Motion Artifacts
        │
        ▼
FFT Analysis
        │
        ▼
Butterworth Filtering
 ├── Low-Pass
 ├── High-Pass
 └── Band-Pass
        │
        ▼
Peak Detection
        │
        ▼
Inter-Beat Interval Calculation
        │
        ▼
Heart Rate Estimation
```

---

## Technologies Used

### Programming

* Python

### Scientific Computing

* NumPy

### Signal Processing

* SciPy

### Visualization

* Matplotlib

---

## Project Structure

```text
ppg_signal_analysis.ipynb
│
├── Synthetic PPG Generation
├── Noise Simulation
├── FFT Analysis
├── Low-Pass Filtering
├── High-Pass Filtering
├── Band-Pass Filtering
├── Signal Comparison
├── Peak Detection
└── Heart Rate Estimation
```

---

## Results

The analysis demonstrates:

* Successful extraction of cardiac frequency components
* Reduction of motion artifacts and sensor noise
* Accurate peak localization
* Reliable heart-rate estimation from filtered PPG signals

---

## Applications

This workflow can serve as a foundation for:

* Wearable health monitoring devices
* Fitness tracking systems
* Remote patient monitoring
* Cardiovascular signal analysis
* Biomedical signal processing research
* Heart rate variability (HRV) analysis

---

## Future Improvements

* Real-world PPG sensor integration
* Heart Rate Variability (HRV) metrics
* Adaptive filtering techniques
* Wavelet-based denoising
* Arrhythmia detection
* Machine Learning–based signal quality assessment
* Real-time streaming analysis

---

## Disclaimer

This project is intended for educational and research purposes only and should not be used for clinical diagnosis or medical decision-making.
