---
layout: page_es
title: Análisis MHD en Heliotron J
description: Flujo automatizado en Python para caracterizar oscilaciones MHD, localización ECE y acoplamiento no lineal onda-onda en la Universidad de Kioto.
img: assets/img/projects/heliotron_j_mode_map.png
importance: 1
category: Investigación
lang: es
permalink: /es/projects/heliotron_j_mhd/
alt_url: /projects/heliotron_j_mhd/
related_publications: true
---

Realizado durante mi pasantía de investigación en el **Grupo Heliotron J del Instituto de Energía Avanzada (IAE), Universidad de Kioto** (Uji, Japón; agosto–octubre de 2026) bajo la supervisión del Prof. Shigeru Inagaki, en colaboración con **PlasmaLabTEC** (Dr. Iván Vargas Blanco y M.Sc. Ricardo Solano Piedra). Este trabajo conforma mi tesis de Licenciatura en Ingeniería Física, _Analysis of magnetohydrodynamic oscillations at Heliotron J with Python_ {% cite rishor2026heliotron_thesis_es --file papers_es %}.

- **Código y Resultados Reproducibles**: [Repositorio en GitHub](https://github.com/Kevin-Rishor/Analysis-of-MHD-oscillations-at-Heliotron-J-with-Python-)
- **Manuscrito de Tesis**: [Thesis.pdf (GitHub)](https://github.com/Kevin-Rishor/Analysis-of-MHD-oscillations-at-Heliotron-J-with-Python-/blob/main/Thesis.pdf)

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/heliotron_j_locations.png" title="Sistemas de calentamiento y disposición de diagnósticos en Heliotron J" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Sistemas de calentamiento (ECH, NBI, ICRF) y disposición de los diagnósticos principales de Heliotron J, incluyendo los arreglos de bobinas de Mirnov toroidales y poloidales (MP1–MP4, PMP1–PMP14) y el radiómetro ECE de 16 canales.
</div>

### Hallazgos Principales

1. **Identificación Automatizada de Modos y Estructura Espacial**: En dos descargas pareadas (`#88653` y `#88654`, `fs = 1.0 MHz`) que abarcan fases de solo ECH, ECH+NBI y solo NBI, el flujo aísla un modo propio de Alfvén inducido por beta/partículas energéticas (BAE/EPM) dominante en **~86–90 kHz** y una fluctuación auxiliar en **40–50 kHz**. La transformada discreta de Fourier no uniforme (NUDFT) de un solo modo sobre el arreglo semicircular inferior `PMP1–PMP14` resuelve **`m = +3`** (`r_circ = 0.88–0.90`) para el modo primario, mientras que el ajuste toroidal obtiene **`n = -1 mod 4`**, documentando rigurosamente la fuga espectral por cobertura parcial y por qué el número poloidal del modo secundario permanece sin resolver.
2. **Localización Radial y Transitorios tras el Apagado de ECH**: La radiometría ECE de 16 canales (`ECE1FAST`–`ECE16FAST`), mapeada mediante la calibración TRAVIS X2 y correlacionada con las 18 bobinas magnéticas, localiza fluctuaciones de temperatura electrónica en el núcleo alrededor de **`ECE12FAST` (`ρ ≈ 0.47`)** y **`ECE13FAST` (`ρ ≈ 0.29`)**. Tras apagar ECH, los pulsos térmicos en banda base (`0.35–2.2 kHz`) se propagan de forma reproducible hacia el exterior (`+47.4 µs` en `#88653`, `+54.8 µs` en `#88654`), mientras que la frecuencia del modo secundario desciende cerca de `10 kHz`.
3. **Bicoherencia Calibrada con Señales Sustitutas**: Al extender la autobicoherencia a ventanas estacionarias completas de `32.1 ms` en ECH+NBI (extrapolación asintótica `1/K`) frente a **500 señales sustitutas con fase aleatorizada de Fourier** y control de multiplicidad Bonferroni/FDR-BH, se confirma y replica el acoplamiento autoarmónico primario `(87.9 + 87.9) → 175.8 kHz` en ambas descargas, manteniendo las tríadas fuera de la diagonal no confirmadas como estrictamente exploratorias.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/projects/heliotron_j_mode_map.png" title="Mapa espacial 2D de modos MHD para la descarga #88653" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Esquema ecuatorial y poloidal de la estructura modal para la descarga #88653 de Heliotron J, mostrando el modo primario resuelto (<code>m = +3</code>, <code>n = -1 mod 4</code>) junto con la región pico de ECE en el núcleo (<code>ρ ≈ 0.29–0.47</code>).
</div>

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/projects/heliotron_j_ece_radial.png" title="Matriz de localización radial ECE de 16 canales" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="lazy" path="assets/img/projects/heliotron_j_bicoherence.png" title="Mapas de autobicoherencia con corrección de índices" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Izquierda: matriz de coherencia cruzada entre 16 canales ECE y 18 bobinas magnéticas que localiza las fluctuaciones de temperatura electrónica en el núcleo. Derecha: mapas de autobicoherencia cuadrada con corrección de índices durante las fases ECH+NBI y solo NBI en las descargas #88653 y #88654.
</div>
