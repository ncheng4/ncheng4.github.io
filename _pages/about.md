---
permalink: /
title: "About me"
author_profile: true
---

I am a fifth-year PhD candidate in the Department of Statistics at Harvard University, advised by Professors [Lucas Janson](https://lucasjanson.github.io/) and [José Zubizarreta](https://jrzubizarreta.com/). I am supported by an NSF Graduate Research Fellowship. I am broadly interested in challenges in selective inference and causal inference. In particular, I am interested in developing adaptive statistical methods and methods for adaptive experimental settings.

Prior to my PhD, I was an associate computational biologist in the [Finucane Lab](https://www.finucanelab.org/) at the Broad Institute of MIT and Harvard. In 2019, I earned degrees in mathematics and computer science at the University of California, Berkeley. Outside of work, I enjoy reading, listening to music, and playing piano.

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
