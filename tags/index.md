---
layout: page
title: Tags
excerpt: "An archive of posts sorted by tag."
---

{% assign sorted_tags = site.tags | sort %}
{% for tag in sorted_tags %}
<section class="tag-section">
  <h2 class="tag-name" id="{{ tag[0] | slugify }}">{{ tag[0] }}</h2>
  <ul class="tag-posts">
    {% for post in tag[1] %}<li><a href="{{ post.url | relative_url }}">{{ post.title }}</a> <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%Y" }}</time></li>{% endfor %}
  </ul>
</section>
{% endfor %}
