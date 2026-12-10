---
spec_id: ecg.waveletbank
title: ECG wavelet bank
---

# ECG wavelet bank

## What it does

Prepares the five wavelet filters and the sample offsets used to align their outputs with the ECG. One bank can serve every recording sampled at the same frequency.

## When to use it

For a single ECG, call the detector or delineator directly. For several recordings at the same sampling frequency, prepare the bank once and pass it to each call. Each recording still gets its own wavelet transform. [WaveDet detection](ecg.wavedet.md) · [WaveDet delineation](ecg.wavedel.md)

<!-- BIOSIGLIB METHOD INTERFACE -->

## How it works

The five filters measure slopes at progressively coarser time scales. The bank contains their FIR impulse responses and alignment delays. The five reference filters are defined at 250 Hz. At other rates their impulse responses are resampled with antialiasing, preserving their center and low-frequency slope. The ECG itself stays on its original sample grid.

## Interpretation and limitations

If detection and delineation operate on the same ECG, passing the wavelets retained during detection also saves applying the filters a second time. When the recordings differ, only the filter bank can be reused.

<!-- BIOSIGLIB METHOD RESOURCES -->
