---
layout: page
title: Blog
permalink: /blog/
---

<h1>Blog Posts</h1>

<ul class="post-list-simple">
{% for post in site.posts %}
  <li>
    <span>{{ post.date | date: "%d %b %Y" }}</span>
    » <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
  </li>
{% endfor %}
</ul>