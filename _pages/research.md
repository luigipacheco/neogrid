---
layout: default
title: Research
permalink: /research/
---
<h1 class="post-title">Research</h1>

<p class="tagline">My research at the <a href="https://interactive-machines-lab.github.io/website-iml/">Interactive Machines Lab</a> (Florida Atlantic University) looks at how designers, artists and students can work with industrial robots without specialist training. I build open-source tools that bring robot control, sensors and fabrication into Blender, and test them in workshops and fabrication projects.</p>

<div class="project-grid">
  {%- assign research_posts = site.posts | where_exp: "p", "p.archived != true" | where_exp: "p", "p.categories contains 'research'" -%}
  {%- for post in research_posts -%}
  <a class="project-card" data-category="{{ post.categories | join: ' ' }}" href="{{ post.url | relative_url }}">
    {%- if post.thumbnail contains "://" -%}{%- assign thumb = post.thumbnail -%}{%- else -%}{%- assign thumb = post.thumbnail | prepend: "/" | relative_url -%}{%- endif %}
    <img src="{{ thumb }}" alt="{{ post.title }}" loading="lazy">
    <span class="project-caption">{{ post.caption | default: post.title }}</span>
  </a>
  {%- endfor -%}
</div>

<h2 class="section-title">Talks</h2>

<div class="post" markdown="1">
- **Control Industrial Robots in Blender: Animaquina** · Addidex Connect 2026, the Netherlands · [Video](https://www.youtube.com/watch?v=bX_wFhfNOIo&t=28s)
- **From Pen Plotters to Robots: Geometry Nodes for Parametric Toolpathing** · Blender Conference 2025, Amsterdam · [Talk page](https://conference.blender.org/2025/presentations/3958/)
</div>
