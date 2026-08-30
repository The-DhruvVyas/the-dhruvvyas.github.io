---
layout: page
title: Blog
permalink: /blog/
---

<!-- # Blog -->

Notes, tutorials, experiments and things I'm learning
while working with embedded systems and electronics.

{% for post in site.posts %}
## [{{ post.title }}]({{ post.url | relative_url }})

{{ post.excerpt }}

<small>{{ post.date | date: "%B %d, %Y" }}</small>

---
{% endfor %}