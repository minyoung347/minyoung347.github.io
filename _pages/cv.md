---
layout: archive
title: ""
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
<ul>
<li style="margin-bottom: 1em;">
  <h3 class="archive__item-title" style="margin-bottom: 0.25em;">Ph.D. in Physics, Pohang University of Science and Technology (POSTECH), 2020</h3>
  <p class="archive__item-excerpt" style="margin: 0;">Advisor: Prof. Woo-Sung Jung</p>
</li>
<li style="margin-bottom: 1em;">
  <h3 class="archive__item-title" style="margin-bottom: 0;">B.S. in Physics, Kyung Hee University, 2014</h3>
</li>
</ul>

<br>

Work Experience
======
<ul>
<li style="margin-bottom: 1em;">
  <h3 class="archive__item-title" style="margin-bottom: 0.25em;">2026.02 - Present | Bank of Korea, Economic Research Institute</h3>
  <p class="archive__item-excerpt" style="margin: 0;">Economist, Micro & Institutional Economic Studies Team</p>
</li>
<li style="margin-bottom: 1em;">
  <h3 class="archive__item-title" style="margin-bottom: 0.25em;">2022.10 - 2026.01 | Bank of Korea, Office of Digital Innovation</h3>
  <p class="archive__item-excerpt" style="margin: 0;">Manager, Data Science Team<br>Data-driven research in economics and finance</p>
</li>
<li style="margin-bottom: 1em;">
  <h3 class="archive__item-title" style="margin-bottom: 0.25em;">2020.08 - 2022.09 | Korea Exchange</h3>
  <p class="archive__item-excerpt" style="margin: 0;">Associate Research Fellow, Securities and Derivatives Research Center<br>Quantitative research on derivatives markets, risk management, and market surveillance</p>
</li>
</ul>

<br>

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% if post.category != 'media' and post.category != 'working_papers' %}
      {% include archive-single-cv.html %}
    {% endif %}
  {% endfor %}</ul>

<br>

Working Papers
======
  <ul>{% for post in site.publications reversed %}
    {% if post.category == 'working_papers' %}
      {% include archive-single-cv.html %}
    {% endif %}
  {% endfor %}</ul>

<br>

Talks
======
  <ul>{% for post in site.talks reversed %}
    {% include archive-single-talk-cv.html  %}
  {% endfor %}</ul>

<br>

Media
======
  <ul>{% for post in site.publications reversed %}
    {% if post.category == 'media' %}
      {% include archive-single-cv.html %}
    {% endif %}
  {% endfor %}</ul>

<br>

Scholarships and Awards
======
* Best Presentation Award, Korean Society for Complexity Science, 2016

* Outstanding Teaching Assistant Award, Department of Physics, Pohang University of Science and Technology, 2014

* President's Award, Kyung Hee University, 2014

* Secondary School Teacher Certificate (Science), 2014

* Kwanjeong Educational Foundation Domestic Scholarship, 2012-2013

* Academic Excellence Scholarship, Department of Physics, Kyung Hee University, 2010-2011
