---
layout: archive
title: "Sitemap"
permalink: /sitemap/
author_profile: true
---

{% include base_path %}

A concise list of public pages on this site. An XML version is available at [sitemap.xml]({{ base_path }}/sitemap.xml).

<h2>Pages</h2>

- [Home]({{ base_path }}/)
- [CV]({{ base_path }}/cv/)
- [Publications]({{ base_path }}/publications/)
- [Private Life]({{ base_path }}/private-life/)
- [Sitemap]({{ base_path }}/sitemap/)

<h2>Publications</h2>

{% for post in site.publications reversed %}
  {% include archive-single.html %}
{% endfor %}
