---
layout: page
permalink: /news/
title: News
nav: false
---

{% assign news = site.news | sort: 'date' | reverse %}
<ul class="news-archive">
  {% for item in news %}
    {% assign summary = item.summary | default: item.description | default: item.excerpt %}
    <li>
      <a class="news-archive-link" href="{{ item.url | relative_url }}" aria-labelledby="news-title-{{ forloop.index }}">
        <h2 id="news-title-{{ forloop.index }}" class="news-archive-title">{{ item.title | escape }}</h2>
        <p class="news-archive-summary">{{ summary | markdownify | strip_html | normalize_whitespace | truncatewords: 55 | escape_once }}</p>
        <time class="news-archive-date" datetime="{{ item.date | date_to_xmlschema }}">{{ item.date | date: '%B %-d, %Y' }}</time>
      </a>
    </li>
  {% endfor %}
</ul>
