---
layout: page_es
title: Procesamiento de Señales de Plasma de Código Abierto
description: Estimadores de bicoherencia con corrección de índices, herramientas NUDFT poloidales y parche para jpack v0.9.7 en Python.
img: assets/img/projects/heliotron_j_bicoherence.png
importance: 4
category: Ingeniería
lang: es
permalink: /es/projects/jpack_bicoherence/
alt_url: /projects/jpack_bicoherence/
---

Junto con mi tesis en Heliotron J, empaqueté módulos reutilizables en Python de bajas dependencias (`numpy`, `scipy`) para física de plasmas de confinamiento magnético y análisis general de series temporales en [Analysis-of-MHD-oscillations-at-Heliotron-J-with-Python-](https://github.com/Kevin-Rishor/Analysis-of-MHD-oscillations-at-Heliotron-J-with-Python-).

### Módulos y Contribuciones

- **Parche de Bicoherencia para `jpack` v0.9.7 (`jpack_contribution/`)**: Identifiqué y corregí un desplazamiento de 1 bin por `np.roll` en la indexación de frecuencias de `abicoh2`, `xbicoh2` y `xbispct` dentro de `libana_signal.py` de `jpack` (Universidad de Kioto), acompañado de un `diff` unificado respecto a v0.9.6 y una suite independiente de 5 pruebas unitarias.
- **Autobicoherencia con Corrección de Índices (`analysis/common/abicoh2_corrected.py`)**: Estimador limpio de autobicoherencia que impone indexación explícita `k1 + k2` y `detrend=False`, validado con 5 pruebas unitarias analíticas y sintéticas.
- **NUDFT de Número de Modo Poloidal (`Code/hjmag_poloidal.py`)**: Estimador por transformada discreta de Fourier no uniforme para arreglos de sondas magnéticas espaciados irregularmente, que evalúa la concentración circular de modo único (`r_circ`) junto con diagnósticos de falsos positivos por Monte Carlo.
- **Utilidades Tiempo-Frecuencia y Calibración (`analysis/common/mhd_common.py`, `analysis/utils/heliotron_j_ece.py`)**: Transformada continua de ondículas de Morlet, filtro pasa-banda de Bessel con demodulación de envolvente de Hilbert, corrección de tamaño muestral efectivo de Bartlett y mapeo de radio menor normalizado (`ρ`) para los 16 canales ECE de Heliotron J.
