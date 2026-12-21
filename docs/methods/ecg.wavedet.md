---
spec_id: ecg.wavedet
title: WaveDet ECG beat detection
---

# WaveDet ECG beat detection

## What it does

WaveDet locates QRS complexes in a single ECG lead. It reports the time of the R wave and the time of the principal deflection that identified the QRS. Both vectors have one entry per detected beat, in seconds from the first ECG sample.

## When to use it

Use `r_wave_times` when you need the timing of the morphological R. To delineate P, QRS and T waves, pass `qrs_times` to the delineator. It preserves a reference for beats whose R cannot be identified. [WaveDet delineation](ecg.wavedel.md)

Adjust individual [wavelet settings](ecg.waveletparams.md) through the params argument. Use the same QRS settings in both calls when comparing R times.

<!-- BIOSIGLIB METHOD INTERFACE -->

## How it works

The wavelet transform highlights slopes at several time scales. The detector follows paired slopes down to the finest scale and marks the zero crossing associated with the main QRS deflection. It examines the signed deflections within that complex to identify the R wave.

For one recording, call the detector with the ECG and its sampling frequency. For a batch of recordings at the same frequency, prepare a filter bank once and supply it to each call. Every recording is filtered separately and yields the same detections as a call with internal preparation. [ECG wavelet bank](ecg.waveletbank.md)

When detection and delineation use the same ECG, retain the wavelet coefficients during detection and pass them to the delineator to avoid filtering that recording twice.

## Interpretation and limitations

### When the R wave and the QRS mark differ

| Medicom ECG | R time (s) | QRS mark (s) | Wave at the mark |
| --- | ---: | ---: | --- |
| Beat 105, original lead | 75.37890625 | 75.37890625 | R |
| Beat 106, original lead | 76.01171875 | 76.0703125 | R′ |
| Beat 2, polarity-reversed excerpt | NaN | 1.3828125 | S in a QS complex |

The first two rows use the full recording at 256 Hz. The last row uses the interval from 74 to 77 s with reversed polarity and every second sample retained. Its time origin is the start of the excerpt. The QRS mark still lets the delineator locate a T wave at 1.5703125 s.

The reference values are software detections on the Medicom recording. A wavelet zero crossing can fall on a different sample from the local maximum of the recorded ECG. Detection near either recording edge requires enough usable wavelet samples on both sides of the beat.

<!-- BIOSIGLIB METHOD RESOURCES -->
