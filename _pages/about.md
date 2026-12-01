---
permalink: /
title: "韩林琦"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<div class="academic-profile">
  <p class="academic-profile__lead">Hi, I'm Linqi Han! I'm a first-year master's student in the <a href="https://scs.tju.edu.cn/">School of Computer Software</a> at Tianjin University, advised by <a href="http://rl.beiyang.ren/">Prof. Jianye Hao</a>. I’m a member of the Deep Reinforcement Learning Lab.</p>
  <p>I completed my undergraduate studies in the <a href="https://www.en.sc.sdu.edu.cn/About.htm">School of Software</a> at Shandong University, where I was advised by <a href="https://faculty.sdu.edu.cn/gongyongshun/zh_CN/index.htm">Prof. Yongshun Gong</a>.</p>
  <p>I'm interested in embodied intelligence, Agentic Robotics, world models, and vision-language-action (VLA) models. You can reach me at <a href="mailto:{{ site.author.email | escape }}">{{ site.author.email | escape }}</a>.</p>
  <p><a class="academic-profile__button" href="{{ '/cv/' | relative_url }}">About me</a></p>
  <section class="academic-profile__section" aria-labelledby="selected-publications">
    <h2 id="selected-publications">Selected Publications</h2>
    {% include research-publications.html %}
  </section>
</div>
