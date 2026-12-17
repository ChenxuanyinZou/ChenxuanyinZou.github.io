---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
* Ph.D in Chemical and Biological Engineering, University of British Columbia, 2028 (expected)
* M.S. in Control Theory and Control Engineering, Northeastern University, 2023
* B.S. in Automation, Northeastern University, 2020

Work experience
======
* Spring 2025: Teaching Assistant
  * University of British Columbia
  * CHBE 356: Process Dynamics and Control — leading tutorials, holding office hours, and grading
  * Supervisor: Prof. Yankai Cao

* Spring 2024: Research Assistant
  * University of British Columbia
  * Research on optimization algorithms for interpretable machine learning (optimal decision trees)
  * Supervisor: Prof. Yankai Cao
  
Skills
======
* Program: Julia, Python, Matlab


Publications
======
  <ul style="list-style:none;margin-left:0">{% for post in site.publications reversed %}
    {% include pub-compact.html %}
  {% endfor %}</ul>
  
Talks
======
  <ul>{% for post in site.talks reversed %}
    {% include archive-single-talk-cv.html  %}
  {% endfor %}</ul>
  
  
