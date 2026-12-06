---
layout: page
title: All Posts
permalink: /posts/
poster:
  header: DISPATCHES
  subhead: ALL POSTS
---

<ul class="post-archive">
{%- for post in site.posts %}
  <li><a href="{{ post.url | relative_url }}"><time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%b %-d, %Y" }}</time> {{ post.title | escape }}</a></li>
{%- endfor %}
</ul>
