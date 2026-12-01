---
layout: page
title: Links
permalink: /links/
---

Recursos organizados por UC.

{% for grupo in site.data.links %}
## {{ grupo.categoria }}
{% for link in grupo.links %}
- [{{ link.titulo }}]({{ link.url }}){% if link.nota %} — {{ link.nota }}{% endif %}{% if link.prof %} *({{ link.prof }})*{% endif %}
{% endfor %}
{% endfor %}
