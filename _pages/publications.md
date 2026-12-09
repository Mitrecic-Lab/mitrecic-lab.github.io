---
title: "Mitrecic Lab - Publications"
layout: gridlay
excerpt: "Scientific publications of the Laboratory for Stem Cells."
sitemap: false
permalink: /publications/
---

# Publications

Scientific publications from the Laboratory for Stem Cells,
Croatian Institute for Brain Research,
School of Medicine, University of Zagreb.

## Selected Publications

For a comprehensive overview of our scientific work,
see the [full list of publications](#full-list-of-publications).

{% assign number_printed = 0 %}

{% for publi in site.data.publist %}

{% if publi.highlight == 1 %}

{% assign even_odd = number_printed | modulo: 2 %}

{% if even_odd == 0 %}
<div class="row">
{% endif %}

<div class="col-sm-6 clearfix">
  <div class="well">

    <pubtit>{{ publi.title }}</pubtit>

    {% if publi.image and publi.image != "" %}
    <img src="{{ site.baseurl }}/images/pubpic/{{ publi.image }}"
         alt="{{ publi.title | escape }}"
         class="img-responsive"
         style="width: 33%; float: left; margin-right: 15px;" />
    {% endif %}

    <p>{{ publi.description }}</p>

    <p><em>{{ publi.authors }}</em></p>

    <p>
      <strong>
        <a href="{{ publi.link.url }}">
          {{ publi.link.display }}
        </a>
      </strong>
    </p>

    {% if publi.news1 and publi.news1 != "" %}
    <p class="text-danger">
      <strong>{{ publi.news1 }}</strong>
    </p>
    {% endif %}

    {% if publi.news2 and publi.news2 != "" %}
    <p>{{ publi.news2 }}</p>
    {% endif %}

  </div>
</div>

{% assign number_printed = number_printed | plus: 1 %}

{% if even_odd == 1 %}
</div>
{% endif %}

{% endif %}
{% endfor %}

{% assign even_odd = number_printed | modulo: 2 %}

{% if even_odd == 1 %}
</div>
{% endif %}

---

## Full List of Publications

{% for publi in site.data.publist %}

**{{ publi.title }}**  
*{{ publi.authors }}*  
[{{ publi.link.display }}]({{ publi.link.url }})

{% endfor %}
