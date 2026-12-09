---
title: "Mitrecic Lab - Team"
layout: gridlay
excerpt: "Meet the members of the Laboratory for Stem Cells."
sitemap: false
permalink: /team/
---

# Our Team

Laboratory for Stem Cells  
Croatian Institute for Brain Research  
School of Medicine, University of Zagreb

For research opportunities and potential collaborations,
please visit our [vacancies page]({{ site.baseurl }}/vacancies).

Jump to [staff](#staff),
[students](#students),
[alumni](#alumni),
[former students and visitors](#former-students-and-visitors).

## Staff

{% for member in site.data.team_members %}

{% assign column = forloop.index0 | modulo: 2 %}

{% if column == 0 %}
<div class="row">
{% endif %}

<div class="col-sm-6 clearfix">

  {% if member.photo and member.photo != "" %}
  <img src="{{ site.baseurl }}/images/teampic/{{ member.photo }}"
       alt="{{ member.name }}"
       class="img-responsive"
       style="width: 25%; float: left; margin-right: 15px;" />
  {% endif %}

  <h4>{{ member.name }}</h4>

  <p><i>{{ member.info }}</i></p>

  {% if member.email and member.email != "" %}
  <p><a href="mailto:{{ member.email }}">{{ member.email }}</a></p>
  {% endif %}

  {% if member.number_educ > 0 %}
  <ul style="overflow: hidden">
    {% for i in (1..member.number_educ) %}
      {% assign education = "education" | append: i %}
      {% if member[education] %}
        <li>{{ member[education] | markdownify }}</li>
      {% endif %}
    {% endfor %}
  </ul>
  {% endif %}

</div>

{% if column == 1 or forloop.last %}
</div>
{% endif %}

{% endfor %}


## Students

{% for member in site.data.students %}

{% assign column = forloop.index0 | modulo: 2 %}

{% if column == 0 %}
<div class="row">
{% endif %}

<div class="col-sm-6 clearfix">

  {% if member.photo and member.photo != "" %}
  <img src="{{ site.baseurl }}/images/teampic/{{ member.photo }}"
       alt="{{ member.name }}"
       class="img-responsive"
       style="width: 25%; float: left; margin-right: 15px;" />
  {% endif %}

  <h4>{{ member.name }}</h4>
  <p><i>{{ member.info }}</i></p>

  {% if member.number_educ > 0 %}
  <ul style="overflow: hidden">
    {% for i in (1..member.number_educ) %}
      {% assign education = "education" | append: i %}
      {% if member[education] %}
        <li>{{ member[education] | markdownify }}</li>
      {% endif %}
    {% endfor %}
  </ul>
  {% endif %}

</div>

{% if column == 1 or forloop.last %}
</div>
{% endif %}

{% endfor %}


## Alumni

{% for member in site.data.alumni_members %}

{% assign column = forloop.index0 | modulo: 2 %}

{% if column == 0 %}
<div class="row">
{% endif %}

<div class="col-sm-6 clearfix">

  {% if member.photo and member.photo != "" %}
  <img src="{{ site.baseurl }}/images/teampic/{{ member.photo }}"
       alt="{{ member.name }}"
       class="img-responsive"
       style="width: 25%; float: left; margin-right: 15px;" />
  {% endif %}

  <h4>{{ member.name }}</h4>
  <p><i>{{ member.info }}</i></p>

  {% if member.duration %}
  <p>{{ member.duration }}</p>
  {% endif %}

</div>

{% if column == 1 or forloop.last %}
</div>
{% endif %}

{% endfor %}


## Former Students and Visitors

<div class="row">

  <div class="col-sm-4">
    <h4>Visiting Researchers</h4>
    {% for member in site.data.alumni_visitors %}
      <p>{{ member.name }}</p>
    {% endfor %}
  </div>

  <div class="col-sm-4">
    <h4>Master's Students</h4>
    {% for member in site.data.alumni_msc %}
      <p>{{ member.name }}</p>
    {% endfor %}
  </div>

  <div class="col-sm-4">
    <h4>Bachelor's Students</h4>
    {% for member in site.data.alumni_bsc %}
      <p>{{ member.name }}</p>
    {% endfor %}
  </div>

</div>
