---
permalink: /
title: "About me"
author_profile: true
---

I am a PhD candidate in Statistics at Harvard University, advised by Lucas Janson and José Zubizarreta. My research interests include statistical machine learning and causal inference.

You can find more information in my [CV]({{ "/files/Nathan-Cheng-CV.pdf" | relative_url }}).

## Publications

{% for publication in site.data.publications %}
{% assign highlight_author = publication.highlight_author | default: site.author.name %}
<div class="publication">
  <p>
    <strong>{{ publication.title | escape }}</strong><br>
    <span class="publication__authors">
      {%- for author in publication.authors -%}
        {%- if author == highlight_author -%}
          <strong>{{ author | escape }}</strong>
        {%- else -%}
          {{ author | escape }}
        {%- endif -%}
        {%- unless forloop.last %}, {% endunless -%}
      {%- endfor -%}
    </span><br>
    <em>{{ publication.publication | escape }}</em>{% if publication.publication_details %}, {{ publication.publication_details | escape }}{% endif %} ({{ publication.year }}).{% if publication.note %} {{ publication.note | escape }}{% endif %}<br>
    <a href="{{ publication.paper_url | escape }}">Paper</a>{% if publication.code_url and publication.code_url != empty %} &middot; <a href="{{ publication.code_url | escape }}">Code</a>{% endif %}
  </p>
</div>
{% endfor %}
