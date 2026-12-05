---
layout: archive
title: "Sitemap"
permalink: /sitemap/
author_profile: true
---

{% include base_path %}

A list of all the pages found on the site.

<h2>Pages</h2>
{% include archive-pages.html %}

{% for collection in site.collections %}
{% unless collection.output == false or collection.label == "posts" %}
  <h2>{{ collection.label }}</h2>
  {% for post in collection.docs %}
    {% include archive-single.html %}
  {% endfor %}
{% endunless %}
{% endfor %}
