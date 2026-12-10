---
layout: page
permalink: /tools/
title: Tools
description: "Apps and toolkits for research, learning and everyday life."
nav: true
nav_order: 4
dropdown: true
dropdown_landing: true
children:
    - title: All tools
      permalink: /tools/
    - title: Legible
      permalink: https://claude.ai/artifact/Km1D6F4HM5kWYPUHdXxLjt
    - title: Locus Libri
      permalink: /locuslibri/
    - title: Cuéntalo
      permalink: /cuentalo/
    - title: Hitchin Genealogy Tree
      permalink: /hitchintree/
    - title: Safe Zones
      permalink: https://claude.ai/artifact/2fBHtEWdNSauc64nRok48d
    - title: Movement Certificates
      permalink: https://claude.ai/artifact/DaHRbHW7P5AJac3srjKGUB
---

In 2026, I began developing apps and toolkits for academics and the wider community. Some support research and learning; others help us organise books, tell stories and explore the connections between people. This page brings them together with earlier interactive resources, including the Hitchin Genealogy Tree.

<div class="tools-grid">
{% for tool in site.data.tools %}
  <article class="tool-card{% if forloop.first %} tool-card-featured{% endif %}" id="{{ tool.id }}" aria-labelledby="{{ tool.id }}-title">
    <div class="tool-card-heading">
      {% if tool.logo %}
      <img class="tool-logo" src="{{ tool.logo | relative_url }}" alt="{{ tool.logo_alt | escape }}" width="60" height="60" loading="lazy">
      {% else %}
      <span class="tool-monogram" aria-hidden="true">{{ tool.monogram }}</span>
      {% endif %}
      <div>
        <p class="tool-category">{{ tool.category }}</p>
        <h2 id="{{ tool.id }}-title">{{ tool.title }}</h2>
      </div>
    </div>
    {% if tool.collaborators %}<p class="tool-credit">{{ tool.collaborators }}</p>{% endif %}
    <p class="tool-summary">{{ tool.summary }}</p>
    {% if tool.availability %}<p class="tool-access">{{ tool.availability }}</p>{% endif %}
    {% if tool.image %}
    <figure class="tool-preview">
      <a href="{{ tool.image | relative_url }}" aria-label="View larger image: {{ tool.title | escape }}">
        <img src="{{ tool.image | relative_url }}" alt="{{ tool.image_alt | escape }}" loading="lazy" decoding="async">
      </a>
      {% if tool.image_caption %}<figcaption>{{ tool.image_caption }}</figcaption>{% endif %}
    </figure>
    {% endif %}
    {% if tool.url or tool.arxiv or tool.github or tool.slides %}
    <div class="tool-actions" aria-label="{{ tool.title | escape }} links">
      {% if tool.url %}<a class="tool-button tool-button-primary" href="{% if tool.url contains '://' %}{{ tool.url }}{% else %}{{ tool.url | relative_url }}{% endif %}">{{ tool.open_label | default: 'Open tool' }}<span class="sr-only">: {{ tool.title }}</span></a>{% endif %}
      {% if tool.arxiv %}<a class="tool-button" href="{{ tool.arxiv }}">arXiv<span class="sr-only">: {{ tool.title }}</span></a>{% endif %}
      {% if tool.github %}<a class="tool-button" href="{{ tool.github }}">GitHub<span class="sr-only">: {{ tool.title }}</span></a>{% endif %}
      {% if tool.slides %}<a class="tool-button" href="{{ tool.slides }}">Slides<span class="sr-only">: {{ tool.title }}</span></a>{% endif %}
    </div>
    {% endif %}
    {% if tool.access %}<p class="tool-access tool-access-note">{{ tool.access }}</p>{% endif %}
    <details class="tool-details">
      <summary><span class="tool-details-closed">About this tool</span><span class="tool-details-open">Show less</span><span class="sr-only">: {{ tool.title }}</span></summary>
      <div class="tool-details-content">
        <p>{{ tool.description }}</p>
      </div>
    </details>
  </article>
{% endfor %}
</div>
