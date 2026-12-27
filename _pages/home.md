---
permalink: /
layout: default
title: "Home"
name_zh: "杨巧诗"
redirect_from:
  - /about/
  - /cv/
  - /resume
---

<section class="page-grid profile">
  <img src="{{ '/images/film-portrait.webp' | relative_url }}" alt="Qiaoshi Yang" width="990" height="1180">
  <div>
    <p class="profile__role">Ph.D. Candidate</p>
    <p>
      <a href="https://www.amcs.upenn.edu/">Applied Mathematics and Computational Science</a><br>
      <a href="https://www.upenn.edu/">University of Pennsylvania</a>
    </p>
    <p>
      E-mail: <a href="mailto:{{ site.author.email }}">{{ site.author.email }}</a><br>
      GitHub: <a href="https://github.com/{{ site.author.github }}">{{ site.author.github }}</a>
    </p>
  </div>
</section>

<section class="page-grid credit">
  <h2>News</h2>
  <ul>
  {% for post in site.posts limit:3 %}
    <li>{{ post.date | date: "%B %-d, %Y" }}<br><a href="{{ post.url | relative_url }}">{{ post.title }}</a></li>
  {% endfor %}
  </ul>
</section>

<section class="page-grid credit credit--names">
  <h2>Research Interests</h2>
  <ul>
    <li>Network Analysis</li>
    <li>Adversarial Training</li>
    <li>Transformers</li>
    <li>Medical AI</li>
  </ul>
</section>

<section class="page-grid credit">
  <h2>Education</h2>
  <ul>
    <li>Ph.D. candidate in <a href="https://www.amcs.upenn.edu/">Applied Mathematics and Computational Science</a><br>
      <a href="https://www.upenn.edu/">University of Pennsylvania</a></li>
    <li>B.A. in Finance (Data Science minor), 2025<br>
      <a href="https://www.gsm.pku.edu.cn/">Guanghua School of Management</a>, <a href="https://www.pku.edu.cn/">Peking University</a></li>
  </ul>
</section>

<section class="page-grid credit">
  <h2>With thanks to</h2>
  <div markdown="1">

[Prof. Song Xi Chen](https://songxichen.com/), [Prof. Yumou Qiu](https://yumou.org/) and [Prof. Cong Wang](https://www.gsm.pku.edu.cn/faculty/wangcong/). I was very fortunate to be advised by them as an undergraduate, and I learned a lot from studying with them.

  </div>
</section>

<section class="page-grid credit">
  <h2>Misc</h2>
  <div markdown="1">

In my free time, I enjoy reading detective novels (Atticus Pünd, Poirot, and Ellery Queen), long-distance running, and painting. I also love watching Japanese anime, and I'm a huge fan of the Persona series!

  </div>
</section>
