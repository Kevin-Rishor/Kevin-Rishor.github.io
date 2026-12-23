---
layout: page
title: Projects
permalink: /projects/
lang: en
alt_url: /es/projects/
description: Research and engineering projects in nuclear fusion, atmospheric plasmas, and scientific computing.
nav: true
nav_order: 3
display_categories: [Research, Engineering]
horizontal: false
---

<!-- pages/projects.md -->
<div class="projects">
{% assign empty_array = '' | split: ',' %}
{% assign lang_projects = empty_array %}
{% for project in site.projects %}
  {% assign p_lang = project.lang | default: 'en' %}
  {% if p_lang == 'en' %}
    {% assign lang_projects = lang_projects | push: project %}
  {% endif %}
{% endfor %}

{% if site.enable_project_categories and page.display_categories %}
  <!-- Display categorized projects -->
{% for category in page.display_categories %}
  <a id="{{ category | slugify }}" href=".#{{ category | slugify }}">
    <h2 class="category">{{ category }}</h2>
  </a>
  {% assign categorized_projects = lang_projects | where: "category", category %}
  {% assign sorted_projects = categorized_projects | sort: "importance" %}
  <!-- Generate cards for each project -->
  {% if page.horizontal %}
  <div class="container">
    <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_projects %}
      {% include projects_horizontal.liquid %}
    {% endfor %}
    </div>
  </div>
  {% else %}
  <div class="row row-cols-1 row-cols-md-3">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
  {% endif %}
  {% endfor %}

{% else %}

<!-- Display projects without categories -->

{% assign sorted_projects = lang_projects | sort: "importance" %}

  <!-- Generate cards for each project -->

{% if page.horizontal %}

  <div class="container">
    <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_projects %}
      {% include projects_horizontal.liquid %}
    {% endfor %}
    </div>
  </div>
  {% else %}
  <div class="row row-cols-1 row-cols-md-3">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
  {% endif %}
{% endif %}
</div>
