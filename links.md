---
layout: page
title: Recursos
permalink: /recursos/
---

<style>
  .post-content ul {
    list-style: none;
    margin-left: 0;
  }
</style>

Recursos organizados por UC.

{% for grupo in site.data.links %}
## {{ grupo.categoria }}
{% for link in grupo.links %}
- [{{ link.titulo }}]({{ link.url }}){:target="_blank" rel="noopener"}{% if link.nota %} — {{ link.nota }}{% endif %}{% if link.prof %} *({{ link.prof }})*{% endif %}
{% endfor %}
{% endfor %}
