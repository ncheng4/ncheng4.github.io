---
permalink: /
title: "About me"
author_profile: true
---

I am a PhD candidate in Statistics at Harvard University, advised by Lucas Janson and José Zubizarreta. My research interests include statistical machine learning and causal inference.

You can find more information in my [CV]({{ "/files/Nathan-Cheng-CV.pdf" | relative_url }}).

{% assign current_research = site.data.publications | where: "current_research", true %}
{% if current_research.size > 0 %}
## Current research

{% for publication in current_research %}
{% include publication.html publication=publication %}
{% endfor %}
{% endif %}

## Other publications

{% for publication in site.data.publications %}
{% unless publication.current_research %}
{% include publication.html publication=publication %}
{% endunless %}
{% endfor %}

<nav aria-label="More pages">
  <a class="btn btn--inverse" href="{{ '/talks/' | relative_url }}">Talks and Presentations</a>
  <a class="btn btn--inverse" href="{{ '/teaching/' | relative_url }}">Teaching</a>
</nav>
