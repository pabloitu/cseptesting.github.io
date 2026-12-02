---
title: News
permalink: /news/
---

<ul class="dated">
{% for p in site.posts %}
  <li><time>{{ p.date | date: '%-d %B %Y' }}</time><a href="{{ p.url | relative_url }}">{{ p.title }}</a></li>
{% endfor %}
</ul>
