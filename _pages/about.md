---
permalink: /
title: "Antoine Vuillot Radix"
seo_title: "Antoine Vuillot Radix | Economics PhD Candidate"
hide_title: true
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

Welcome! I am a PhD candidate at the [Paris-Saclay Applied Economics](https://psae-saclay.fr/) lab, under the supervision of [Olivier Allais](https://psae-saclay.fr/membres-de-lunite/olivier-allaisinrae-fr/) and [Emmanuel Paroissien](https://sites.google.com/view/emmanuel-paroissien-economics/home). 

My PhD research is about food insecurity in France and the role of food banks. I am also interested in environmental and development economics, with previous works on protected areas and land reforms.

Contact: antoine.vuillot@inrae.fr

[You can also find my CV here]({{ '/cv/' | relative_url }}).

## Publications

{% for post in site.publications reversed %}
  {% unless post.category == "wp" %}
    {% include research-entry.html compact=true %}
  {% endunless %}
{% endfor %}

[More details here]({{ '/publications/' | relative_url }}#research-manuscripts)

{% assign working_papers = site.publications | where: "category", "wp" %}
{% if working_papers.size > 0 %}

## Working Papers

{% for post in working_papers reversed %}
  {% include research-entry.html compact=true %}
{% endfor %}

[More details here]({{ '/publications/' | relative_url }}#research-wp)

{% endif %}

## Talks

Land Consolidation Reforms and Heat Damages in Agriculture -- EENR Conference -- Orléans, France -- April 2026

## Teaching Assistant

Introduction to Econometrics (20 hours) -- Bachelor in Economics, Université Paris-Saclay -- Spring 2027
