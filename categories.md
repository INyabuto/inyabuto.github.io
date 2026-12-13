---
layout: page
title: Categories
permalink: /categories/
---

{% assign categories = site.categories | sort %}
{% for category in categories %}
  <h2 id="{{ category[0] | append: '-ref' }}">{{ category[0] }} ({{ category[1].size }})</h2>
  <ul class="minimal-post-list">
    {% for post in category[1] %}
      <li>
        <a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a>
        <span class="post-meta" style="font-size: 0.8em; color: var(--text-muted, #8b949e);"> - {{ post.date | date: "%B %-d, %Y" }}</span>
      </li>
    {% endfor %}
  </ul>
{% endfor %}
