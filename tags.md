---
layout: page
title: Tags
description: Posts by topic.
background: '/assets/background_test.png'
permalink: /tags/
---
{% comment %}Collect tag names and sort them case-insensitively.{% endcomment %}
{% assign tag_names = "" | split: "" %}
{% for t in site.tags %}{% assign tag_names = tag_names | push: t[0] %}{% endfor %}
{% assign tag_names = tag_names | sort_natural %}
<p>Browse <a href="{{ '/posts/' | relative_url }}">all posts by date</a>.</p>
<p>{% for name in tag_names %}<a href="#{{ name | slugify }}">{{ name }}&nbsp;({{ site.tags[name].size }})</a>{% unless forloop.last %} · {% endunless %}{% endfor %}</p>
{% for name in tag_names %}
  <h3 id="{{ name | slugify }}">{{ name }}</h3>
  <ul>
    {% for post in site.tags[name] %}
      <li>{{ post.date | date: "%Y-%m-%d" }} · <a href="{{ post.url | relative_url }}">{{ post.title }}</a></li>
    {% endfor %}
  </ul>
{% endfor %}
