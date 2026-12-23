---
layout: about
title: Sobre mí
permalink: /es/
lang: es
alt_url: /
subtitle: Estudiante de Licenciatura en Ingeniería Física en el <a href="https://www.tec.ac.cr/">Tecnológico de Costa Rica (TEC)</a> · Asistente de Investigación Estudiantil en <a href="https://www.tec.ac.cr/equipo-laboratorio-plasmas-energia-fusion-aplicaciones">PlasmaLabTEC</a>

profile:
  align: right
  image: heliotron_j_3.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>PlasmaLabTEC, Escuela de Física</p>
    <p>Tecnológico de Costa Rica</p>
    <p>Cartago, Costa Rica</p>

selected_papers: false # rendered manually below using papers_es
social: false # rendered manually below with email protection and without EN CV PDF

announcements:
  enabled: false # rendered manually below to keep layout order
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true
  limit: 3
---

Soy estudiante de Ingeniería Física en el **Tecnológico de Costa Rica (TEC)** y trabajo en la intersección entre la física de plasmas experimental y computacional. Mi investigación abarca tanto plasmas de fusión por confinamiento magnético en stellarators/heliotrones como aplicaciones de plasmas a presión atmosférica.

Desde agosto de 2022, soy Asistente de Investigación Estudiantil en el **Laboratorio de Plasmas para Energía de Fusión y Aplicaciones (PlasmaLabTEC)**. Allí ejecuto protocolos experimentales y análisis estadístico de diagnósticos en el **Stellarator SCR-1** (el único stellarator en América Latina) mediante sondas de Langmuir, y contribuyo en protocolos experimentales de esterilización con **Agua Activada por Plasma (PAW)** en colaboración con el **OIEA (IAEA)** y el **Hospital Nacional de Niños de Costa Rica**, donde ayudé a planificar y ejecutar tres tesis de licenciatura.

De agosto a octubre de 2026 realicé una pasantía de investigación en el **Grupo Heliotron J del Instituto de Energía Avanzada (IAE), Universidad de Kioto** (Uji, Japón), supervisado por el Prof. Shigeru Inagaki. Como parte de mi tesis de licenciatura, desarrollé un flujo de análisis en Python de código abierto para diagnósticos de fluctuaciones con bobinas de Mirnov y radiometría ECE de 16 canales, con el fin de caracterizar oscilaciones magnetohidrodinámicas (MHD) impulsadas por partículas energéticas, su localización radial y el acoplamiento no lineal onda-onda.

También me desempeño como Vicepresidente (y anteriormente Presidente) del **Capítulo Estudiantil de la IEEE Nuclear and Plasma Sciences Society (NPSS) en el TEC**, promoviendo la colaboración y el contacto académico en ciencias nucleares y de plasmas en Costa Rica y América Latina. Puede explorar mis [proyectos](/es/projects/), [publicaciones](/es/publications/) y [CV](/es/cv/).

<div class="clearfix"></div>

<h2>
  <a href="{{ '/es/news/' | relative_url }}" style="color: inherit">Noticias</a>
</h2>
{% include news.liquid limit=true %}

<h2>
  <a href="{{ '/es/publications/' | relative_url }}" style="color: inherit">Publicaciones Seleccionadas</a>
</h2>
<div class="publications">
  {% bibliography --file papers_es --group_by none --query @*[selected=true]* %}
</div>

<div class="social">
  <div class="contact-icons">
    {% assign email_parts = site.data.socials.email | split: '@' %}
    {% if site.protect_email and site.plugins contains 'al_email_protect' %}
      <a href="#" class="al-email-protect" data-eu="{{ email_parts[0] }}" data-ed="{{ email_parts[1] }}" title="Correo electrónico"
        ><i class="fa-solid fa-envelope"></i
      ></a>
    {% else %}
      <a href="mailto:{{ site.data.socials.email }}" title="Correo electrónico"><i class="fa-solid fa-envelope"></i></a>
    {% endif %}
    {% if site.data.socials.github_username %}
      <a href="https://github.com/{{ site.data.socials.github_username }}" title="GitHub" rel="external nofollow noopener" target="_blank"
        ><i class="fa-brands fa-github"></i
      ></a>
    {% endif %}
    {% if site.data.socials.linkedin_username %}
      <a href="https://www.linkedin.com/in/{{ site.data.socials.linkedin_username }}" title="LinkedIn" rel="external nofollow noopener" target="_blank"
        ><i class="fa-brands fa-linkedin"></i
      ></a>
    {% endif %}
    {% if site.data.socials.orcid_id %}
      <a href="https://orcid.org/{{ site.data.socials.orcid_id }}" title="ORCID" rel="external nofollow noopener" target="_blank"
        ><i class="ai ai-orcid"></i
      ></a>
    {% endif %}
  </div>

  <div class="contact-note">{{ site.data.i18n.es.contact_note }}</div>
</div>
