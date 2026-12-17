---
permalink: /
title: "About me"
author_profile: true
hide_title: true
redirect_from: 
  - /about/
  - /about.html
---

{% include base_path %}

About Me
======

Hi! I'm Chenxuanyin Zou, a PhD student in [Chemical and Biological Engineering](https://chbe.ubc.ca/) at the University of British Columbia, advised by [Prof. Yankai Cao](https://chbe.ubc.ca/yankai-cao/). I also serve as a teaching assistant for [CHBE 356](https://vancouver.calendar.ubc.ca/course-descriptions/courses/chbev-356-process-dynamics-and-control) (Process Dynamics and Control). Before UBC, I received my M.S. in Control Theory and Control Engineering (2023) and B.S. in Automation (2020) from Northeastern University.

News
======
<ul style="list-style:none;margin-left:0">
{% for post in site.posts limit:4 %}
  <li style="margin-bottom:0.4em"><strong>{{ post.date | date: "%Y.%m" }}</strong> &nbsp; {{ post.content | remove: "<p>" | remove: "</p>" | strip_newlines }}</li>
{% endfor %}
</ul>
<p style="margin-top:-0.4em"><a href="{{ base_path }}/news/">All news →</a></p>

Research Interests
======
I develop optimization algorithms that make interpretable machine learning models accurate and scalable, and connect them with control of complex nonlinear systems:
- **Optimal decision trees and clustering** via mixed-integer and dynamic programming
- **Multi-objective optimization** with deterministic guarantees
- **Constrained optimal control** of nonlinear systems
