---
layout: about
title: About
permalink: /
lang: en
alt_url: /es/
subtitle: Engineering Physics Licentiate Student at <a href="https://www.tec.ac.cr/">Tecnológico de Costa Rica (TEC)</a> · Student Research Assistant at <a href="https://www.tec.ac.cr/equipo-laboratorio-plasmas-energia-fusion-aplicaciones">PlasmaLabTEC</a>

profile:
  align: right
  image: heliotron_j_3.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>PlasmaLabTEC, School of Physics</p>
    <p>Costa Rica Institute of Technology</p>
    <p>Cartago, Costa Rica</p>

selected_papers: false # rendered manually below so the email icon passes through al_email_protect_html
social: false # rendered manually below so the email icon passes through al_email_protect_html

announcements:
  enabled: false # rendered manually below to keep layout order
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

I am an Engineering Physics student at the **Costa Rica Institute of Technology (Tecnológico de Costa Rica, TEC)** working at the intersection of experimental and computational plasma physics. My research spans magnetically confined fusion plasmas in stellarators/heliotrons and atmospheric-pressure plasma applications.

Since August 2022, I have been a Student Research Assistant at the **Plasma Laboratory for Fusion Energy and Applications (PlasmaLabTEC)**. There, I execute experimental protocols and statistical diagnostics on **Stellarator SCR-1** (the only stellarator in Latin America) using Langmuir probes, and contribute to experimental **Plasma-Activated Water (PAW)** sterilization protocols in collaboration with the **IAEA** and the **National Children's Hospital of Costa Rica**, where I helped to plan and execute three undergraduate theses.

From August to October 2026, I completed a research exchange at the **Heliotron J Group, Institute of Advanced Energy (IAE), Kyoto University** (Uji, Japan), supervised by Prof. Shigeru Inagaki. As part of my Licentiate thesis, I developed an open-source Python analysis framework for Mirnov-coil and 16-channel ECE fluctuation diagnostics to characterize energetic-particle-driven MHD oscillations, radial localization, and nonlinear wave-wave coupling.

I also serve as Vice-chair (and previously Chair) of the **IEEE Nuclear and Plasma Sciences Society (NPSS) TEC Student Branch Chapter**, promoting collaboration and networking in nuclear and plasma sciences across Costa Rica and Latin America. Feel free to explore my [projects](/projects/), [publications](/publications/), and [CV](/cv/).

<div class="clearfix"></div>

<h2>
  <a href="{{ '/news/' | relative_url }}" style="color: inherit">News</a>
</h2>
{% include news.liquid limit=true %}

<h2>
  <a href="{{ '/publications/' | relative_url }}" style="color: inherit">Selected Publications</a>
</h2>
{% include selected_papers.liquid %}

<div class="social">
  <div class="contact-icons">
    {% capture social_html %}{% social_links %}{% endcapture -%}
    {{-
      social_html
      | replace: " title='Email'", ''
      | replace: "title='Cv pdf'", "title='CV PDF'"
      | replace: "title='Github username'", "title='GitHub'"
      | replace: "title='Linkedin username'", "title='LinkedIn'"
      | replace: "title='Orcid id'", "title='ORCID'"
      | al_email_protect_html
      | replace: 'class="al-email-protect "', 'class="al-email-protect" title="Email"'
    -}}
  </div>

  <div class="contact-note">{{ site.contact_note }}</div>
</div>
