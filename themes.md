---
layout: page
title: Thèmes
permalink: /themes/
description: Les billets du blog classés par thème.
---

{% for theme in site.themes %}
{% assign posts = site.categories[theme] %}
{% if posts %}
<h3 id="{{ theme | slugify }}">{{ theme }}</h3>
<ul>
  {% for post in posts %}
  <li><a href="{{ post.url | relative_url }}">{{ post.title }}</a> <small>{{ post.date | date: "%d/%m/%Y" }}</small></li>
  {% endfor %}
</ul>
{% endif %}
{% endfor %}
