---
layout: page
title: People
permalink: /people/
---

CSEP is an international collaboration of earth scientists that share a common goal of understanding the predictability of earthquakes. The CSEP community works together to devise prospective earthquake forecasting experiments to assess hypotheses about natural earthquake processes. The following people have an active role in current CSEP activities:

<div class="people-list">
  {% for person in site.data.people %}
    <div class="person-card">
      <img src="{{ person.image | relative_url }}" alt="{{ person.name }}" />
      <div>
        <h3>{{ person.name }}</h3>
        <p>{{ person.role }}</p>
        <p>{{ person.contact }}</p>
      </div>
    </div>
  {% endfor %}
</div>
