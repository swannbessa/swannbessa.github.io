---
layout: default
title: Blog
permalink: /blog/
---

# Blog

<ul class="post-list">
  <!-- the e-means posts live on e-means.github.io; listed here as links, newest first (2026-12-03) -->
  <li>
    <a href="{{ '/cwa/' | relative_url }}">CwA: Cluster with Auctions for Vector Search</a>
    <time datetime="2026-12-04">Dec 4, 2026</time>
  </li>
  <li>
    <a href="https://e-means.github.io/balanced.html">e-means-balanced: lightning fast balanced clustering&nbsp;&#8599;</a>
    <time datetime="2026-11-26">Nov 26, 2026</time>
  </li>
  <li>
    <a href="https://e-means.github.io/">e-means: outperforming k-means in 1/10th the epochs&nbsp;&#8599;</a>
    <time datetime="2026-11-03">Nov 3, 2026</time>
  </li>
  {% for post in site.posts %}
  <li>
    <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%b %-d, %Y" }}</time>
  </li>
  {% endfor %}
</ul>
