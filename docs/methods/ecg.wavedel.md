---
spec_id: ecg.wavedel
title: WaveDet ECG wave delineation
---

# WaveDet ECG wave delineation

## What it does

WaveDet locates the peaks and boundaries of P, QRS and T in one ECG lead. Each fiducial has one time per beat. For example, subtract QRS onset from T offset at the same position to obtain that beat's QT interval in seconds.

## When to use it

Supply the beat list as the third input. Run the detector first and pass its `qrs_times` so that a QS complex can still be delineated. R-wave times from another detector can also serve as starting marks. By default, the delineator realigns external marks to the local wavelet deflection. Set `refine_qrs` to false to keep the supplied sample positions. The returned `qrs_times` records which marks were used. [WaveDet beat detection and worked example](ecg.wavedet.md)

Adjust individual [wavelet settings](ecg.waveletparams.md) through the params argument. Use the same QRS settings in both calls when comparing R times.

<!-- BIOSIGLIB METHOD INTERFACE -->

## How it works

The delineator identifies Q, R, S and R′ and the boundaries of the QRS complex from its wavelet slopes. It then searches for T after the complex and P before it. The timing of neighboring beats helps set the search windows and the local wavelet amplitude thresholds. Biphasic P and T waves can have a second reported peak.

If you retained the wavelets during detection, pass them with the same ECG and sampling frequency to reuse the transform. With marks from another detector, the delineator computes the transform itself. It can prepare its filters internally or use a bank you have already prepared for this sampling frequency. All three paths give the same fiducials for the same ECG, marks and refinement setting. [ECG wavelet bank](ecg.waveletbank.md)

## Interpretation and limitations

A QS complex can have a QRS mark and measurable QRS boundaries, P or T even when its R is missing. A missing external beat time leaves every fiducial at that position as `NaN`. A supplied empty list yields empty outputs. The first and last beats are eligible for delineation, as is a single supplied beat. Near an edge, a wavelet slope or zero crossing needs enough ECG samples on its scale. A P or T peak can therefore be missing, or it can be measurable while one of its boundaries is `NaN`. If an external QRS mark cannot be refined with the available samples, it retains its supplied time.

### What changes when a beat mark is missing

The ECG still supplies wavelet context on both sides of the missing mark. The preceding beat is treated as the last of its group and the following beat as the first of a new group. This prevents a two-beat interval from being used as one RR interval.

For example, the first three QRS marks in the Medicom recording are 0.58984375, 1.3203125 and 2.02734375 s. With a `NaN` at the second mark, the T of the first beat starts at 0.70703125 s and peaks at 0.78515625 s. Simply deleting that mark would pair the first beat with the third and move the reported T onset to 1.26953125 s, close to the unmarked QRS.

<!-- BIOSIGLIB METHOD RESOURCES -->
