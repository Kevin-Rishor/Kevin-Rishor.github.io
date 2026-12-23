---
layout: page
title: Heliotron J MHD Analysis
description: Automated Python framework characterizing MHD oscillations, ECE localization, and nonlinear wave-wave coupling at Kyoto University.
img: assets/img/projects/heliotron_j_mode_map.png
importance: 1
category: Research
lang: en
alt_url: /es/projects/heliotron_j_mhd/
related_publications: true
---

Conducted during my research exchange at the **Heliotron J Group, Institute of Advanced Energy (IAE), Kyoto University** (Uji, Japan; August–October 2026) under the supervision of Prof. Shigeru Inagaki, in collaboration with **PlasmaLabTEC** (Ph.D. Iván Vargas Blanco & M.Sc. Ricardo Solano Piedra). This work forms my Engineering Physics Licentiate thesis, _Analysis of magnetohydrodynamic oscillations at Heliotron J with Python_ {% cite rishor2026heliotron_thesis %}.

- **Code & Reproducible Outputs**: [GitHub Repository](https://github.com/Kevin-Rishor/Analysis-of-MHD-oscillations-at-Heliotron-J-with-Python-)
- **Thesis Manuscript**: [Thesis.pdf (GitHub)](https://github.com/Kevin-Rishor/Analysis-of-MHD-oscillations-at-Heliotron-J-with-Python-/blob/main/Thesis.pdf)

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/heliotron_j_locations.png" title="Heliotron J heating and diagnostic layout" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Heliotron J heating systems (ECH, NBI, ICRF) and core diagnostic layout, including toroidal/poloidal Mirnov coil arrays (MP1–MP4, PMP1–PMP14) and the 16-channel ECE radiometer.
</div>

### Key Findings

1. **Automated Mode Identification & Spatial Structure**: Across two matched discharges (`#88653` and `#88654`, `fs = 1.0 MHz`) spanning ECH-only, ECH+NBI, and NBI-only phases, the pipeline isolates a dominant **~86–90 kHz** energetic-particle/beta-induced Alfvén eigenmode (BAE/EPM) and an auxiliary **40–50 kHz** fluctuation. Single-mode non-uniform DFT (NUDFT) on the lower-half-circle `PMP1–PMP14` array resolves **`m = +3`** (`r_circ = 0.88–0.90`) for the primary mode, with toroidal fitting yielding **`n = -1 mod 4`**, while carefully documenting partial-array window leakage and why the secondary mode's poloidal number remains unresolved.
2. **Radial Localization & ECH-off Transients**: Sixteen-channel ECE radiometry (`ECE1FAST`–`ECE16FAST`) mapped via the TRAVIS X2 calibration and cross-correlated with all 18 magnetic coils localizes core electron-temperature fluctuations around **`ECE12FAST` (`ρ ≈ 0.47`)** and **`ECE13FAST` (`ρ ≈ 0.29`)**. Post-ECH baseband thermal pulses (`0.35–2.2 kHz`) propagate reproducibly outward (`+47.4 µs` in `#88653`, `+54.8 µs` in `#88654`), while the secondary mode shifts downward by nearly `10 kHz`.
3. **Surrogate-Calibrated Bicoherence**: Extending auto-bicoherence to full steady `32.1 ms` ECH+NBI windows (`1/K` asymptotic extrapolation) against **500 Fourier phase-randomized surrogates** with Bonferroni/FDR-BH multiplicity control confirms and replicates primary self-harmonic steepening `(87.9 + 87.9) → 175.8 kHz` across both discharges, while keeping unconfirmed off-diagonal candidates strictly labeled exploratory.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/projects/heliotron_j_mode_map.png" title="2D MHD mode spatial map for discharge #88653" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Equatorial and poloidal mode-structure schematic for Heliotron J discharge #88653 showing the resolved primary mode (<code>m = +3</code>, <code>n = -1 mod 4</code>) alongside the core ECE peak region (<code>ρ ≈ 0.29–0.47</code>).
</div>

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/projects/heliotron_j_ece_radial.png" title="16-channel ECE radial localization matrix" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/projects/heliotron_j_bicoherence.png" title="Index-corrected auto-bicoherence maps" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Left: 16-channel ECE × 18-coil cross-coherence matrix localizing core electron-temperature fluctuations. Right: Index-corrected squared auto-bicoherence maps across ECH+NBI and NBI-only phases for discharges #88653 and #88654.
</div>
