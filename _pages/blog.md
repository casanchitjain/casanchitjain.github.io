---
layout: archive
title: "Blog"
permalink: /blog/
author_profile: true
sitemap: false # remove once the first post is published
description: "Weekly notes by Sanchit Jain on finance research and what it means for regulation in India."
---

Weekly notes on finance research: a regulatory question, what a paper finds, and whether it carries to India.

{% include base_path %}
{% for post in site.posts %}
  {% include archive-single.html %}
{% endfor %}
