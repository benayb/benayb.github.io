---
layout: default
title: Blog
---
<div class="page">
<h1 class="page-title">Blog</h1>
{% if site.posts.size > 0 %}
{% for post in site.posts %}
<article class="item">
  <h3><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h3>
  <p class="meta">{{ post.date | date: "%-d %B %Y" }}</p>
  {% if post.excerpt %}<p>{{ post.excerpt | strip_html | truncate: 180 }}</p>{% endif %}
</article>
{% endfor %}
{% else %}
<p class="empty">No posts yet.</p>
{% endif %}
</div>
