---
layout: page
title: Open-Source Plasma Signal Processing
description: Index-corrected bicoherence estimators, poloidal NUDFT tools, and upstream jpack v0.9.7 patch in Python.
img: assets/img/projects/heliotron_j_bicoherence.png
importance: 4
category: Engineering
lang: en
alt_url: /es/projects/jpack_bicoherence/
---

Alongside my Heliotron J thesis, I packaged reusable, low-dependency Python signal-processing modules (`numpy`, `scipy`) for magnetic-confinement fusion and general time-series analysis in [Analysis-of-MHD-oscillations-at-Heliotron-J-with-Python-](https://github.com/Kevin-Rishor/Analysis-of-MHD-oscillations-at-Heliotron-J-with-Python-).

### Modules & Contributions

- **Upstream `jpack` v0.9.7 Bicoherence Fix (`jpack_contribution/`)**: Identified and patched a 1-bin `np.roll` frequency-indexing shift in `abicoh2`, `xbicoh2`, and `xbispct` inside Kyoto University's `jpack` `libana_signal.py`, shipped with a unified diff against v0.9.6 and a standalone 5-test verification suite.
- **Index-Corrected Auto-Bicoherence (`analysis/common/abicoh2_corrected.py`)**: Clean auto-bicoherence estimator enforcing explicit `k1 + k2` sum indexing and `detrend=False`, validated by 5 analytical and synthetic unit tests.
- **Poloidal Mode-Number NUDFT (`Code/hjmag_poloidal.py`)**: Non-uniform discrete Fourier transform estimator for unevenly spaced magnetic probe arrays, evaluating confirmatory single-mode circular concentration (`r_circ`) alongside Monte Carlo null-rate diagnostics.
- **Time-Frequency & Calibration Utilities (`analysis/common/mhd_common.py`, `analysis/utils/heliotron_j_ece.py`)**: Morlet CWT, Bessel bandpass + Hilbert envelope demodulation, Bartlett effective sample-size corrections, and Heliotron J 16-channel ECE normalized minor radius (`ρ`) mapping.
