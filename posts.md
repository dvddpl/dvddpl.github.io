---
layout: page
title: Posts
description: All posts, newest first.
background: '/assets/background_test.png'
permalink: /posts/
---
{% assign by_year = site.posts | group_by_exp: "p", "p.date | date: '%Y'" %}
<p>Browse by <a href="{{ '/tags/' | relative_url }}">tag</a> · Jump to: {% for y in by_year %}<a href="#{{ y.name }}">{{ y.name }}</a>{% unless forloop.last %} · {% endunless %}{% endfor %}</p>
{% for y in by_year %}
  <h3 id="{{ y.name }}">{{ y.name }} ({{ y.items.size }})</h3>
  <ul>
    {% for post in y.items %}
      <li>{{ post.date | date: "%b %d" }} · <a href="{{ post.url | relative_url }}">{{ post.title }}</a></li>
    {% endfor %}
  </ul>
{% endfor %}
