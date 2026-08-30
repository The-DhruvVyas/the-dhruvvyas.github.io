---
layout: page
title: Dhruv Vyas
---

Embedded systems engineer working across firmware, electronics,
embedded Linux, and device communication.

This site is a working notebook. It contains project records, implementation
notes, debugging observations, and explanations written after the work is done.

## Current areas of work

- Microcontroller firmware with ESP32, ESP-IDF, C, and C++
- Embedded Linux, Yocto, BitBake, and ARM platforms
- Bluetooth Classic, BLE, UART, SPI, I2C, CAN, and RF
- Audio systems, connected devices, and hardware debugging

## Notebook

{% assign recent_posts = site.posts | slice: 0, 5 %}
<ul class="post-list-simple">
{% for post in recent_posts %}
  <li>
    <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%Y-%m-%d" }}</time>
    <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
  </li>
{% endfor %}
</ul>

[All notes]({{ '/blog/' | relative_url }}) · [Project index]({{ '/projects/' | relative_url }})
