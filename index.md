---
layout: default
---
<section>
  <div class="filter-buttons" role="group" aria-label="Filter projects">
    <button class="filter-button is-active" data-category="all">All</button>
    <button class="filter-button" data-category="projects">Projects</button>
    <button class="filter-button" data-category="research">Research</button>
    <button class="filter-button" data-category="workshops">Workshops</button>
  </div>
  <div class="project-grid">
    {%- assign visible_posts = site.posts | where_exp: "p", "p.archived != true" -%}
    {%- for post in visible_posts -%}
    <a class="project-card{% if post.hide_in_all %} is-hidden{% endif %}" data-category="{{ post.categories | join: ' ' }}"{% if post.hide_in_all %} data-hide-in-all{% endif %} href="{{ post.url | relative_url }}">
      {%- if post.thumbnail contains "://" -%}{%- assign thumb = post.thumbnail -%}{%- else -%}{%- assign thumb = post.thumbnail | prepend: "/" | relative_url -%}{%- endif %}
      <img src="{{ thumb }}" alt="{{ post.title }}" loading="lazy">
      <span class="project-caption">{{ post.caption | default: post.title }}</span>
    </a>
    {%- endfor -%}
  </div>
</section>
