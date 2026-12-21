---
spec_id: ecg.waveletparams
title: ECG wavelet settings
---

# ECG wavelet settings

## What it does

Returns the settings used by [WaveDet](ecg.wavedet.md) and [WaveDel](ecg.wavedel.md). Request the defaults to inspect them, or supply only the fields you want to change.

## When to use it

Keep the defaults for a first pass. To investigate missed beats, compare the initial and recovery thresholds. To investigate a missing T wave, inspect its search window and slope threshold while keeping the QRS references fixed.

<!-- BIOSIGLIB METHOD INTERFACE -->

## How it works

The first word of each output ID identifies the group. For example, the following partial configuration changes two settings. Times are in seconds.

~~~json
{
  "detection": {"refractory_period": 0.2},
  "t": {"detection_fraction": 0.3}
}
~~~

The detector uses **detection**, **searchback** and **qrs**. The delineator uses **refinement**, **qrs**, **p** and **t**. Use the same QRS settings in both calls when comparing their R times.

## Interpretation and limitations

Increasing a slope threshold rejects weaker candidates. Increasing a boundary divisor lowers the magnitude threshold and can move a boundary farther from the slope. A local minimum can stop the search earlier. Inspect the result on representative annotated signals before adopting new settings.

Filters and retained wavelets can be reused when changing settings. Each call resolves its own configuration and starts with fresh detector state.

<!-- BIOSIGLIB METHOD RESOURCES -->
