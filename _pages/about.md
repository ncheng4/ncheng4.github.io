---
permalink: /
title: "About me"
author_profile: true
---

I am a PhD student in Statistics at Harvard University, advised by Lucas Janson and José Zubizarreta. My research interests include statistical machine learning and causal inference.

You can find more information in my [CV]({{ "/files/Nathan-Cheng-CV.pdf" | relative_url }}).

## Publications

{% for publication in site.data.publications %}
<div class="publication">
  <p>
    <strong>{{ publication.title }}</strong><br>
    {{ publication.authors }} ({{ publication.year }}).<br>
    <em>{{ publication.publication }}</em><br>
    <a href="{{ publication.paper_url }}">Paper</a>{% if publication.code_url %} &middot; <a href="{{ publication.code_url }}">Code</a>{% endif %}
  </p>
</div>
{% endfor %}
