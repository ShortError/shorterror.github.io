---
layout: page
---

{% comment %}
Add your introduction under the heading below, for example:
who you are, your skills, or what you are currently working on.
{% endcomment %}

<section class="intro">
  <h1>Welcome to my personal website.</h1>
</section>

<div class="section-head">
  <h2>Recent posts</h2>
  <a href="{{ '/blog/' | relative_url }}">All posts</a>
</div>

{% include post-list.html limit=3 %}
