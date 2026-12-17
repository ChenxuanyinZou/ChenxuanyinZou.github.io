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

I am a Ph.D. student in the [Department of Chemical and Biological Engineering](https://chbe.ubc.ca/) at the [University of British Columbia](https://www.ubc.ca/), supervised by [Prof. Yankai Cao](https://chbe.ubc.ca/yankai-cao/), and a teaching assistant for [CHBE 356](https://vancouver.calendar.ubc.ca/course-descriptions/courses/chbev-356-process-dynamics-and-control) (Process Dynamics and Control). I received my M.S. in Control Theory and Control Engineering in 2023 from the State Key Laboratory of Synthetical Automation for Process Industries under the supervision of Prof. Jun Fu, and my B.S. in Automation in 2020, both at [Northeastern University](https://www.neu.edu.cn/).

My research develops **optimization algorithms for interpretable machine learning** and connects them with **control of nonlinear process systems**. I design scalable methods for training **optimal decision trees** with continuous features: my moving-horizon branch-and-reduce method trains depth-8 classification trees on datasets with up to **60 million samples** (TMLR 2026, J2C Certification). I have also worked on **multiobjective dynamic optimization** with guaranteed path-constraint satisfaction, and on data-driven fault forecasting for industrial biomass reactors.

<h3 class="home-sub">Research Interests</h3>

- Mixed-integer and dynamic programming for training interpretable models (decision trees, clustering).
- Multiobjective and dynamic optimization with deterministic guarantees.
- Constrained optimal control of nonlinear systems.
- Data-driven monitoring and forecasting for process systems.

Recent News
======
{% assign news_cutoff = site.time | date: "%s" | minus: 31536000 %}
<ul style="list-style:none;margin-left:0">
{% for post in site.posts %}
  {% assign post_ts = post.date | date: "%s" | plus: 0 %}
  {% if post_ts < news_cutoff %}{% break %}{% endif %}
  <li style="margin-bottom:0.4em"><strong>{{ post.date | date: "%Y.%m" }}</strong> &nbsp; {{ post.content | remove: "<p>" | remove: "</p>" | strip_newlines }}</li>
{% endfor %}
</ul>
<p style="margin-top:-0.4em"><a href="{{ base_path }}/news/">All news →</a></p>

Selected Publications
======
{% assign selected = site.publications | where: "selected", true | sort: "date" | reverse %}
<div class="pub-list">
{% for post in selected %}
  {% include pub-highlight.html %}
{% endfor %}
</div>
<p><a href="{{ base_path }}/publications/">All publications →</a></p>

Contact
======
<div class="contact">
  <div class="contact__row"><i class="fas fa-envelope" aria-hidden="true"></i><a href="mailto:{{ site.author.email }}">{{ site.author.email }}</a></div>
  <div class="contact__row"><i class="fas fa-location-dot" aria-hidden="true"></i><div>Department of Chemical and Biological Engineering<br>University of British Columbia<br>2360 East Mall, Vancouver, BC V6T 1Z3, Canada</div></div>
</div>
