---
layout: page
title: Tags
excerpt: "An archive of posts sorted by tag."
---

{% assign sorted_tags = site.tags | sort %}

<ul class="tag-list tag-index">
  {% for tag in sorted_tags %}<li><a href="#{{ tag[0] | slugify }}">{{ tag[0] }} <span>{{ tag[1].size }}</span></a></li>{% endfor %}
</ul>

{% for tag in sorted_tags %}
<section class="tag-section">
  <h2 id="{{ tag[0] | slugify }}">{{ tag[0] }}</h2>
  {% assign tag_posts = tag[1] %}
  {% include post-list.html posts=tag_posts %}
</section>
{% endfor %}
