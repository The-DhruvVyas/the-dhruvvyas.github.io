---
layout: page
title: Notebook
permalink: /blog/
---

Technical notes from projects, experiments, failures, and investigations.
Entries are listed by publication date.

<ul class="post-list-simple">
{% for post in site.posts %}
  <li>
    <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%Y-%m-%d" }}</time>
    <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
  </li>
{% endfor %}
</ul>
